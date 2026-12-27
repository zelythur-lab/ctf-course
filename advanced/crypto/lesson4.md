---
layout: page
title: "C104：AES模式攻擊"
---

# C104：AES模式攻擊

## 為什麼要學這一課

AES 本身是安全的區塊加密，但「模式」決定了如何將多個區塊串接。CTF 題目常把 AES-ECB、CBC、CTR 等模式用錯，導致明文洩漏、可竄改或可重放。本課教你識別各模式的結構弱點，並給出對應攻擊與檢查方法。

模式選錯比金鑰洩漏更常見：ECB 漏圖形規律、CBC 無 MAC 可竄改、CTR nonce 重複等於二次流密碼。懂這些，你就能從密文與加密機制中判斷哪裡可攻。本課不給出題目 flag 或挑戰密碼。

## 實作步驟

### 步驟 1：識別區塊模式

觀察密文長度與重複區塊。ECB 相同明文區塊會產生相同密文區塊，可從密文重複性判斷。CBC、CTR 則每個區塊通常不同，需配合題目描述或加密 oracle 確認。先判斷模式，再選攻擊。

### 步驟 2：ECB 模式攻擊

相同明文 → 相同密文。可用「區塊置換」重組新訊息，或透過 chosen-plaintext oracle 推測未知前綴（逐位比對區塊）。ECB 不提供語意安全，絕不該用於結構化資料（如 JSON、Cookie）。

### 步驟 3：CBC 無 MAC 竄改（Bit-flipping）

CBC 解密時，明文區塊 Pi = Dec(Ci) ⊕ C(i-1)。若沒有 MAC，攻擊者可修改前一個密文區塊 C(i-1) 的位元，使對應明文區塊 Pi 按相同位元翻轉，而不需知道金鑰。常用於竄改 admin=0 改成 admin=1。

### 步驟 4：CTR nonce 重複攻擊

CTR 模式本質上是流密碼：密文 = 明文 ⊕ keystream。若兩筆密文用同一金鑰與 nonce，則 c1 ⊕ c2 = m1 ⊕ m2（two-time pad）。透過已知明文片段或語言模型，可逐位還原兩段明文。切勿重複 (key, nonce) 對。

### 步驟 5：填充與長度資訊

某些模式會回傳錯誤或處理時間，洩漏填充是否正確。這是後續 padding oracle（C105）的基礎。先學會從錯誤訊息與回應長度推斷填充狀態，區分「填充錯誤」與「其他錯誤」。

### 步驟 6：防禦建議

使用經認證的組合模式（AES-GCM、AES-CBC+HMAC），絕不自行組合，並固定 nonce 不重複。CTF 題目反向驗證：若題目給的實作沒用 GCM，通常就是出題漏洞。防禦重點在「不要自發明模式」。

## 常見陷阱與除錯

- ECB 偵測需足夠多的重複區塊；單一區塊重複不足以判斷，要看整體模式。
- CBC bit-flipping 只能翻轉位元，不能任意改寫內容，除非你知道原明文。
- CTR nonce 重複只能得到 m1 ⊕ m2，若兩段明文皆未知則難以完全還原。
- 沒有 MAC 的 CBC/CTR 都易受竄改，加密與完整性必須分開或合併處理。

## 作業清單

- [ ] 編寫腳本偵測 ECB：找出密文中重複的 16 位元組區塊。
- [ ] 實作 CBC bit-flipping：修改密文區塊，使解密後明文目標位元翻轉。
- [ ] 實作 CTR two-time pad：c1 ⊕ c2 得 m1 ⊕ m2，用已知明文還原內容。
- [ ] 以 ECB oracle 推測未知前綴長度與內容（逐區塊比對）。
- [ ] 撰寫模式檢查清單：給定加密函式，判斷是否使用 ECB/CBC/CTR 並標註風險。

## 分級提示與摺疊答案

<details>
<summary>提示 A（入門）：ECB 為什麼會漏圖形？</summary>
ECB 把每個區塊獨立加密，相同明文區塊一定產出相同密文區塊。攻擊者不需金鑰，只需觀察密文重複模式即可推斷明文結構（如圖片、JSON 欄位重複）。
</details>

<details>
<summary>提示 B（中階）：CBC bit-flipping 如何改特定位元？</summary>
Pi = Dec(Ci) ⊕ C(i-1)。在 C(i-1) 的第 j 位元翻轉，Pi 的第 j 位元也會翻轉，而不影響其他區塊。這使攻擊者能在不知金鑰下改變純文字內容。
</details>

<details>
<summary>提示 C（進階）：CTR nonce 重複等於什麼？</summary>
同金鑰同 nonce 產出相同 keystream，c1 ⊕ c2 = (m1 ⊕ KS) ⊕ (m2 ⊕ KS) = m1 ⊕ m2。這是 two-time pad，若知道其中一段明文（或片段），即可還原另一段。切勿重複 (key, nonce) 對。
</details>

<details>
<summary>參考答案（摺疊，僅供自檢，不含題目 flag）</summary>
ECB 偵測：將密文切 16 位元組，找重複出現的區塊。CBC bit-flip：delta = 原字元 XOR 目標字元，把 delta XOR 到前一個密文區塊對應位置。CTR：c1^c2 = m1^m2，用已知明文片段推 keystream 再解另一段。防禦：AES-GCM 或 AES-CBC + HMAC-then-Encrypt，nonce 不重複。
</details>

---

[回 Crypto 課程目錄](STRUCTURE.html) | [回課程目錄](../index.html)
