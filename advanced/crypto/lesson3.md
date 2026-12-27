---
layout: page
title: "C103：橢圓曲線攻擊"
---

# C103：橢圓曲線攻擊

## 為什麼要學這一課

ECC 在參數選擇正確時很安全，但 CTF 題目常故意給出脆弱曲線：階數為合數、小階、異構脆弱、或重複 nonce。本課教你如何從簽章或加密資料中利用這些弱點恢復私鑰，或直接繞過驗證。

掌握這些攻擊後，你能快速識別「這條曲線有問題」，並選擇 Pohlig-Hellman、畸變曲線（MOV/ Frey-Rück）或重複 nonce 攻擊，而不會盲目嘗試暴力破解離散對數。本課不給出題目 flag，只講解攻擊方法與前提條件。

## 實作步驟

### 步驟 1：檢查曲線階數

計算曲線上點的總數 #E(Fp) 以及基點 G 的階 n。若 #E 為光滑數（只有小質因數），Pohlig-Hellman 可將 ECDLP 分解為多個小階離散對數，大幅降低難度。SageMath 可直接用 E.order() 與 G.order() 取得。

### 步驟 2：Pohlig-Hellman 分解

將階 n 分解為質數冪乘積 n = ∏ p_i^e_i。對每個小階 p_i，解出 d mod p_i^e_i，再用中國餘式定理合併得到 d mod n。小階離散對數可 baby-step giant-step 或直接暴力。階越光滑，攻擊越容易。

### 步驟 3：異構映射攻擊（MOV / Frey-Rück）

若曲線的嵌入程度 k 很小，可透過 Weil pair 或 Tate pair 將 ECDLP 降到有限體 GF(p^k) 上的離散對數，再用索引計算法解。這對畸變曲線特別有效，SageMath 有內建 pair 操作。若 k 很大，MOV 沒用。

### 步驟 4：重複 nonce 攻擊（ECDSA）

ECDSA 簽章每次都要用隨機 k。若兩個簽章用同一 k，則可從兩組 (r, s1, s2) 與訊息雜湊 z1, z2 直接算出私鑰 d：k = (z1 - z2) / (s1 - s2) mod n，d = (s1·k - z1) / r mod n。此攻擊不需解 ECDLP。

### 步驟 5：小階點攻擊

若基點或公開鑰的階很小，直接 brute force 該階範圍內的私鑰即可。檢查 Q 的階是否遠小於曲線階，若是則優先嘗試。小階點常出現在參數生成不當的題目。

### 步驟 6：驗證私鑰

用還原的 d 簽章新訊息，或計算 d·G 是否等於公開鑰 Q，確認結果正確。若驗證失敗，重新檢查階數分解與模反元素計算。不要將未驗證的結果當成答案。

## 常見陷阱與除錯

- 不要假設所有曲線都適合 Pohlig-Hellman：階必須光滑，若含大質數因數則該部分仍困難。
- MOV 攻擊需嵌入程度 k 很小，k 大時有限體離散對數同樣困難，攻擊失效。
- 重複 nonce 攻擊需兩簽章使用相同 r 且相同 k，單一簽章無法應用。
- 小階點攻擊只適用於基點或公開鑰階明顯小於曲線階的情況。

## 作業清單

- [ ] 用 SageMath 計算給定曲線的階 #E(Fp) 與基點階 n，判斷是否光滑。
- [ ] 實作 Pohlig-Hellman，將 ECDLP 分解為小階離散對數並合併私鑰。
- [ ] 實作 ECDSA 重複 nonce 攻擊，從兩組簽章恢復私鑰 d。
- [ ] 嘗試異構映射（MOV）將 ECDLP 降到有限體解（小嵌入程度曲線）。
- [ ] 撰寫私鑰驗證腳本：計算 d·G，比對公開鑰 Q。

## 分級提示與摺疊答案

<details>
<summary>提示 A（入門）：為什麼階數為光滑數比較危險？</summary>
Pohlig-Hellman 能把大階離散對數拆成若干個小質數階的離散對數，每個小階都能用 baby-step giant-step 或暴力快速解，最後用 CRT 合併。階越光滑，攻擊越容易。
</details>

<details>
<summary>提示 B（中階）：ECDSA 重複 nonce 如何算出私鑰？</summary>
兩簽章共用 k：s1 = k⁻¹(z1 + r·d), s2 = k⁻¹(z2 + r·d)。兩式相減得 s1 - s2 = (z1 - z2)/k，所以 k = (z1 - z2)/(s1 - s2) mod n，再帶回求 d = (s1·k - z1)/r mod n。
</details>

<details>
<summary>提示 C（進階）：MOV 攻擊的前提是什麼？</summary>
曲線的嵌入程度 k 必須很小，使得 Weil/Tate 雙線性映射可把 E(Fp) 上的 ECDLP 降到 GF(p^k) 上。若 k 很大，有限體離散對數同樣困難，MOV 就沒用。SageMath 可用 E.tate_pairing 或 E.weil_pairing。
</details>

<details>
<summary>參考答案（摺疊，僅供自檢，不含題目 flag）</summary>
階數：SageMath E.order(), G.order()。Pohlig-Hellman：n 分解，每小階解 d mod p^e，CRT 合併。重複 nonce：k=(z1-z2)*inv(s1-s2)%n, d=(s1*k-z1)*inv(r)%n。驗證：d*G == Q。MOV：embedding_degree() 小則用 pairing 降維。
</details>

---

[回 Crypto 課程目錄](STRUCTURE.html) | [回課程目錄](../index.html)
