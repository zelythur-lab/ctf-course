---
layout: page
title: "C304：後量子密碼深入"
---

# C304：後量子密碼深入

## 1 為什麼要研究後量子密碼

量子電腦若能夠實現大容錯運算，Shor 演算法將破解 RSA 與 ECC，Grover 演算法也會將對稱密碼安全級別減半。NIST 已標準化後量子密碼（PQC）算法，包括 CRYSTALS-Kyber、Dilithium、SPHINCS+ 與 Falcon。實際上：

- 格基（LWE/MLWE/M-SIS）是目前主流 PQC 家族。
- 編碼基（McEliece、BIKE）與多變量（Rainbow）為替代表族。
- 雜湊基簽名（SPHINCS+）提供無結構假設的安全性。
- 了解 PQC 能幫你評估系統遷移風險與分析後量子類賽題。

## 2 研究方向

- 格基 PQC：Kyber（KEM）與 Dilithium（簽名）的結構與參數。
- 編碼基 PQC：McEliece 與 BIKE 的碼理論基礎。
- 雜湊基簽名：SPHINCS+ 的 FORS 與 WOTS+ 結構。
- 異源同源密碼：SQISign 與 CSIDH 的概念。
- PQC 遷移：雜交金鑰交換、雙簽名與協議層適配。
- 側信道防護：masking 與 shuffling 對 PQC 實作的影響。

## 3 閱讀步驟

1. 閱讀 NIST PQC 第三輪決賽與替代名錄，理解各入圍算法家族。
2. 學習 Kyber 封裝（Encaps）與解封裝（Decaps）流程。
3. 閱讀 Dilithium 簽名生成與驗證步驟。
4. 研究 SPHINCS+ FORS 與 WOTS+ 的一次性簽章機制。
5. 模擬 Grover 對 AES 對稱鑰的影響，計算有效安全級別。
6. 嘗試將 PQC 封裝整合到 TLS 1.3 類握手原型中。

## 4 作業清單

1. 使用 liboqs 運行 Kyber512 密鑰協商，驗證共享鑰一致。
2. 使用 liboqs 運行 Dilithium2 簽名與驗證，篡改訊息後觀察驗證失敗。
3. 閱讀 SPHINCS+ 規格，畫出 FORS 葉節點與根簽章結構。
4. 模擬 Grover 搜尋，計算破解 AES-128 所需的量子運算次數量級。
5. 撰寫一份 PQC 遷移風險評估報告，涵蓋效能、金鑰大小與相容性。
6. 研究 masking 防護對 Kyber 實作效能的影響。

## 5 賽題方向

CTF 後量子題目常見型態：

- PQC 誤用：弱種子、重複 nonce、參數選錯導致安全級別下降。
- 後量子雜交金鑰交換題：經典與後量子封裝組合驗證。
- 側信道洩漏：從 PQC 實作的功耗或時序中推測密鑰位元。
- PQC 套件版本漏洞：使用過時或錯誤實作的解析。

拆解步驟：

1. 識別題目使用的 PQC 演算法與參數集（如 Kyber512 / Kyber768）。
2. 檢查金鑰生成與封裝過程是否有重複使用的隨機數。
3. 若涉及雜交，分析經典部分與後量子部分的驗證邏輯。
4. 嘗試以已知明文或已知密文分析參數不足的問題。
5. 若有側信道軌跡，做相關性分析找出秘密係數。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 先別想量子電腦。從題目使用的 PQC 演算法開始，檢查金鑰與 nonce 有沒有重複或可預測。

### 提示 B（中等）

> 若題目給的是 Kyber 公鑰與密文，檢查參數集是否過小，或是否可用已知明文攻擊減少搜尋空間。

### 提示 C（直接）

> 雜交金鑰交換題中，若後量子部分的封裝未綁定身分，可重放或替換封裝導致會話鑰不一致，進而繞過認證。

<details>
<summary>練習 1 方向（Kyber 協商）</summary>

使用 liboqs 的 OQS_KEM_kyber512_keypair、encaps 與 decaps，確認兩方得出相同共享鑰。嘗試篡改封裝後，decaps 應回傳錯誤或不同鑰。

</details>

<details>
<summary>練習 2 方向（Dilithium 驗證）</summary>

用 Dilithium2 對訊息簽名，再改動訊息的一個位元組，驗證函式應回傳無效，說明簽名提供完整性保護。

</details>

<details>
<summary>練習 3 方向（Grover 安全級別）</summary>

Grover 將 brute-force 複雜度從 O(N) 降為 O(√N)。AES-128 在量子情況下的有效安全級別約為 64 位元，建議至少使用 AES-256 維持 128 位元量子安全。

</details>

## 7 小結

後量子密碼是面對量子威脅的必要遷移路徑。掌握 Kyber、Dilithium 與 SPHINCS+ 的結構，並理解 PQC 遷移與側信道防護，能有效分析後量子類賽題並評估實際系統風險。下一課將轉向多方計算深入。
