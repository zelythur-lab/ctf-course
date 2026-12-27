---
layout: page
title: "W106：JWT 與認證繞過"
---

# W106：JWT 與認證繞過

## 一、為什麼要學這個（概念）

JSON Web Token（JWT）是一種廣泛使用的無狀態認證機制，常見於單頁應用程式（SPA）、行動應用後端與微服務間的身分傳遞。JWT 由三段 Base64Url 編碼內容組成，以點號分隔：標頭（Header）、內文（Payload）、簽章（Signature）。

```
標頭.內文.簽章
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoiYWxpY2UiLCJyb2xlIjoiYWRtaW4ifQ.XXXX
```

JWT 之所以危險（當使用不當時），是因為它將狀態儲存在客戶端，伺服器只需驗證簽章即可信任內容。如果簽章驗證做得不好，攻擊者就能修改內文（如將 `role` 從 `user` 改成 `admin`），並簽出一個伺服器會接受的新 token，達成認證繞過或權限提升。

常見的 JWT 問題包括：

1. **alg: none 攻擊**：標頭中的 `alg` 設為 `none`，表示不需要簽章。部分函式庫錯誤地接受這類 token，直接信任內文。
2. **弱密碼與 HS256 暴力破解**：使用 HMAC 簽章（HS256）時，若密鑰（secret）太短或太常見，攻擊者可透過字典攻擊猜出密鑰，再簽出合法 token。
3. **金鑰混淆（Key Confusion）**：應用程式同時支援 HS256（對稱金鑰）與 RS256（非對稱金鑰），攻擊者可取得公開金鑰，偽裝成 HS256 的對稱金鑰來簽章。
4. **敏感資訊放在內文**：JWT 內文只是編碼，不是加密，任何人都能解碼看到裡面的資訊，不應放密碼或金鑰。
5. **Token 有效期過長或無法撤銷**：一旦 token 簽發，除非伺服器維持黑名單，否則在過期前都無法撤銷。

除了 JWT，認證繞過還包括 Session Fixation（強制使用者使用指定 Session ID）、Cookie 欄位操作（`HttpOnly`、`Secure`、`SameSite` 設定不當）、以及直接繞過登入頁面存取需要認證的端點。

本課的目標是讓你認識 JWT 結構、常見攻擊向量，並學習如何在有授權的環境中安全地測試與驗證。

## 二、實作步驟

以下以一個假想的使用 JWT 作為 Session Token 的 Web 應用程式為例。請僅在有授權的實驗環境操作。

### 步驟 1：擷取並解碼 JWT

以一般使用者登入後，從瀏覽器開發人員工具（Application → Cookies）或 Network 面板的 `Authorization: Bearer <token>` 標頭中找到 JWT。

將 JWT 的標頭與內文分別 Base64Url 解碼，可使用線上工具（如 jwt.io，僅限非敏感測試 token）或命令列工具。觀察內文中是否有 `role`、`isAdmin`、`userId`、`permissions` 等欄位。

標頭通常會告訴你簽章演算法（如 `alg: HS256`、`typ: JWT`），這會決定後續測試方向。

### 步驟 2：測試 alg: none

將標頭中的 `alg` 改為 `none`，並移除第三段簽章（或設為空字串），重新組裝 token：

```
eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJ1c2VyIjoiYWxpY2UiLCJyb2xlIjoiYWRtaW4ifQ.
```

將此 token 傳送給伺服器，觀察是否接受並視你為管理員。若伺服器接受，代表該 JWT 函式庫錯誤地支援 `none` 演算法。

### 步驟 3：修改內文並嘗試重新簽章

若伺服器驗證簽章，單純修改內文會導致簽章不符，伺服器會拒絕。此時可嘗試：

- 若已知 HS256 密鑰（從原始碼、設定檔或弱密碼取得），用相同密鑰重新簽章。
- 若金鑰混淆（應用程式接受 RS256 公開金鑰作為 HS256 對稱金鑰），用公開金鑰重新簽章。

重新簽章後的 token 若被伺服器接受，且內文中的 `role` 已變更，即代表認證繞過成功。

### 步驟 4：弱密鑰字典攻擊（僅限實驗環境）

若應用程式使用 HS256 但密鑰不明，可嘗試用常見密碼清單對 JWT 簽章進行離線字典攻擊。這需要大量計算，僅在完全掌控的環境且取得授權時進行。一旦猜出密鑰，即可簽出任意內容的 token。

### 步驟 5：Session 與 Cookie 其他繞過方式

若應用程式使用傳統 Session 而非 JWT，可嘗試：

- **Session Fixation**：強制受害者使用攻擊者預先設定的 Session ID，受害者登入後該 Session ID 即具備受害者權限。
- **Cookie 操作**：修改 Cookie 中的 `user_id`、`role` 欄位（若伺服器僅信任 Cookie 而未驗證簽章）。
- **直接存取受保護端點**：不帶任何認證標頭直接請求 `/admin`、`/profile/other-user`，觀察伺服器是否正確回傳 401/403。

### 步驟 6：驗證影響並停止

確認認證繞過存在後，記錄 token 格式、可修改的欄位、是否能取得更高權限，即可完成驗證。不要嘗試使用繞過後的 token 存取非實驗環境的資料，或對其他使用者帳號進行操作。

## 三、作業清單

完成本課後，請確認你能獨立做到以下項目：

- [ ] 能從 Cookie 或 Authorization 標頭中擷取 JWT，並將標頭與內文 Base64Url 解碼。
- [ ] 能辨識 JWT 簽章演算法（HS256、RS256、none 等）。
- [ ] 能測試 `alg: none` 是否被伺服器接受。
- [ ] 能修改 JWT 內文欄位（如 role、userId），並說明簽章驗證失敗時的表現。
- [ ] 了解 HS256 弱密鑰與金鑰混淆攻擊的原理（概念層面）。
- [ ] 能測試 Session Fixation 與 Cookie 欄位操作等其他認證繞過方式。
- [ ] 了解 JWT 內文僅是編碼而非加密，不應放敏感資訊。
- [ ] 知道修復方案：強制指定演算法、拒絕 `none`、使用強密鑰、內文不放敏感資料、設定合理過期時間與撤銷機制、Cookie 加上 HttpOnly/Secure/SameSite。

## 四、分級提示

<details>
<summary>提示 1（基礎）：JWT 的三段分別是什麼？</summary>

第一段是標頭（Header），說明演算法與類型；第二段是內文（Payload），包含使用者身分與權限等宣告；第三段是簽章（Signature），用來驗證前兩段有無被竄改。標頭與內文只是 Base64Url 編碼，任何人都能解碼；只有簽章需要金鑰才能產生。
</details>

<details>
<summary>提示 2（進階）：alg: none 為什麼危險？</summary>

`alg: none` 代表 token 不需要簽章。若伺服器的 JWT 函式庫錯誤地接受 `none`，攻擊者就能修改內文（例如把 role 改成 admin）而不需要簽章，伺服器卻會直接信任內文內容，造成認證繞過。
</details>

<details>
<summary>提示 3（破題）：修改內文後伺服器拒絕，還有什麼方法？</summary>

若單純修改內文會導致簽章不符，可嘗試金鑰混淆（用 RS256 公開金鑰當 HS256 對稱金鑰重新簽章），或查看應用程式原始碼與設定檔是否洩漏 HS256 密鑰。另外，也可檢查伺服器是否同時接受 Session Cookie，換一條認證路徑測試。
</details>

<details>
<summary>答案參考（不含 Flag/密碼）</summary>

JWT 與認證繞過的核心問題在於「伺服器過度信任客戶端攜帶的認證憑證，或簽章驗證實作不當」。驗證成功的標準是修改後的 token 或 Session 能被伺服器接受，並取得原本不應有的權限。修復方案包括：強制使用特定簽章演算法並拒絕 `none`、使用強度足夠的密鑰、JWT 內文不儲存敏感資料、設定短過期時間與撤銷機制、Cookie 加上 HttpOnly、Secure、SameSite 屬性。本課不提供任何靶機 Flag、JWT 密鑰或可直接使用的偽造 token。
</details>

---
[回中階 Web 課程目錄](../index.html) | [回課程結構](../STRUCTURE.html)
