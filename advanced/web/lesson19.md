---
layout: page
title: "W119：HTTP走私入門"
---

# W119：HTTP走私入門

## 一、為什麼要學這個（概念）

HTTP 走私（HTTP Request Smuggling）發生於前後端伺服器（如負載平衡器、反向代理、WAF 與後端應用伺服器）對 HTTP 訊息邊界解析不一致時。攻擊者可發送一組特製請求，讓前端認為這是一個請求，而後端卻解析成兩個請求，導致「多餘」的請求附在後續正常請求之後，被錯誤回應給其他使用者。

學習 HTTP 走私的目的在於理解「HTTP 訊息邊界如何由 `Content-Length` 與 `Transfer-Encoding` 決定」，以及前後端解析不一致帶來的風險：

1. **請求邊界判斷**：HTTP/1.1 透過 `Content-Length`（指定本體位元組數）或 `Transfer-Encoding: chunked`（分塊傳輸）來判斷請求結束。兩者同時出現時，不同伺服器的優先順序可能不同。
2. **走私類型（三種基本技術）**：
   - CL.TE：前端用 `Content-Length` 判斷邊界，後端用 `Transfer-Encoding: chunked` 判斷。
   - TE.CL：前端用 `Transfer-Encoding: chunked` 判斷，後端用 `Content-Length` 判斷。
   - TE.TE：前後端都用 `Transfer-Encoding: chunked`，但透過重複標頭或異常 chunked 格式讓其中一個偏移。
3. **影響**：請求走私可導致受害者的請求被錯誤回應（例如看到他人的資料）、繞過 WAF/代理限制、劫持 Session、跨使用者資料竊取、甚至前進伺服器端請求偽造（SSRF）的變體。
4. **偵測難度**：需要發送特製請求並觀察後端對後續請求的回應是否錯位，通常需在授權環境搭配協作式偵測（如發送一個會造成延遲的走私請求，再發送正常請求觀察是否延遲）。

所有實驗僅限授權環境，且僅使用無害的探測請求，不竊取他人資料、不劫持 Session、不擷取跨使用者回應。

## 二、實作步驟

以下以一個假想的「前端代理 + 後端應用伺服器」架構為例，示範 HTTP 走私偵測概念。請僅在授權環境操作，且僅使用本地架設的代理與後端，不對外部未授權目標發送走私請求。

### 步驟 1：理解請求邊界機制

確認目標是否經過前端代理（Load Balancer、Reverse Proxy、WAF）才到達後端應用伺服器。HTTP 走私需要前後端兩層解析不一致，單一伺服器通常不受影響。

用瀏覽器開發人員工具或 Burp Suite 觀察正常請求，確認是否使用 `Content-Length` 或 `Transfer-Encoding: chunked`。

### 步驟 2：偵測 CL.TE（概念驗證）

CL.TE 指前端依賴 `Content-Length`，後端依賴 `Transfer-Encoding: chunked`。構造一個同時包含兩個標頭的請求，並讓 chunked 本體中藏一個後續請求：

```
POST / HTTP/1.1
Host: target
Content-Length: 6
Transfer-Encoding: chunked

0

GET /redirect HTTP/1.1
X: 
```

前端依據 `Content-Length: 6` 認為請求結束；後端依據 `Transfer-Encoding: chunked` 解析後，可能將 `GET /redirect` 當作下一個請求，附在後續使用者的請求之前。

僅在本地授權環境架設前後端，發送此請求後立即發送一個正常請求，觀察後端回應是否錯位（例如正常請求收到 `/redirect` 的回應）。

### 步驟 3：偵測 TE.CL（概念驗證）

TE.CL 相反：前端依賴 `Transfer-Encoding: chunked`，後端依賴 `Content-Length`。構造前端以 chunked 結束，但後端認為本體尚未結束，導致後續資料被當作新請求。

同樣僅在本地授權環境驗證，觀察後續正常請求是否收到錯誤回應。

### 步驟 4：偵測 TE.TE（概念驗證）

前後端都支援 chunked，但透過重複 `Transfer-Encoding` 標頭或異常 chunked 大小（如負數、超大值），讓其中一端誤判邊界。這是較進階的變體，僅在本地環境概念驗證，不對外部目標嘗試。

### 步驟 5：確認影響範圍（不擷取他人資料）

走私成功後，後續正常請求可能收到不屬於自己的回應。僅觀察「回應是否錯位」這個現象，確認漏洞存在，不讀取、不儲存任何他人使用者的資料或 Session。

### 步驟 6：修復方案（防禦觀點）

從防禦者角度思考如何封閉 HTTP 走私：

- 後端伺服器拒絕同時包含 `Content-Length` 與 `Transfer-Encoding` 的請求（回應 400）。
- 統一使用 HTTP/2 後端連線（HTTP/2 不使用 chunked 與 Content-Length 相同方式判斷邊界，可降低走私風險）。
- 後端採用嚴格的 HTTP 解析，拒絕異常 chunked 格式與重複傳輸編碼標頭。
- 前端代理與後端應用使用相同的請求解析規則與優先順序。
- 使用 `Connection: close` 避免連線重複使用，減少走私後續請求被錯誤回應的機會（但非根本修復）。

## 三、作業清單

完成本課後，請確認你能獨立做到以下項目：

- [ ] 能說明 HTTP 請求邊界如何由 `Content-Length` 與 `Transfer-Encoding: chunked` 決定。
- [ ] 能區分 CL.TE、TE.CL、TE.TE 三種走私類型的基本差異。
- [ ] 能在本地授權環境架設前後端代理，並發送特製請求觀察請求邊界是否錯位。
- [ ] 了解走私成功後，後續正常請求可能收到錯誤回應的影響。
- [ ] 能列出防禦方案：拒絕同時含 CL 與 TE 的請求、後端用 HTTP/2、嚴格解析 chunked、避免連線重複使用。
- [ ] 知道所有 HTTP 走私實驗必須在有授權的本地環境進行，不對外部未授權目標發送走私請求。
- [ ] 不竊取他人資料、不劫持 Session、不擷取跨使用者回應。
- [ ] 不提供或使用任何可自動竊取跨使用者回應的 exploit 腳本。

## 四、分級提示

<details>
<summary>提示 1（基礎）：什麼是 HTTP 走私？</summary>

前後端伺服器對同一個 HTTP 請求的邊界解析不一致，導致前端認為是一個請求，後端卻解析成兩個；多出來的請求會附在後續正常請求之後，造成回應錯位。
</details>

<details>
<summary>提示 2（進階）：CL.TE 與 TE.CL 的差異是什麼？</summary>

CL.TE：前端用 `Content-Length` 判斷邊界，後端用 `Transfer-Encoding: chunked`。TE.CL 則相反，前端用 chunked，後端用 `Content-Length`。兩者都會導致請求邊界偏移，但構造方式不同。
</details>

<details>
<summary>提示 3（破題）：如何確認走私成功而不擷取他人資料？</summary>

發送一個會造成後端延遲或特殊回應的走私請求，隨即發送一個正常請求，若正常請求收到不屬於自己的回應（如延遲或錯誤內容），即代表請求邊界已錯位，僅觀察現象即可，不讀取他人資料。
</details>

<details>
<summary>答案參考（不含 Flag/密碼）</summary>

HTTP 走私的核心是前後端伺服器對請求邊界（`Content-Length` 與 `Transfer-Encoding`）解析不一致，導致多餘請求附在後續正常請求後，造成回應錯位。常見類型為 CL.TE、TE.CL、TE.TE。防禦上應拒絕同時含 CL 與 TE 的請求、採用 HTTP/2 後端連線、嚴格解析 chunked。本課僅提供概念與步驟，不含任何靶機 Flag、密碼或可直接執行的攻擊腳本。
</details>

---

[回中階 Web 課程目錄](../index.html) | [回課程結構](../STRUCTURE.html)
