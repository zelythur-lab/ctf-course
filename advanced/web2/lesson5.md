---
layout: page
title: W205：OAuth 攻擊
---

# W205：OAuth 攻擊


## 為什麼重要

OAuth 2.0 是業界標準的授權協議，讓第三方應用程式代表使用者存取資源，而不需取得使用者密碼。由於 OAuth 涉及多方（使用者、授權伺服器、用戶端應用、資源伺服器）與多次重新導向，設定錯誤或實作不當會導致授權碼竊取、token 外洩、帳戶接管。CTF 題目常出現 `redirect_uri` 不嚴格驗證、state 參數缺失、implicit flow 濫用、以及 PKCE 缺失等問題。


## 核心概念

- **授權碼流程 (Authorization Code Flow)**：用戶端將使用者導向授權伺服器，取得授權碼，再伺服器端用授權碼換取 access token。

- **隱含流程 (Implicit Flow)**：access token 直接透過 URL 片段回傳給瀏覽器，較不安全，已被建議淘汰。

- **redirect_uri**：授權完成後授權伺服器重新導向的 URL，若未嚴格比對，可被攻擊者竄改為惡意網址。

- **state 參數**：用於防止 CSRF 與串接攻擊，缺失或可預測時可導致授權碼被攻擊者取得。

- **PKCE (Proof Key for Code Exchange)**：防止公用用戶端（SPA、行動 App）的授權碼攔截攻擊，缺失時易受拦截。

- **access token / refresh token 外洩**：token 儲存在本地儲存或 URL 片段，可被 XSS 或瀏覽器歷史紀錄竊取。

- **範圍 (Scope) 濫用**：申請過大的權限範圍，或伺服器未檢查用戶端是否有權申請該範圍。

- **前置 URL 比對繞過**：用戶端僅比對 `redirect_uri` 前置字串，攻擊者可使用 `https://trusted.evil.com/callback` 繞過。


## 實作步驟

1. 架設一個簡易的 OAuth 2.0 授權伺服器（Node.js Express），包含 `/authorize` 與 `/token` 端點。
2. 建立一個用戶端應用，註冊 `redirect_uri` 為 `https://client.example.com/callback`。
3. 嘗試在授權請求中將 `redirect_uri` 改為 `https://attacker.com/callback`，觀察授權伺服器是否嚴格比對與允許重新導向。
4. 在不帶 `state` 參數的情況下完成授權流程，用攻擊者控制的頁面誘使用者點擊，觀察授權碼是否洩漏。
5. 構造一個 CSRF 攻擊：攻擊者先自行取得授權碼，再誘使用者使用該授權碼完成登入，導致攻擊者與使用者共享同一個 session（帳戶接管）。
6. 嘗試 Implicit Flow，access token 直接出現在 URL `#access_token=...`，用惡意網頁讀取 `location.hash` 竊取 token。
7. 省略 PKCE，用惡意程式攔截授權碼並直接向 `/token` 端點換取 access token。
8. 使用 Burp Suite 攔截授權回應，修改 `scope` 參數為 `admin,read,write`，觀察伺服器是否核發更高權限的 token。
9. 嘗試前置 URL 比對繞過：註冊 `redirect_uri` 為 `https://trusted.com/callback`，實際使用 `https://trusted.com.evil.com/callback`。
10. 撰寫一個 OAuth 攻擊自動化腳本，串聯授權碼竊取與 token 換取。


## 作業清單

- [ ] 架設本地 OAuth 2.0 授權伺服器與用戶端應用。

- [ ] 複現 `redirect_uri` 不嚴格驗證導致的授權碼外洩。

- [ ] 複現缺少 `state` 參數導致的 CSRF 帳戶接管。

- [ ] 複現 Implicit Flow 中 access token 透過 URL 片段外洩。

- [ ] 撰寫一個 PKCE 攻擊腳本，攔截授權碼並換取 token。

- [ ] 嘗試修改 `scope` 取得更高權限的 access token。

- [ ] 撰寫防禦建議：嚴格比對 `redirect_uri`、強制 `state`、使用 PKCE、採用 Authorization Code Flow with PKCE、短效 token。

- [ ] 在本地環境驗證加入防禦後上述攻擊皆失效。

- [ ] 撰寫一份 OAuth 安全檢查清單。

- [ ] 測試前置 URL 比對繞過是否成功。


## 分級提示與摺疊答案


### 初級：OAuth 中 `state` 參數的用途是什麼？

<details>
<summary>提示：`state` 用於將授權請求與回應綁定，防止攻擊者將自己取得的授權碼綁定到受害者的 session 上（CSRF 防護）。</summary>

用戶端在導向授權伺服器前產生隨機 `state`，授權伺服器回應時會將相同 `state` 返回。用戶端驗證 `state` 是否一致，不一致則拒絕。缺少 `state` 時，攻擊者可預先取得授權碼並誘使使用者使用該碼登入，造成帳戶綁定到攻擊者。
</details>



### 中級：為什麼 `redirect_uri` 必須嚴格比對，不能只比對 domain？

<details>
<summary>提示：若只比對 domain，攻擊者可使用 `https://evil.example.com/callback` 或 `https://example.com.evil.com/callback` 繞過。</summary>

嚴格比對要求完整 URI 字串（包括 scheme、host、port、path）必須與註冊值完全相同。僅比對 domain 會被子域名繞過或類似域名惡意網址利用，導致授權碼發送到攻擊者控制的端點。
</details>



### 進階：PKCE 如何防止公用用戶端的授權碼攔截？

<details>
<summary>提示：PKCE 在授權請求前產生 code_verifier，將其雜湊後的 code_challenge 發送給授權伺服器，換取 token 時需回傳原始 code_verifier 驗證。</summary>

即使攻擊者攔截了授權碼，沒有對應的 code_verifier 也無法向 `/token` 端點換取 access token。適用於無法安全儲存 client_secret 的 SPA 與行動 App，應與 Authorization Code Flow 搭配使用。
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
