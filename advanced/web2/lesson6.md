---
layout: page
title: W206：SAML 攻擊
---

# W206：SAML 攻擊


## 為什麼重要

SAML（Security Assertion Markup Language）是企業單一登入（SSO）常用的以 XML 為基礎的身分驗證協議。身分提供者（IdP）簽發 SAML 斷言（Assertion），服務提供者（SP）驗證後登入使用者。由於 SAML 依賴 XML 簽章與解析，實作上的不一致（XML 偽簽章、元資料操縱、斷言竄改、重放攻擊）可導致身分繞過、帳戶接管或權限提升。CTF 進階題目常出現 SAML Response 被修改、簽章驗證繞過、或元資料指向攻擊者控制的 IdP。


## 核心概念

- **身分提供者 (IdP)**：負責驗證使用者身分並簽發 SAML 斷言的伺服器。

- **服務提供者 (SP)**：接受 SAML 斷言並為使用者建立本地 session 的應用程式。

- **SAML Response / Assertion**：IdP 回傳的 XML，包含使用者身分資訊（NameID、屬性）與簽章。

- **簽章驗證**：SP 使用 IdP 的公開金鑰驗證 SAML Response 的簽章，確保未遭竄改。

- **XML Signature Wrapping**：攻擊者將簽章元素移動或包覆，讓 SP 驗證到有效簽章，但實際使用的斷言內容已被替換。

- **元資料 (Metadata) 操縱**：SP 從 IdP 元資料取得公開金鑰與端點，若元資料可被攻擊者修改，SP 會信任攻擊者控制的 IdP。

- **重放攻擊 (Replay Attack)**：截取有效的 SAML Response，多次重新提交，若 SP 未檢查 `IssueInstant` 或 `InResponseTo` 可重複登入。

- **NameID 操縱**：修改斷言中的 NameID（使用者識別），以其他使用者身分登入。

- **XML 外部實體 (XXE)**：部分 SAML 解析器未禁用 XXE，可透過惡意 XML 讀取伺服器檔案。


## 實作步驟

1. 架設一個簡易的 SAML SP 與 IdP（可使用 python-saml 或 node-saml 套件），兩者在本地以不同通訊埠運行。
2. 使用 IdP 以正常使用者身分登入，截取 SAML Response XML，觀察 `<saml:Assertion>` 與 `<ds:Signature>` 結構。
3. 嘗試修改 SAML Response 中的 `NameID` 或屬性值（例如 `email` 改為 `admin@example.com`），重新提交給 SP，觀察是否以管理員身分登入。
4. 嘗試 XML Signature Wrapping：將原始簽章複製一份至另一個位置，將惡意斷言包覆於簽章內，使 SP 驗證通過但讀取到惡意內容。
5. 修改 IdP 元資料 XML，將 `SingleSignOnService` 位址與公開金鑰指向攻擊者控制的伺服器，SP 下載元資料後信任攻擊者簽發的斷言。
6. 截取一個有效的 SAML Response，在 SP 未檢查 `IssueInstant` 的情況下多次重新提交（重放攻擊）。
7. 使用 `xmllint` 或 XML 解析器比對 SP 對不同 XML 命名空間、註解、空白字元的容錯行為，尋找解析差異。
8. 使用 Burp Suite SAML 提示工具或自製腳本自動化修改 SAML Response 並重新提交。
9. 嘗試在 SAML Response 中插入 XXE payload，讀取 SP 伺服器上的敏感檔案。
10. 撰寫一份 SAML Response 安全檢查清單。


## 作業清單

- [ ] 架設本地 SAML SP 與 IdP，完成正常單一登入流程。

- [ ] 截取 SAML Response 並修改 `NameID`，嘗試以其他使用者身分登入。

- [ ] 複現 XML Signature Wrapping 攻擊，使 SP 接受竄改的斷言。

- [ ] 修改 IdP 元資料，使 SP 信任攻擊者控制的 IdP。

- [ ] 複現 SAML Response 重放攻擊，同一回應多次登入成功。

- [ ] 撰寫防禦建議：嚴格驗證簽章、鎖定元資料來源、檢查 `IssueInstant` 與 `InResponseTo`、禁止簽章包覆、使用 HTTPS。

- [ ] 在本地環境驗證加入防禦後上述攻擊皆失效。

- [ ] 撰寫一份 SAML Response 安全檢查清單。

- [ ] 測試 XXE 對 SAML 解析器的影響。

- [ ] 比對不同 SAML 庫對 XML 命名空間的容錯差異。


## 分級提示與摺疊答案


### 初級：SAML 與 OAuth 的主要差異是什麼？

<details>
<summary>提示：SAML 是以 XML 為基礎的身分驗證協議（驗證你是誰），OAuth 是以 JSON/HTTP 為基礎的授權協議（允許存取什麼資源）。</summary>

SAML 適合企業單一登入，由 IdP 簽發 XML 斷言給 SP；OAuth 適合第三方應用存取資源，核發 access token。兩者可互補（OpenID Connect 在 OAuth 上建立身分層），但協議結構與威脅模型不同。
</details>



### 中級：XML Signature Wrapping 攻擊的核心思路是什麼？

<details>
<summary>提示：攻擊者不破解簽章，而是複製合法簽章到惡意 XML 結構中，讓驗證器驗證到有效簽章，但應用程式讀取到被竄改的斷言內容。</summary>

SAML Response 包含簽章與斷言。攻擊者將合法簽章元素移動至包覆惡意斷言的位置，SP 驗證簽章時驗證的是原始合法內容，但應用程式解析時讀取的是惡意斷言，導致簽章通過但內容被竄改。
</details>



### 進階：如何防禦 SAML 元資料被操縱？

<details>
<summary>提示：SP 不應動態從不信任來源下載元資料，應將 IdP 元資料靜態內建，並透過 HTTPS 與簽章驗證元資料完整性。</summary>

將 IdP 元資料檔案固定在 SP 設定中，停用動態元資料擷取；若必須動態擷取，僅允許 HTTPS 並驗證元資料簽章；嚴格比對 `Issuer` 與預期的 IdP 實體 ID，防止元資料被替換為攻擊者控制的 IdP。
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
