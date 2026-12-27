---
layout: page
title: W215：GraphQL深入
---

# W215：GraphQL深入


## 為什麼重要

GraphQL 讓客戶端以單一端點靈活查詢資料，但也引入內省攻擊、資料過度暴露、巢狀查詢阻斷服務與資料庫注入等新攻擊面。CTF 進階 GraphQL 題目常要求參賽者透過 `__schema` 與 `__type` 內省發現隱藏欄位、構造深層巢狀查詢耗盡伺服器資源，或利用引數注入讀取敏感資料，理解 GraphQL 型別系統與查詢語法是關鍵。


## 核心概念

- **GraphQL**：以單一 HTTP 端點（通常 `/graphql`）處理查詢、變更與訂閱，客戶端指定想要的欄位，伺服器僅回傳該資料。
- **Schema 與 型別**：定義 Query、Mutation、Subscription 與物件型別，每個欄位有對應類型與解析函數（Resolver）。
- **內省 (Introspection)**：透過 `__schema`、`__type` 查詢伺服器公開的型別、欄位與引數，可發現隱藏 API 與敏感欄位。
- **巢狀查詢 (Nested Query)**：查詢可無限巢狀，惡意構造深層與寬廣查詢可導致阻斷服務（DoS）或資源耗盡。
- **批次查詢 (Batching)**：單一請求內包含多個查詢，可用於枚舉 ID、暴力破解或縮短偵測時間。
- **引數注入**：GraphQL 引數若未經驗證直接拼接至資料庫查詢、系統指令或其他語言，可造成 SQL 注入、命令注入。
- **資料過度暴露**：伺服器回傳客戶端未要求但解析器仍處理的欄位，或內容過多，導致敏感資料外洩。
- **防禦方式**：停用生產環境內省、限制查詢深度與節點數、啟用查詢成本分析、嚴格驗證引數、最小化回傳欄位。


## 實作步驟

1. 確認應用程式是否有 GraphQL 端點，常見路徑為 `/graphql`、`/graphql/console`、`/api/graphql`。
2. 發送內省查詢 `__schema { types { name fields { name type } } }`，列出所有型別與欄位。
3. 使用 `__type(name: "HiddenType")` 查詢特定型別，尋找隱藏的 Mutation、Query 欄位與敏感資料。
4. 根據發現的欄位，構造讀取使用者、旗標或管理員資料的查詢，例如 `query { users { id username password } }`。
5. 產生深層巢狀查詢，例如 `query { user { friend { friend { friend { ... } } } } }`，觀察伺服器回應時間與錯誤。
6. 發送大量批次查詢，用不同 ID 列舉資源，驗證是否缺乏頻率限制。
7. 嘗試在 GraphQL 引數中插入 SQL 注入或命令注入 payload，觀察錯誤訊息與回應異常。
8. 比對需要認證與不需要認證的查詢，找出缺乏授權檢查的欄位。
9. 使用 GraphQL IDE（GraphiQL/GraphQL Playground）或 Burp Suite 反覆測試各類 payload。
10. 撰寫 GraphQL 攻擊腳本，在受控環境驗證內省、資料讀取、DoS 與引數注入的完整流程。


## 作業清單

- [ ] 確認 GraphQL 端點路徑與可用操作（Query/Mutation/Subscription）。
- [ ] 發送 `__schema` 內省查詢，列出所有型別與欄位。
- [ ] 使用 `__type` 查詢可疑或隱藏型別，尋找敏感欄位。
- [ ] 構造查詢讀取使用者、旗標或管理員資料。
- [ ] 產生深層巢狀查詢，觀察伺服器回應與資源消耗。
- [ ] 發送批次查詢枚舉 ID 與資源。
- [ ] 在 GraphQL 引數中嘗試 SQL 注入與命令注入。
- [ ] 比對需認證與不需認證查詢的授權檢查。
- [ ] 驗證資料過度暴露與敏感欄位回傳。
- [ ] 撰寫防禦建議，包括停用內省、深度限制、引數驗證與最小化回傳。


## 分級提示與摺疊答案


### 初級：GraphQL 內省是什麼，駭客可從中取得什麼資訊？

<details>
<summary>提示：內省可查詢伺服器公開的型別、欄位與引數，駭客可發現隱藏 API、敏感欄位與可操作的 Mutation。</summary>

透過 `__schema` 與 `__type`，攻擊者可列出所有 Query、Mutation、欄位名稱與型別，找出未預期公開的管理功能或敏感資料欄位，作為後續攻擊的地圖。
</details>


### 中級：巢狀查詢如何造成阻斷服務，如何測試？

<details>
<summary>提示：構造無限或深層巢狀欄位，迫使解析器遞迴擷取關聯資料，觀察伺服器回應時間變長或回傳錯誤。</summary>

查詢 `user { friend { friend { friend { ... } } } }` 會觸發大量解析器呼叫與資料庫查詢，若無深度與節點數限制，伺服器 CPU、記憶料與連線會被耗盡，造成 DoS。
</details>


### 進階：如何防止 GraphQL 引數注入與資料過度暴露？

<details>
<summary>提示：對每個引數嚴格型別驗證與白名單、停用生產內省、限制查詢深度與成本、Resolver 僅回傳客戶端要求且經授權的欄位。</summary>

引數不直接拼接至資料庫或系統指令，使用參數化查詢與型別檢查；內容僅回傳查詢請求的欄位，並加上授權檢查；生產環境關閉 `__schema` 與 `__type`，或僅對開發人員開放。
</details>


---

> ⚠️ 注意：所有實作僅限於你擁有權限或授權的環境，嚴禁未經授權攻擊第三方系統。本課不提供挑戰題目的 flag 或密碼。


## 延伸閱讀與工具

- GraphQL 官方規格：查詢語言、型別系統與內省。
- OWASP GraphQL 安全指南：內省、深度限制與授權。
- GraphQL IDE：GraphiQL、GraphQL Playground 與 Altair。
- Burp Suite：擷取與修改 GraphQL 請求，測試各類 payload。
- 在qlgraphy / graphw00f：GraphQL 指紋與端點偵測工具。


## 總結

本課介紹了 GraphQL 架構、內省攻擊、巢狀查詢 DoS、批次查詢與引數注入，請完成作業清單並驗證防禦措施，再進入下一課。
