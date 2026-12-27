---
layout: page
title: W210：WAF 繞過深入
---

# W210：WAF 繞過深入


## 為什麼重要

Web 應用防火牆（WAF）位於應用程式與使用者之間，過濾惡意請求。然而 WAF 是以規則簽章與正則表達式為基礎的過濾器，攻擊者可透過編碼變形、語法歧義、HTTP 標頭操縱或協議層級攻擊繞過規則。CTF 進階題目常出現 WAF 擋下常見 XSS/SQLi payload，要求參賽者找出繞過方式。理解 WAF 的運作原理與繞過技巧，是攻擊受防護 Web 應用的關鍵。


## 核心概念

- **簽章比對**：WAF 依預先定義的正則表達式比對請求內容，如 `<script>`、`union select`、`../`。

- **編碼繞過**：URL 編碼、Unicode 編碼、雙重編碼、Base64、HTML 實體編碼，使惡意 payload 在 WAF 比對時不符合簽章，但伺服器解碼後仍執行。

- **大小寫變形**：`<ScRiPt>`、`<script>` 變形，若 WAF 不區分大小寫或規則未涵蓋所有變形，即可繞過。

- **標籤與斷語斷字**：`<scr</script>ipt>`、`<script<!-- -->>`，利用 WAF 與伺服器對 HTML 解析的差異。

- **HTTP 標頭操縱**：透過 `X-Forwarded-For`、`X-Originating-IP`、`Client-IP` 偽造來源 IP 繞過 IP 封鎖或頻率限制。

- **方法繞過**：使用 `GET` 而非 `POST`、或使用 `HEAD`、`OPTIONS`、`DELETE` 等較少被檢查的 HTTP 方法。

- **協議層級攻擊**：HTTP/2 降級至 HTTP/1.1、 chunked 編碼異常、前後端解析差異（與 HTTP 走私相關）。

- **WAF 指紋識別**：透過錯誤頁面、回應標頭（`Server`、`X-WAF`）判斷 WAF 種類（ModSecurity、Cloudflare、F5、Imperva），選擇對應繞過技巧。


## 實作步驟

1. 架設一個帶有 ModSecurity 或類似 WAF 規則的本地 Web 應用，開啟 XSS 與 SQLi 防護規則。
2. 發送一個含 `<script>alert(1)</script>` 的 XSS payload，確認 WAF 擋下並回傳 `403 Forbidden`。
3. 嘗試 URL 編碼：`%3Cscript%3Ealert(1)%3C/script%3E`，觀察 WAF 是否解碼後比對或直接放行。
4. 嘗試雙重 URL 編碼：`%253Cscript%253E...%253C/script%253E`，伺服器解碼兩次後還原 payload，WAF 僅解碼一次則不比對。
5. 嘗試大小寫變形：`<ScRiPt>alert(1)</ScRiPt>`，確認 WAF 是否區分大小寫。
6. 嘗試 HTML 斷語：`<scr</script>ipt>alert(1)</script>`，WAF 比對到 `</script>` 後認為標籤結束，實際瀏覽器仍執行。
7. 發送 SQLi payload `UNION SELECT 1,2,3` 被擋後，嘗試 `UnIoN SeLeCt` 或註解變形 `/*!UNION*/SELECT`。
8. 透過 `X-Forwarded-For: 127.0.0.1` 偽造內網 IP，嘗試繞過 WAF 對特定 IP 的頻率限制或區塊。
9. 使用 WAF 指紋識別腳本（如 `wafw00f`）掃描目標，判斷 WAF 種類並選擇對應繞過技巧。
10. 撰寫一個自動化繞過腳本，嘗試多種編碼與變形組合。


## 作業清單

- [ ] 架設帶有 WAF 規則的本地 Web 應用，開啟 XSS 與 SQLi 防護。

- [ ] 確認常見 XSS/SQLi payload 被 WAF 擋下。

- [ ] 撰寫至少五種不同編碼的 XSS payload，測試 WAF 是否繞過。

- [ ] 複現大小寫變形與 HTML 斷語繞過 XSS 防護。

- [ ] 撰寫至少三種變形的 SQLi payload，測試 WAF 是否擋下。

- [ ] 使用 `X-Forwarded-For` 標頭嘗試繞過 IP 型限制。

- [ ] 使用 `wafw00f` 識別本地 WAF 種類。

- [ ] 撰寫防禦建議：解碼後統一正規化再比對、採用允許清單而非封鎖清單、嚴格驗證 HTTP 標頭、定期更新 WAF 規則、多層防禦（WAF + 應用程式防禦）。

- [ ] 在本地環境驗證加入防禦後上述繞過技巧皆失效。

- [ ] 撰寫一份 WAF 繞過技巧對照表，記錄每種繞過方式的適用條件。


## 分級提示與摺疊答案


### 初級：WAF 為什麼會被編碼繞過？

<details>
<summary>提示：WAF 可能僅比對原始請求內容，未先將 URL 編碼等進行解碼正規化，攻擊者藉此讓惡意字元在 WAF 比對時「隱藏」。</summary>

WAF 看到 `%3Cscript%3E` 不符合 `<script>` 簽章而放行；但伺服器在處理請求前會先 URL 解碼，還原成 `<script>` 並執行。防禦上應在 WAF 比對前先對所有輸入進行完整解碼與正規化。
</details>



### 中級：如何識別目標使用的 WAF？

<details>
<summary>提示：觀察回應標頭（如 `Server: Cloudflare`、`X-Mod-Security`）、錯誤頁面樣式、或使用自動化工具 `wafw00f`。</summary>

不同 WAF 會在回應中留下指紋：Cloudflare 有 `__cfduid` Cookie 與 `cloudflare` 標頭；ModSecurity 可能在錯誤頁面顯示 `ModSecurity`；`wafw00f` 會發送一系列探測請求並比對回應特徵，自動識別 WAF 種類與版本，協助選擇繞過技巧。
</details>



### 進階：如何防禦 WAF 繞過？

<details>
<summary>提示：不要只依賴封鎖清單（黑名單），應在 WAF 之前先解碼正規化所有輸入，並採用允許清單驗證，搭配應用程式本身的輸出編碼與參數化查詢。</summary>

WAF 應在比對規則前對 URL 編碼、HTML 實體、Unicode 等進行完整解碼；使用輸入白名單（僅允許預期字元與格式）而非僅封鎖已知惡意模式；應用程式端採用參數化查詢防 SQLi、輸出編碼防 XSS；多層防禦，不只依賴單一 WAF。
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
