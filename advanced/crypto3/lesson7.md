---
layout: page
title: "C307：密碼協議研究"
---

# C307：密碼協議研究

## 1 為什麼要研究密碼協議

協議是系統安全的根基，握手、鍵交換與認證的邏輯漏洞往往比底層密碼更易被利用。TLS 1.3、Noise、OPAQUE 與 Signal 雙鼠都是實務中常見的協議。實際上：

- TLS 1.3 握手決定會話鑰與伺服器認證方式。
- Noise 協議框架提供可組裝的輕量握手模式。
- OPAQUE 實現不洩漏密碼的登錄與金鑰存取。
- Signal 雙鼠（X3DH / Double Ratchet）提供前向安全與自我療癒。
- 了解協議能幫你分析握手狀態機、重播與中間人類賽題。

## 2 研究方向

- TLS 1.3 握手與鍵交換（RFC 8446）。
- Noise 協議框架與握手模式（NN, NK, NK1, XK...）。
- OPAQUE 密碼雜湊處理與登錄流程。
- Signal 雙鼠演化：X3DH 初始鑰交換與 Double Ratchet 訊息鑰演進。
- 認證加密（AEAD）：AES-GCM、ChaCha20-Poly1305 與 nonce 重複風險。
- 協議形式驗證：Tamarin 與 ProVerif 的自動化證明。

## 3 閱讀步驟

1. 閱讀 TLS 1.3 RFC 8446 握手流程，理解 ClientHello / ServerHello 與金鑰派生。
2. 學習 Noise 協議模式，比較 NN、NK、NK1 在身分隱藏上的差異。
3. 閱讀 OPAQUE 論文，理解預處理與登錄不洩漏密碼的機制。
4. 研究 Signal 雙鼠前後向安全與自我療癒機制。
5. 使用 Tamarin 或 ProVerif 驗證簡單協議的保密性與認證性。
6. 撰寫常見協議錯誤清單（nonce 重複、重播、中間人）。

## 4 作業清單

1. 用 openssl 擷取 TLS 1.3 ClientHello 與 ServerHello，記錄擴充與套件。
2. 用 noiseprotocol 函式庫實作一條 NK 通道，交換加密訊息。
3. 閱讀 OPAQUE 論文預處理流程，畫出註冊與登錄時序圖。
4. 實作簡單 Double Ratchet 鑰演進，驗證訊息鑰隨輪次更新。
5. 寫一個 Tamarin 協議模型，驗證簡單挑戰回應協議的重播防護。
6. 撰寫 AEAD nonce 重複風險評估，說明重複 nonce 的後果。

## 5 賽題方向

CTF 協議題目常見型態：

- 重播與中間人：捕獲的握手訊息被重新發送或轉發。
- 握手狀態機繞過：跳過某個階段直接進入加密通道。
- AEAD nonce 重複：同一金鑰與 nonce 用於多條訊息，導致金鑰流洩漏。
- 協議邏輯漏洞：伺服器未驗證證書鏈，或接受自我簽名證書。

拆解步驟：

1. 識別協議版本與握手訊息順序。
2. 檢查每個階段的驗證是否完整（簽章、MAC、證書鏈）。
3. 嘗試重播舊訊息，看伺服器是否接受。
4. 檢查 nonce 使用是否重複，或 IV 是否可預測。
5. 若涉及 TLS，測試是否接受弱套件或降級協議。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 不要只看密碼演算法，先看協議流程：哪一個訊息來自誰、哪一個欄位有簽章、哪一個階段可以被跳過。

### 提示 B（中等）

> 捕獲兩次相同的握手，比較 nonce 或隨機數是否重複。若 AEAD 的 nonce 與金鑰組合重複，可推導金鑰流並解密其他訊息。

### 提示 C（直接）

> 若伺服器接受 ClientHello 中的「無認證」模式，且後續不檢查伺服器證書，可進行中間人攻擊，轉發客戶端訊息至真實伺服器。

<details>
<summary>練習 1 方向（TLS 1.3 擷取）</summary>

用 openssl s_client -tls1_3 連線目標，觀察 ClientHello 攜帶的 supported_groups 與 signature_algorithms。確認伺服器選用的金鑰交換群與簽章演算法。

</details>

<details>
<summary>練習 2 方向（Noise NK 通道）</summary>

使用 noiseprotocol 建立 NK 模式雙方通道，發送一條訊息後確認對方能解密，且第三方無共享鑰時無法解密。

</details>

<details>
<summary>練習 3 方向（Double Ratchet）</summary>

實作雙方根鑰與發送鑰/接收鑰的演進，每發送一訊息即更新鑰，驗證舊訊息鑰洩漏不影響新訊息安全（前向安全）。

</details>

## 7 小結

密碼協議決定了鑰如何交換與身分如何認證，是系統安全的第一道防線。掌握 TLS 1.3、Noise、OPAQUE 與 Signal 雙鼠，並搭配 Tamarin 形式驗證，能有效分析握手與協議類賽題。下一課將轉向量子攻擊。
