---
layout: page
title: "W107：Web 逆向拆 JS Bundle"
---

# W107：Web 逆向拆 JS Bundle

## 一、為什麼要學這個（概念）

現代 Web 應用程式大量使用前端框架（React、Vue、Angular）與建構工具（Webpack、Vite、Rollup），將許多 JavaScript 模組打包成一個或多個「Bundle」檔案，再經過壓縮（Minify）與混淆，才部署到伺服器。使用者瀏覽器下載這些 Bundle 執行，但對逆向分析者來說，壓縮後的程式碼難以閱讀，邏輯與端點隱藏在亂號變數名稱與單行程式碼中。

Web 逆向拆 JS Bundle 的目標是還原這些壓縮程式碼的可讀結構，找出：

1. **隱藏的 API 端點**：前端呼叫後端的網址通常直接寫在 JS 中，例如 `/api/v1/user/profile`、`/internal/admin/export`。
2. **金鑰與憑證**：開發者有時會不小心將 API Key、Firebase 設定、AWS S3 資料夾名稱寫在前端 JS 中。
3. **前端驗證邏輯**：密碼強度檢查、驗證碼產生、license 檢查、付費功能解鎖邏輯，可能全在前端完成，可被繞過。
4. **路由與權限控制**：前端路由定義會顯示哪些頁面需要什麼權限，有時能發現管理員頁面但未正確隱藏。

拆 JS Bundle 屬於靜態分析，不需要執行惡意程式碼，但仍需注意：在未授權環境下，不要使用逆向得到的資訊去存取或修改他人資源。本課僅講解分析方法，不提供任何靶機的金鑰或 Flag。

## 二、實作步驟

以下以一個假想的單頁應用程式為例，前端程式碼打包為 `https://target.com/assets/app.js`。請僅在有授權的實驗環境操作。

### 步驟 1：下載 JS Bundle

使用瀏覽器開發人員工具（F12 → Sources / Network）找到頁面載入的主要 JS 檔案。也可直接用 `curl` 或 `wget` 下載：

```bash
curl -s https://target.com/assets/app.js -o app.js
```

注意有些網站會有多個 chunk（`app.js`、`vendor.js`、`runtime.js`），若發現主 bundle 裡只有載入器，需進一步下載動態載入的 chunk。

### 步驟 2：檢查 Source Map

許多建構工具會產生對應的 Source Map（`.map` 檔案），能直接將壓縮程式碼對應回原始原始碼，包含檔案名稱、行號甚至原始變數名稱。嘗試下載：

```bash
curl -s https://target.com/assets/app.js.map -o app.js.map
```

或在開發人員工具的 Sources 面板觀察是否出現 `webpack://` 路徑。若有 Source Map，逆向難度會大幅降低，可直接閱讀原始程式碼結構。

若沒有 Source Map，繼續下一步進行靜態分析。

### 步驟 3：程式碼美化（Beautify）

下載後的 `app.js` 通常是單行壓縮程式碼，難以閱讀。使用工具將其美化：

- 瀏覽器開發人員工具的 `{}` 美化按鈕。
- `js-beautify` 命令列工具。
- Prettier、VS Code 擴充功能。

```bash
npx js-beautify app.js > app.beautified.js
```

美化後變數名稱仍可能是壓縮後的短名稱（如 `a`, `b`, `t`），但程式結構（函式、條件、迴圈）會變得可讀。

### 步驟 4：搜尋關鍵字與端點

在美化後的程式碼中搜尋以下關鍵字，找出隱藏的 API 與邏輯：

- `/api/`、`/graphql`、`/rest/`：常見 API 前置詞。
- `fetch(`、`axios(`、`$.ajax(`、`XMLHttpRequest`：HTTP 請求發送處。
- `localhost`、`192.168.`、`dev.`、`staging.`：開發或測試環境網址，可能不應出現在生產環境。
- `API_KEY`、`apikey`、`secret`、`token`、`firebase`、`aws`：可能的金鑰或服務設定。
- `admin`、`manage`、`internal`：管理員或內部功能相關路由。

可使用 `grep` 快速定位：

```bash
grep -oE '"/[^"]*api[^"]*"' app.beautified.js
```

### 步驟 5：設定斷點與動態追蹤（選擇性）

若靜態分析難以理解某段邏輯，可在瀏覽器開發人員工具的 Sources 面板對對應程式碼設定斷點，觸發前端功能（如點擊按鈕、提交表單），觀察變數值與呼叫堆疊。這屬於動態分析，僅在本機或授權環境進行。

### 步驟 6：驗證發現的端點

將從 JS 中找到的 API 端點，用瀏覽器或 `curl` 請求，觀察伺服器回應。若端點未正確做授權檢查，可能直接回傳資料；若需要認證，則會回傳 401/403，此時結合 W101、W106 的認證繞過概念進一步測試。

## 三、作業清單

完成本課後，請確認你能獨立做到以下項目：

- [ ] 能從網頁找出所有載入的 JS Bundle 檔案，並用 curl 下載。
- [ ] 能檢查並下載 Source Map（`.map`），判斷是否可直接還原原始碼。
- [ ] 能使用美化工具將壓縮 JS 轉為可讀結構。
- [ ] 能搜尋 `/api/`、`fetch(`、`axios(`、`admin`、`secret` 等關鍵字，找出端點與敏感資訊。
- [ ] 能區分生產環境網址與開發/測試環境網址，並理解後者的風險。
- [ ] 能在瀏覽器開發人員工具對 JS 設定斷點，觀察執行流程（選擇性）。
- [ ] 能將從 JS 找到的端點拿去請求，並觀察伺服器是否做授權檢查。
- [ ] 了解 JS Bundle 中出現的金鑰、內部網址屬於敏感資訊，不應外洩。

## 四、分級提示

<details>
<summary>提示 1（基礎）：如何找到 JS Bundle 檔案？</summary>

開啟網頁後按 F12 開啟開發人員工具，切到 Network 面板，濾條選 JS，重新整理頁面，即可看到所有載入的 JavaScript 檔案。也可在 Sources 面板的 Page 樹狀目錄中直接看到。右鍵點選檔案可儲存下來。
</details>

<details>
<summary>提示 2（進階）：沒有 Source Map 該怎麼讀？</summary>

使用 `js-beautify` 將單行壓縮程式碼換行縮排，讓函式與條件結構可讀。變數名稱可能仍是單字母，但可先搜尋 `fetch(`、`axios(`、`/api/` 等關鍵字，從請求發送處往回推導邏輯。
</details>

<details>
<summary>提示 3（破題）：找到 endpoint 但需要認證怎麼辦？</summary>

將該 endpoint 拿去用沒有認證標頭的 curl 請求，觀察是 401（未認證）、403（禁止）還是直接回資料。若回資料，說明前端雖有路由但後端沒做授權；若被擋，可結合 W106（JWT/認證繞過）或 W101（邏輯漏洞）概念，以不同身分重新測試。
</details>

<details>
<summary>答案參考（不含 Flag/密碼）</summary>

拆 JS Bundle 的核心是將壓縮後的前端程式碼還原為可讀結構，從中找出 API 端點、金鑰、前端驗證邏輯與路由定義。驗證成功的標準是從 JS 中找到真實存在的端點，並以請求確認伺服器的回應行為。修復方案包括：生產環境不應輸出 Source Map、前端不應儲存金鑰與內部網址、所有敏感端點必須在後端做獨立的授權檢查（前端僅是 UI 層，不能作為安全邊界）。本課不提供任何靶機的金鑰、端點清單或 Flag。
</details>

---
[回中階 Web 課程目錄](../index.html) | [回課程結構](../STRUCTURE.html)
