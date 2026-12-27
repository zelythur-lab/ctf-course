---
layout: page
title: W202：HTTP 走私深入
---

# W202：HTTP 走私深入


## 為什麼重要

HTTP 走私（HTTP Request Smuggling, HRS）是前後端伺服器對同一個 HTTP 請求的解析不一致，導致攻擊者能將「一個請求」解讀為「兩個請求」，進而竊取其他使用者的請求、繞過防火牆、進行請求竊聽與 session 劫持。現代架構常使用負載平衡器（LB）、反向代理（Nginx、Apache、Cloudflare）與應用伺服器（Node.js、Python、Java、Go）串聯，這些元件對 `Content-Length` 與 `Transfer-Encoding` 的優先順序與解析規則若不一致，即為走私的溫床。CTF 進階題目常以雙層代理環境為背景，要求參賽者發送特製請求竊取管理員的請求回應。


## 核心概念

- **CL.TE**：前端伺服器依 `Content-Length` 解析，後端依 `Transfer-Encoding` 解析。

- **TE.CL**：前端依 `Transfer-Encoding` 解析，後端依 `Content-Length` 解析。

- **TE.TE**：前後端都依 `Transfer-Encoding` 解析，但對 chunked 編碼的異常處理（如 chunk size 錯誤、CRLF 寬鬆度）不同。

- **請求走私 (Request Smuggling)**：攻擊者構造的請求被前後端切分不同，後端將殘留的 bytes 誤認為下一個請求的開頭。

- **回應走私 (Response Smuggling)**：類似原理，但作用於伺服器回應，可竊取其他使用者的回應內容。

- **前置條件**：目標需有兩層以上 HTTP 元件串聯，且兩端對 `Content-Length` / `Transfer-Encoding` 的處理不一致。

- **Keep-Alive**：連線複用是走私成功的必要條件，殘留 bytes 必須在同一 TCP 連線上被下一個請求讀取。


## 實作步驟

1. 準備兩層伺服器：前端用 Nginx 做反向代理，後端用 Node.js 或 Python 提供簡單 API，兩者皆開啟 HTTP/1.1 keep-alive。
2. 在前端伺服器關閉或不檢查 `Transfer-Encoding`，後端伺服器優先解析 `Transfer-Encoding: chunked`（或反之），製造 CL.TE 差異。
3. 用 `curl` 或 Python `requests` 發送特製請求，同時包含 `Content-Length` 與 `Transfer-Encoding: chunked` 標頭。
4. 請求格式範例（CL.TE）：

   ```

   POST / HTTP/1.1
   Host: target
   Content-Length: 6
   Transfer-Encoding: chunked

   0

   G
   POST /admin HTTP/1.1
   X-Ignore: 

   ```

5. 觀察後端是否收到兩個請求，第二個請求（`/admin`）是否被附加到前一個使用者的請求上。
6. 攻擊者先發送走私請求，再讓受害者發送正常請求，受害者的請求會被後端誤認為走私請求殘留的片段，導致回應錯位。
7. 用瀏覽器開發者工具或 Burp Suite 觀察前後端轉送的原始 bytes，確認標頭解析分歧點。
8. 嘗試 TE.CL 與 TE.TE 變體，分別調整前後端對 chunk size 與 CRLF 的容錯行為。
9. 嘗試將走私的第二個請求設為存取 `/flag` 或 `/admin` 路徑，竊取管理員回應。
10. 使用 Burp Suite HTTP Request Smuggling 檢測工具掃描目標，確認走私類型。


## 作業清單

- [ ] 架設前後端兩層 HTTP 伺服器，複現 CL.TE 走私。

- [ ] 撰寫一個可讓後端收到兩個請求的 Python 腳本。

- [ ] 確認走私後，第二個請求可存取後端原本需要驗證的路徑（如 `/admin`）。

- [ ] 複現請求走私導致的回應錯位（受害者收到他人資料）。

- [ ] 嘗試 TE.CL 與 TE.TE 兩種變體，記錄各自成功條件。

- [ ] 使用 Burp Suite HTTP Request Smuggling 檢測工具掃描目標。

- [ ] 撰寫防禦建議：統一前後端 HTTP 解析庫、禁用 `Transfer-Encoding`、升級至 HTTP/2。

- [ ] 在本地環境中驗證防禦後走私攻擊是否失效。

- [ ] 撰寫一份回應走私（Response Smuggling）的分析筆記。

- [ ] 測試 HTTP/2 降級至 HTTP/1.1 時是否仍存在走私風險。


## 分級提示與摺疊答案


### 初級：為什麼同時帶 `Content-Length` 與 `Transfer-Encoding` 會出問題？

<details>
<summary>提示：前後端伺服器可能依賴不同的標頭來決定請求邊界，兩者數值不一致時會產生歧義。</summary>

前端可能依 `Content-Length` 切分請求，後端卻依 `Transfer-Encoding: chunked` 切分，導致同一組 bytes 被解讀成不同的請求邊界，殘留內容成為下一個請求的前段。
</details>



### 中級：CL.TE 與 TE.CL 有什麼不同？

<details>
<summary>提示：CL.TE 是前端依 Content-Length、後端依 Transfer-Encoding；TE.CL 則相反。</summary>

CL.TE：前端讀 `Content-Length` bytes 後轉送，後端讀到 `Transfer-Encoding: chunked` 繼續解析 chunk，兩者看到的請求長度不同。TE.CL 則是前端依 chunked 切分，後端依 `Content-Length` 切分，原理對稱但攻擊 payload 相反。
</details>



### 進階：如何偵測目標是否存在 HTTP 走私？

<details>
<summary>提示：使用時序差異或錯誤回應來推斷前後端解析不一致，例如發送異常 chunk size 並觀察後端回應延遲。</summary>

可發送一個包含 `Transfer-Encoding: chunked` 且 chunk size 異常大的請求，若後端等待更多資料而前端已轉送，會出現連線逾時或 `400 Bad Request`。也可比對前後端對相同請求的回應長度差異，推斷是否有 bytes 被錯誤歸屬。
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
