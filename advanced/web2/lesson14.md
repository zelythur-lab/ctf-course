---
layout: page
title: W214：JWT深入
---

# W214：JWT深入


## 為什麼重要

JSON Web Token（JWT）是廣泛使用的無狀態認證機制，CTF 進階題目常以 JWT 簽章弱點、演算法混淆、金鑰暴力破解與敏感資訊外洩為切入點。理解 JWT 結構、簽章驗證與常見錯誤配置，能讓你從單純讀取 payload 進展到偽造管理員 token、繞過認證或取得旗標。


## 核心概念

- **JWT 結構**：由 Header、Payload、Signature 三段 Base64Url 編碼，以點 `.` 分隔，格式為 `header.payload.signature`。
- **Header**：聲明演算法（`alg`）、類型（`typ`）與金鑰識別（`kid`），例如 `{"alg":"HS256","typ":"JWT"}`。
- **Payload**：載明聲明（Claims），如 `sub`、`exp`、`iat`、`role`、`admin`，Base64Url 編碼後任何人皆可解碼讀取。
- **簽章**：Header 與 Payload 以指定演算法與密鑰簽章，防止內容被竄改；HMAC 使用對稱金鑰，RSA/ECDSA 使用非對稱金鑰。
- **`none` 演算法**：部分驗證程式接受 `alg:none` 且不檢查簽章，攻擊者可直接竄改 payload 並移除簽章。
- **alg 混淆**：將 RS256（非對稱）改為 HS256（對稱），以公開金鑰作為 HMAC 密鑰簽章，驗證程式若誤用公開金鑰驗證將接受偽造 token。
- **金鑰暴力破解**：弱 HMAC 密鑰可透過字典或暴力破解取得，取得後可簽署任意 token。
- **敏感資訊外洩**：開發者可能將密碼、金鑰或個人資料置於 payload，Base64Url 並非加密，可直接解碼讀取。


## 實作步驟

1. 擷取應用程式回傳的 JWT，通常位於 `Authorization: Bearer <token>` 或 Cookie。
2. 將三段 Base64Url 解碼，檢視 Header 與 Payload 內容，尋找角色、權限、使用者 ID 與敏感欄位。
3. 檢查 Header 中的 `alg` 欄位，若為 `none`，嘗試將 `alg` 改為 `none` 並移除簽章段，再重新發送請求。
4. 若為 RS256，嘗試將 `alg` 改為 HS256，以伺服器公開金鑰作為 HMAC 密鑰重新簽章偽造 token。
5. 若為 HS256，使用 `jwt_tool`、`hashcat` 或 John the Ripper 對弱密鑰進行字典與暴力破解。
6. 取得金鑰後，修改 Payload 中的 `role`、`admin`、`sub` 等欄位，用金鑰重新簽章並發送請求。
7. 檢查 `kid` 欄位是否存在 SQL 注入、路徑遍歷或伺服器端請求偽造點，嘗試操控金鑰查詢。
8. 比對原始 token 與偽造 token 的伺服器回應，確認認證繞過與權限提升是否成功。
9. 嘗試過期 token、簽章欠缺或金鑰誤用等組合攻擊，擴大利用面。
10. 撰寫 JWT 攻擊腳本，在受控環境驗證偽造管理員 token 與認證繞過的完整流程。


## 作業清單

- [ ] 擷取應用程式 JWT 並解碼 Header 與 Payload。
- [ ] 檢查 payload 中是否有角色、權限或敏感資訊欄位。
- [ ] 嘗試將 `alg` 改為 `none` 並移除簽章段發送請求。
- [ ] 若為 RS256，嘗試 HS256 混淆攻擊以公開金鑰簽章。
- [ ] 對 HS256 密鑰進行字典與暴力破解。
- [ ] 取得金鑰後修改 payload 欄位並重新簽章。
- [ ] 檢查 `kid` 欄位是否存在注入或路徑遍歷點。
- [ ] 比對偽造 token 與原始 token 的伺服器回應。
- [ ] 驗證認證繞過與權限提升是否成功。
- [ ] 撰寫防禦建議，包括強制演算法、強密鑰、簽章驗證與 payload 最小化。


## 分級提示與摺疊答案


### 初級：JWT 的三段分別代表什麼，哪段可直接解碼讀取？

<details>
<summary>提示：Header 與 Payload 均為 Base64Url 編碼，任何人可解碼讀取；只有 Signature 需要金鑰才能產生與驗證。</summary>

第一段 Header 聲明演算法與類型，第二段 Payload 放聲明資料，第三段 Signature 是簽章。Header 與 Payload 並非加密，可直接 Base64Url 解碼查看內容。
</details>


### 中級：alg 混淆攻擊如何讓 RS256 token 被偽造？

<details>
<summary>提示：將 `alg` 從 RS256 改為 HS256，以伺服器公開金鑰作為 HMAC 對稱密鑰簽章，部分驗證程式會誤用公開金鑰驗證而接受偽造 token。</summary>

RS256 用私密金鑰簽章、公開金鑰驗證；若驗證程式根據 `alg` 動選擇 HMAC，攻擊者改為 HS256 並用公開金鑰當 HMAC 金鑰簽章，伺服器用同一公開金鑰驗證時會匹配，偽造 token 即被接受。
</details>


### 進階：如何安全驗證 JWT 並防止金鑰外洩？

<details>
<summary>提示：強制指定演算法與金鑰類型、拒絕 `none`、使用強隨機密鑰、不將敏感資料放在 payload、驗證簽章與過期時間。</summary>

伺服器應固定接受單一演算法（如僅 RS256），不根據 `alg` 欄位動切換；拒絕 `alg:none`；HMAC 使用高熵隨機金鑰；payload 只放非敏感聲名；每次請求都驗證簽章與 `exp`，並將 `kid` 對應至受信任金鑰庫。
</details>


---

> ⚠️ 注意：所有實作僅限於你擁有權限或授權的環境，嚴禁未經授權攻擊第三方系統。本課不提供挑戰題目的 flag 或密碼。


## 延伸閱讀與工具

- RFC 7519 JSON Web Token (JWT) 官方規格。
- OWASP JWT 防禦清單：演算法、金鑰管理與聲明驗證。
- jwt_tool：JWT 滲透測試與簽章攻擊工具。
- PyJWT / node-jsonwebtoken：常見程式庫的安全設定說明。
- PortSwigger Web Security Academy：JWT 攻擊實驗。


## 總結

本課介紹了 JWT 結構、簽章機制、none 演算法、alg 混淆與金鑰破解，請完成作業清單並驗證防禦措施，再進入下一課。
