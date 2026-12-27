---
layout: page
title: W216：WebSocket深入
---

# W216：WebSocket深入


## 為什麼重要

WebSocket 提供雙向即時通訊，常用於聊天、協作編輯與遊戲伺服器，但也引入認證繞過、跨站 WebSocket 劫持、消息操作與伺服器端請求偽造等新攻擊面。CTF 進階 WebSocket 題目常要求參賽者攔截與修改即時訊息、冒充其他使用者、透過 WebSocket 探勘內網或執行伺服器端操作，理解握手機制、訊息幀與認證流程是關鍵。


## 核心概念

- **WebSocket 握手**：客戶端以 HTTP `Upgrade: websocket` 請求建立連線，伺服器回應 `101 Switching Protocols`，之後雙方以幀格式雙向傳輸。
- **Origin 檢查**：握手請求中的 `Origin` 標頭常用於防止跨站請求，但若驗證寬鬆或可偽造，攻擊者可從惡意網頁建立連線。
- **認證與 Session**：WebSocket 連線通常於握手時攜帶 Token 或 Cookie，若伺服器不驗證或 token 可竊取，攻擊者可冒充受害者。
- **訊息操作**：客戶端發送的 JSON 或文字訊息若未經驗證直接處理，可造成注入、權限提升或資料竄改。
- **伺服器端請求偽造 (SSRF)**：部分 WebSocket 伺服器根據客戶端訊息向外部或內網發起連線，可被利用探勘內部資源。
- **跨站 WebSocket 劫持 (CSWSH)**：攻擊者從受害者瀏覽器建立至目標 WebSocket 的連線，若無 Origin 與 Token 保護，可讀取或傳送訊息。
- **防禦方式**：嚴格驗證 Origin、每個連線與訊息皆做認證與授權、輸入驗證與型別檢查、限制連線頻率與訊息大小。


## 實作步驟

1. 使用瀏覽器開發人員工具或 Burp Suite 擷取 WebSocket 握手請求，觀察 `Upgrade`、`Connection`、`Sec-WebSocket-Key` 與 `Origin` 標頭。
2. 檢查握手請求是否攜帶認證資訊（Cookie、Authorization 或查詢參數 Token），並確認伺服器是否驗證。
3. 嘗試從不同 `Origin` 發送握手請求，觀察伺服器是否拒絕跨站來源，驗證 Origin 檢查是否嚴格。
4. 攢取並重放 WebSocket 訊息，修改 JSON 欄位（如 `userId`、`role`、`action`），觀察伺服器回應與操作結果。
5. 嘗試冒充其他使用者，將訊息中的使用者 ID 改為目標使用者，發送後查看是否可讀取或修改對方資料。
6. 使用 Burp Suite WebSocket 歷史紀錄，尋找可造成注入的欄位，插入 SQL、指令或腳本 payload。
7. 若伺服器依訊息向外部連線，構造指向內網或可控伺服器的 WebSocket 訊息，驗證 SSRF 與內網探勘。
8. 建立跨站網頁從受害者瀏覽器連線至目標 WebSocket，嘗試讀取或傳送訊息，驗證 CSWSH。
9. 比對經過認證與未經過認證的連線行為，找出缺乏授權檢查的訊息處理邏輯。
10. 撰寫 WebSocket 攻擊腳本，在受控環境驗證訊息竄改、認證繞過與 SSRF 的完整流程。


## 作業清單

- [ ] 擷取 WebSocket 握手請求，檢查 Upgrade 與 Origin 標頭。
- [ ] 確認連線時的認證資訊（Cookie、Token）與伺服器驗證方式。
- [ ] 從不同 Origin 發送握手請求，測試跨站防護是否嚴格。
- [ ] 攢取並重放 WebSocket 訊息，修改 JSON 欄位測試竄改。
- [ ] 嘗試將訊息中的使用者 ID 改為其他使用者，驗證冒充攻擊。
- [ ] 在訊息欄位插入注入 payload，觀察錯誤與回應異常。
- [ ] 構造讓伺服器向內網或外部連線的訊息，驗證 SSRF。
- [ ] 從跨站網頁建立 WebSocket 連線，測試 CSWSH。
- [ ] 比對需認證與不需認證連線的授權檢查。
- [ ] 撰寫防禦建議，包括 Origin 驗證、每訊息授權與輸入驗證。


## 分級提示與摺疊答案


### 初級：WebSocket 與一般 HTTP 請求有什麼不同？

<details>
<summary>提示：HTTP 是無狀態的請求-回應，WebSocket 握手後建立持續雙向連線，雙方可隨時主動傳送訊息。</summary>

WebSocket 先以 HTTP 握手升級協議，之後以幀格式雙向即時傳輸，不需每次都重新發請求，適合聊天與即時更新，但也意味連線會維持較久且狀態較複雜。
</details>


### 中級：如何測試 WebSocket 的跨站與認證防護？

<details>
<summary>提示：檢查握手請求的 Origin 標頭是否被嚴格比對，並確認每個連線與訊息都有獨立的 Token 或 Session 驗證。</summary>

從攻擊者控制的網頁發送握手請求，若伺服器未檢查 Origin 或接受任意來源，即可能發生 CSWSH；握手時若不驗證 Token 或 Cookie，任何人皆可建立連線並冒充使用者。
</details>


### 進階：如何防止 WebSocket 訊息注入與伺服器端請求偽造？

<details>
<summary>提示：對每個進出訊息做型別與結構驗證、每個連線與訊務執行認證與授權、不根據客戶端訊息直接向內部或外部發起連線。</summary>

訊息內容不直接拼接至資料庫或系統指令，使用參數化查詢；伺服器根據驗證後的使用者身分決定可執行操作；若需向外部連線，僅允許白名單網域並獨立驗證，避免客戶端完全控制目標地址。
</details>


---

> ⚠️ 注意：所有實作僅限於你擁有權限或授權的環境，嚴禁未經授權攻擊第三方系統。本課不提供挑戰題目的 flag 或密碼。


## 延伸閱讀與工具

- RFC 6455 The WebSocket Protocol 官方規格。
- OWASP WebSocket 安全指南：Origin、認證與訊息驗證。
- Burp Suite：WebSocket 歷史紀錄、訊息攔截與重放。
- 瀏覽器開發人員工具：Network 面板查看 WebSocket 框架與訊息。
- ws / Socket.IO：常見 WebSocket 程式庫的安全設定說明。


## 總結

本課介紹了 WebSocket 握手、Origin 檢查、認證、訊息操作、SSRF 與跨站劫持，請完成作業清單並驗證防禦措施，再進入下一課。
