---
layout: page
title: W201：瀏覽器漏洞概念
---

# W201：瀏覽器漏洞概念


## 為什麼重要

瀏覽器是使用者與 Web 應用程式的主要介面，也是攻擊面最大的層級之一。現代 Web 應用將大量邏輯前端化，瀏覽器不只負責渲染頁面，還執行 JavaScript、管理 Cookie、儲存本地資料、處理跨域請求。許多進階 Web 漏洞（XSS、CSRF、點擊劫持、跨域資訊外洩、Service Worker 濫用、原型污染等）都源於瀏覽器的同源策略（Same-Origin Policy, SOP）與資源載入機制。理解瀏覽器漏洞的根本原因，才能設計出繞過防禦的攻擊 payload，也能在 CTF 題目中快速辨識出哪一個瀏覽器行為被出題者利用。


## 核心概念

- **同源策略 (SOP)**：瀏覽器預設阻止不同 origin 的腳本讀取彼此的 DOM 與網路回應，但允許發送跨域請求（如 ``, `<script>`, `<form>`）。Origin 由協議、域名、埠號組成。

- **CORS**：伺服器透過 `Access-Control-Allow-Origin` 等標頭主動放寬 SOP 限制，錯誤設定（如 `*` 加上 `Access-Control-Allow-Credentials: true`）會導致資料外洩。

- **XSS**：儲存型、反射型、DOM-based XSS，利用瀏覽器執行攻擊者控制的 JavaScript，可竊取 Cookie、冒用使用者身分。

- **CSRF**：利用瀏覽器自動攜帶 Cookie 的特性，誘使用者在已驗證的會話中執行非預期操作。

- **點擊劫持 (Clickjacking)**：透過 `<iframe>` 與 CSS `opacity`、`z-index` 疊疊，誘使用者點擊隱藏的按鈕。

- **Service Worker / Cache API**：可攔截同源網路請求，若被惡意註冊會持續攔截流量，即使關閉標籤頁仍生效。

- **跨域資訊外洩**：透過錯誤訊息、定時攻擊（timing attack）、資源載入狀態推斷跨域頁面內容。

- **PostMessage**：跨域視窗通訊機制，若未驗證 `origin` 與 `source`，可導致資料外洩或指令執行。


## 實作步驟

1. 建立一個本地 HTTP 伺服器（Python `http.server` 或 Node.js Express），提供兩個不同 origin 的頁面（例如 `http://localhost:3000` 與 `http://localhost:4000`）。
2. 在頁面 A 中嵌入 `<iframe src="http://localhost:4000/pageB">`，嘗試用 JavaScript 讀取 iframe 的 `document.cookie`，觀察瀏覽器擋下跨域存取並回傳 `Permission denied`。
3. 在頁面 B 加上 `Access-Control-Allow-Origin: http://localhost:3000` 與 `Access-Control-Allow-Credentials: true`，重複步驟 2，觀察 CORS 行為與回應差異。
4. 撰寫一個反射型 XSS payload：`<script>alert(document.domain)</script>`，透過 URL 參數 `?q=` 注入並確認瀏覽器執行。
5. 撰寫一個 DOM-based XSS：讀取 `location.hash` 並透過 `eval()`、`document.write()` 或 `innerHTML` 輸出，確認無伺服器參與即可觸發。
6. 建立一個 CSRF 表單，目標為 `http://localhost:3000/change-email`，在受害者已登入的情況下透過 `<form method="POST" action="...">` 自動提交。
7. 建立一個點擊劫持頁面，將目標按鈕用 `<iframe>` 隱藏疊疊在「點我領獎金」按鈕下方，設定 `iframe` `opacity: 0` 與 `pointer-events: none` 於覆蓋層。
8. 註冊一個 Service Worker，攔截 `/api/*` 請求並回傳自定義內容，確認即使關閉標籤頁仍持續生效，並能攔截後續請求。
9. 撰寫一個利用 `postMessage` 的頁面，向跨域 iframe 發送訊息但未檢查 `event.origin`，觀察是否接受來自惡意來源的訊息。
10. 使用瀏覽器開發者工具（Network, Console, Application, Security）紀錄每次攻擊的請求與回應，分析標頭與儲存狀態。


## 作業清單

- [ ] 撰寫一個可在本地執行的反射型 XSS payload，彈出 `document.cookie`。

- [ ] 撰寫一個 DOM-based XSS，利用 `location.hash` 觸發 `alert()`。

- [ ] 建立一個 CSRF 攻擊頁面，修改受害者帳戶設定（如更改 Email）。

- [ ] 建立一個點擊劫持頁面，誘使使用者點擊隱藏按鈕。

- [ ] 撰寫一個 CORS 錯誤設定的利用腳本，讀取跨域 API 回應。

- [ ] 註冊一個攔截 `/flag` 請求的 Service Worker。

- [ ] 撰寫一個 `postMessage` 未驗證 `origin` 的利用範例。

- [ ] 使用瀏覽器開發者工具紀錄每次攻擊的請求與回應。

- [ ] 撰寫一份防禦建議，針對每種漏洞列出對應的 HTTP 標頭與程式碼修正。

- [ ] 在本地環境驗證加入防禦（CSP、`X-Frame-Options`, `SameSite` Cookie）後攻擊失效。


## 分級提示與摺疊答案


### 初級：如何測試反射型 XSS？

<details>
<summary>提示：檢查伺服器是否將使用者輸入直接回寫到 HTML 中，且未進行輸出編碼。</summary>

嘗試在 URL 參數中輸入 `<svg onload=alert(1)>`，觀察瀏覽器是否彈出警視窗。若沒有，檢查是否有 WAF 或輸出過濾，嘗試大小寫變形或雙重編碼。
</details>



### 中級：為什麼 `document.cookie` 在跨域 iframe 中無法讀取？

<details>
<summary>提示：這是 Same-Origin Policy 的核心限制，只有相同協議、域名、埠號的頁面才能互相存取 DOM 與 Cookie。</summary>

跨域 iframe 的 `contentWindow.document` 會被瀏覽器阻擋，回傳 `Permission denied` 錯誤。這是防止惡意網站竊取其他網站登入狀態的基本防禦機制。
</details>



### 進階：如何繞過 `X-Frame-Options: DENY` 做點擊劫持？

<details>
<summary>提示：`X-Frame-Options: DENY` 會完全禁止頁面被嵌入於 iframe，無法直接繞過，需改用其他攻擊面。</summary>

若目標設定 `DENY`，傳統 iframe 點擊劫持無法執行。可改嘗試透過 browser extension 漏洞、open redirect 導向惡意頁面，或利用 target origin 自身的 XSS 在同域內完成攻擊，而非從外部嵌入。
</details>


---

> ⚠️ 注意：所有實作僅限於你擁有權限或授權的環境，嚴禁未經授權攻擊第三方系統。本課不提供挑戰題目的 flag 或密碼。


## 延伸閱讀與工具

- MDN Web Docs：Same-Origin Policy、CORS、CSP 官方文件。

- PortSwigger Web Security Academy：進階 Web 漏洞實作環境。

- OWASP：各類 Web 漏洞防禦最佳實務指南。

- Burp Suite：攔截代理與自動化掃描工具。


## 總結

本課介紹了本主題的核心概念與實作步驟，請完成作業清單並驗證防禦措施，再進入下一課。
