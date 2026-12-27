---
layout: page
title: "W115：CSRF與CORS"
---

# W115：CSRF與CORS

## 一、為什麼要學這個（概念）

跨站請求偽造（CSRF）與跨來源資源共享（CORS）都是關於「瀏覽器跨來源行為」的安全機制，但方向相反：CSRF 是攻擊者利用瀏覽器自動攜帶憑證（Cookie）的特性，誘導受害者在未察覺下對目標網站發出狀態改變請求；CORS 則是伺服器主動宣告允許哪些來源讀取跨來源回應，若設定寬鬆，可能讓攻擊者網站讀取應該只有同源才能讀取的敏感資料。

學習這兩個主題的目的在於理解「同源政策（SOP）」的邊界，以及憑證（Cookie）自動攜帶帶來的風險：

1. **CSRF**：攻擊者網站上放一個表單或 `<img>`/`<script>` 標籤，當受害者已登入目標網站並訪問攻擊者頁面，瀏覽器會自動帶上目標網站的 Session Cookie，導致目標網站將請求視為受害者本人發出。常見影響：修改密碼、變更電子郵件、轉帳、發文。
2. **SameSite Cookie**：瀏覽器機制，限制跨站請求攜帶 Cookie。`Lax`、`Strict`、`None` 三種設定影響 CSRF 防禦效果，但不能完全取代 CSRF Token。
3. **CSRF Token**：伺服器在表單中嵌入隨機 Token，驗證請求是否來自合法頁面，是防禦 CSRF 最有效的方法。
4. **CORS**：伺服器透過 `Access-Control-Allow-Origin` 等標頭告知瀏覽器哪些來源可讀取跨來源回應。若設為 `*` 且回應含敏感資料，或根據 `Origin` 標頭動態反映（reflect）任意來源，則攻擊者網站可透過 `fetch` 讀取回應。
5. **CORS 與認證（Credentials）**：若伺服器允許 `Access-Control-Allow-Credentials: true`，則瀏覽器會攜帶 Cookie，若同時 `Access-Control-Allow-Origin` 為 `*`，瀏覽器會封鎖，但若反映任意來源，攻擊者網站仍可讀取含 Cookie 的跨來源資料。

所有實驗僅限授權環境，不得對未授權網站發出跨來源請求或讀取跨來源回應。

## 二、實作步驟

以下以一個假想的「個人設定頁面」為例，示範 CSRF 與 CORS 偵測。請僅在授權環境操作，且僅變更測試帳號的無害設定（如語言偏好），不修改密碼或電子郵件。

### 步驟 1：找出狀態改變端點

列出會修改伺服器資料的請求：變更個人資料、上傳頭像、修改設定、刪除資料、轉帳。記錄請求方法（POST/PUT/DELETE）、參數與是否依賴 Cookie 認證。

使用瀏覽器開發人員工具的 Network 面板，確認請求是否自動攜帶 `Session` Cookie，以及是否有 `Origin` 或 `Referer` 標頭。

### 步驟 2：CSRF 偵測（概念驗證）

判斷端點是否易受 CSRF：

- 請求是否僅依賴 Cookie 認證，無額外 Token 或自定義標頭？
- 伺服器是否驗證 `Origin`/`Referer` 標頭？
- Cookie 的 `SameSite` 屬性為何？（`None` 表示跨站也會攜帶，風險較高）

建立一個本地 HTML 檔案，放置一個自動提交的表單，目標為該端點，參數設為無害測試值（例如語言設為 `en`）。以已登入狀態開啟此 HTML，觀察伺服器是否接受並變更設定。若接受，代表缺乏 CSRF 防禦。

僅在自己的測試帳號上操作，且變更後立即改回原設定，不留殘留。

### 步驟 3：CSRF 防禦驗證

確認應用是否採用以下防禦之一：

- CSRF Token：伺服器在表單中嵌入隨機隱藏欄位，驗證請求攜帶正確 Token。
- SameSite Cookie：`Lax` 或 `Strict`，限制跨站攜帶。
- 自定義標頭：如 `X-Requested-With`，跨站表單無法自動加入（但僅對無 Cookie 存取的端點有效）。

若有 Token，則自動提交的表單因缺少 Token 會被拒絕，驗證防禦有效。

### 步驟 4：CORS 設定檢查

找出會回傳敏感資料的 API 端點（如個人資料、訂單列表、訊息）。用瀏覽器開發人員工具檢查回應標頭：

- `Access-Control-Allow-Origin`：為 `*`、具體來源，還是動態反映請求的 `Origin`？
- `Access-Control-Allow-Credentials`：是否為 `true`？
- `Access-Control-Allow-Methods`、`Access-Control-Allow-Headers`：允許哪些方法與標頭。

若回應包含 `Access-Control-Allow-Origin: *` 且含敏感資料，任何網站都可讀取；若 `Access-Control-Allow-Origin` 動態反映任意 `Origin` 並允許 credentials，攻擊者網站可讀取含 Cookie 的回應。

### 步驟 5：CORS 跨來源讀取（概念驗證）

在本地架一個簡單網頁，用 `fetch()` 向目標 API 發出跨來源請求，並嘗試讀取回應文字。瀏覽器會依據 CORS 標頭決定是否將回應交給 JavaScript：

- 若伺服器允許該來源且允許 credentials，JavaScript 可讀取回應，代表資訊外洩風險。
- 若伺服器不允許，瀏覽器會封鎖，Console 顯示 CORS 錯誤，代表防禦有效。

僅確認是否能讀取，不外傳任何真實資料，測試後清理本地檔案。

### 步驟 6：修復方案（防禦觀點）

從防禦者角度思考如何封閉 CSRF 與 CORS 風險：

- CSRF：採用 CSRF Token（同步器 Token 模式）、SameSite Cookie（`Lax` 以上）、雙重提交 Cookie，以及對狀態改變請求驗證 `Origin`/`Referer`。
- CORS：不要無差別設為 `*`，尤其回應含敏感資料時；`Access-Control-Allow-Origin` 應指定具體來源，避免動態反映任意 `Origin`；`Access-Control-Allow-Credentials` 與 `*` 不可共用；非預飛請求（simple request）仍可被瀏覽器發出，僅回應被封鎖，故敏感資料不應僅依賴 CORS 防護。

## 三、作業清單

完成本課後，請確認你能獨立做到以下項目：

- [ ] 能找出應用中會修改伺服器資料的端點，並記錄請求方法與認證方式。
- [ ] 能判斷端點是否僅依賴 Cookie 認證、缺乏 CSRF Token 或 SameSite 保護。
- [ ] 能在本地建立自動提交表單，在已登入狀態驗證 CSRF 是否成功（僅限測試帳號、無害設定）。
- [ ] 能檢查伺服器回應的 CORS 標頭，理解 `Access-Control-Allow-Origin`、`Access-Control-Allow-Credentials` 意義。
- [ ] 能用 `fetch()` 在本地網頁驗證跨來源回應是否被瀏覽器允許讀取（僅確認，不外傳資料）。
- [ ] 了解 `SameSite` Cookie 的 `Lax`/`Strict`/`None` 對 CSRF 防禦的影響。
- [ ] 能列出防禦方案：CSRF Token、SameSite Cookie、嚴格 CORS 來源、避免 `*` 與 credentials 共用。
- [ ] 知道所有 CSRF 與 CORS 實驗必須在有授權的環境進行，不修改未授權帳號資料。
- [ ] 不提供或使用任何可自動竊取跨來源資料的 exploit 腳本。

## 四、分級提示

<details>
<summary>提示 1（基礎）：CSRF 與 XSS 的主要區別是什麼？</summary>

XSS 是在受害者瀏覽器中執行攻擊者 JavaScript；CSRF 則是誘導瀏覽器自動帶著受害者的 Cookie 對目標網站發出請求，攻擊者不必讀取回應，只需請求被伺服器接受即可造成狀態改變。
</details>

<details>
<summary>提示 2（進階）：SameSite Cookie 能完全防止 CSRF 嗎？</summary>

不能。SameSite 可大幅降低跨站 Cookie 攜帶，但舊版瀏覽器不支援、部分瀏覽器行為不同，且 `None` 設定會允許跨站攜帶。最可靠仍是伺服器端驗證 CSRF Token。
</details>

<details>
<summary>提示 3（破題）：CORS 設為 `*` 但瀏覽器仍封鎖讀取，為什麼？</summary>

當伺服器同時回應 `Access-Control-Allow-Origin: *` 與 `Access-Control-Allow-Credentials: true` 時，瀏覽器會認為違反 CORS 規格而封鎖。若需攜帶 Cookie，`Access-Control-Allow-Origin` 必須指定具體來源，不能用 `*`。
</details>

<details>
<summary>答案參考（不含 Flag/密碼）</summary>

CSRF 與 CORS 的核心在於理解同源政策與瀏覽器自動攜帶憑證的行為。CSRF 防禦應以 CSRF Token 為主，CORS 則應指定具體可信來源，避免 `*` 與 credentials 共用。本課僅提供概念與步驟，不含任何靶機 Flag、密碼或可直接執行的攻擊腳本。
</details>

---

[回中階 Web 課程目錄](../index.html) | [回課程結構](../STRUCTURE.html)
