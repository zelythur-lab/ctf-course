---
layout: page
title: "C101：RSA攻擊進階"
---

# C101：RSA攻擊進階

## 為什麼要學這一課

RSA 是 CTF Crypto 最常見的公開金鑰密碼系統，也是考「數論與邊界條件」的重頭戲。入門課只教「給 p, q 直接解密」，中階則要在「只給 n, e, c」的情況下，透過弱金鑰、小私鑰、共用因數、廣播攻擊等線索還原明文。

RSA 的安全性建立在大整數分解的困難性，但實作中常出現參數生成不當、重複使用或小指數等弱點，這正是攻擊的切入點。掌握這些攻擊，能讓你從題目給的參數中快速判斷哪條路可走，不會在大數分解上浪費時間。本課不給出任何題目 flag 或挑戰密碼，只講解方法與原理。

## 實作步驟

### 步驟 1：盤點給定參數

題目通常給 n, e, c，有時也給 p, q, d。先印出 n 的位元長度，觀察 e 是否為小值（3、17、65537）。若題目給兩組共用同一 n 的密文，優先考慮共模攻擊。列出所有已知參數，再決定攻擊順序。

```python
from sympy import factorint, continued_fraction_iterator, integer_nthroot
from math import gcd
```

### 步驟 2：嘗試弱私鑰攻擊（Wiener）

當 d 很小（d < n^0.25 / 3）時，可用連分數展開 e/n 還原 d。把 e/n 展開為連分數，逐項當作 k/d 候選，驗證 e·d ≡ 1 (mod φ(n)) 是否成立。若 d 不夠小，Wiener 會失敗，改考慮 Boneh-Durfee（見 C109 格攻擊）。

### 步驟 3：共模攻擊（Common Modulus Attack）

兩筆密文 c1, c2 用同一 n 但不同 e1, e2，且 gcd(e1, e2) = 1。用擴展歐幾里得找 s1, s2 使 s1·e1 + s2·e2 = 1，則 m = c1^s1 · c2^s2 mod n。指數為負時，先求底數的模反元素，再做快速冪。

### 步驟 4：廣播攻擊（Håstad Broadcast Attack）

同一明文 m 用小 e 傳送給多個受者，收集 ≥ e 份密文 c_i = m^e mod n_i。用中國餘式定理 (CRT) 合併得到 m^e mod (n1·n2·...)，再開 e 次方根還原 m。此攻擊要求 e 越小越易成功。

### 步驟 5：Fermat 分解法

當 p, q 很接近時，n = a² - b² 可快速分解。從 a = ⌈√n⌉ 開始，逐次檢查 a² - n 是否為完全平方數 b²，則 p = a - b, q = a + b。此法對 p 與 q 位元差較小的 RSA 特別有效。

### 步驟 6：驗證結果

用還原的 d 或 p, q 解密 c，檢查明文是否合理（可讀文字、flag 格式）。若解出的內容是亂碼，代表攻擊路徑錯誤，換下一條。不要將錯誤結果當成答案提交。

## 常見陷阱與除錯

- 不要假設所有 RSA 都能直接分解：大 n 且 p、q 隨機時，分解在計算上不可行，必須找其他弱點。
- e 很小並不代表一定能廣播攻擊：需收集足夠數量（≥ e）的同明文密文，且明文必須完全相同。
- Wiener 攻擊有嚴格上界 d < n^0.25 / 3，超過此範圍會失敗，不要強行套用。
- 共模攻擊要求兩個 e 互質，且兩筆密文使用完全相同的 n。

## 作業清單

- [ ] 撰寫 Wiener 攻擊腳本，搭配連分數展開還原 d，驗證 ed ≡ 1 mod φ(n)。
- [ ] 實作共模攻擊，給定兩組 (n, e1, c1), (n, e2, c2) 還原明文 m。
- [ ] 實作小 e 廣播攻擊，收集 ≥ e 份密文用 CRT 還原 m，再開方根。
- [ ] 實作 Fermat 分解，測試 p 與 q 接近的情況，計算分解時間。
- [ ] 撰寫一個自動偵測模組：輸入 n, e, c，輸出建議的攻擊路徑與優先順序。

## 分級提示與摺疊答案

<details>
<summary>提示 A（入門）：從什麼參數開始分析？</summary>
先看 e 的大小。e 很小（如 3）優先考慮廣播或 Coppersmith；e 正常（65537）但 n 小則考慮分解；有兩筆同 n 密文則考慮共模攻擊。列出所有已知參數，再決定攻擊順序。
</details>

<details>
<summary>提示 B（中階）：Wiener 攻擊的適用條件是什麼？</summary>
d 必須足夠小，大約 d < n^(0.25) / 3。用連分數把 e/n 展開，每一項當作 k/d 候選，驗證 e·d ≡ 1 (mod φ(n))。若 d 不夠小，Wiener 會失敗，改考慮 Boneh-Durfee 或其他 lattice 攻擊。
</details>

<details>
<summary>提示 C（進階）：共模攻擊如何處理負指數？</summary>
找 s1, s2 使 s1·e1 + s2·e2 = 1。若 s1 為負，c1^s1 mod n 等於 (c1^{-1} mod n)^{|s1|} mod n。先求模反元素，再做快速冪。最後結果即為明文 m。
</details>

<details>
<summary>參考答案（摺疊，僅供自檢，不含題目 flag）</summary>
Wiener：用 sympy continued_fraction_iterator 展開 e/n，每一項當作 k/d 候選，驗證 ed ≡ 1 mod φ。共模：extended_gcd(e1, e2) 得 s1, s2，pow(c1, s1, n) * pow(c2, s2, n) % n，負指數先求模逆。廣播：CRT 合併 m^e mod 各 n_i，再用 integer_nthroot 開 e 次方根。Fermat：a = isqrt(n)，若 a²-n 完全平方則分解成功。
</details>

---

[回 Crypto 課程目錄](STRUCTURE.html) | [回課程目錄](../index.html)
