---
layout: page
title: "C206：側信道深入"
---

# C206：側信道深入

側信道攻擊不直接攻擊密碼數學，而是從實作洩漏的物理資訊（時間、功耗、電磁、快取）中推導秘密。本課介紹時序、功耗分析、快取側信道與錯誤注入概念，並用 Python 模擬簡單功耗與時序分析。

## 1 為什麼要學側信道攻擊

即使數學安全，實作若依據秘密分支或記憶存取，就會洩漏資訊。CTF 與實務中常見：

- RSA 私鑰操作時間隨私鑰位元變化（平方-乘法時序差異）。
- AES 查表依據鍵與明文索引，快取側信道可復原鍵值。
- 功耗隨 Hamming weight 變化，差異功耗分析 (DPA) 可逐位找鑰。
- 錯誤注入導致錯誤密文，搭配正確密文進行錯誤分析（如 RSA CRT 錯誤分析）。

理解側信道不只能解題，也能幫你寫出恆時（constant-time）程式。

## 2 核心概念

### 2.1 時序側信道

執行時間依賴秘密。例如 RSA 模指數中，位元為 1 時多做一次乘法，總時間與私鑰 Hamming weight 相關。

### 2.2 簡單功耗分析 (SPA)

單一軌跡即可看出操作類型（平方 vs 乘法），直接讀出私鑰位元。

### 2.3 差異功耗分析 (DPA)

收集大量軌跡，依據假設鍵值與明文計算假設中間值，與實測功耗相關，鍵值假設正確時相關性顯著。

### 2.4 快取側信道 (Flush+Reload / Prime+Probe)

查表操作將資料載入快取，攻擊者偵測快取存取模式，推導索引（即鍵與明文的函數）。

### 2.5 錯誤注入與錯誤分析

故意導致計算錯誤，比較正確與錯誤結果推導秘密。RSA CRT 實作中，一次模指數錯誤可直接洩露 $p$ 或 $q$。

## 3 實作步驟

### 3.1 環境準備

```bash
sudo apt install python3 python3-numpy python3-matplotlib
```

### 3.2 時序分析模擬

模擬平方-乘法模指數，位元 1 多耗時：

```python
import time

def mod_exp_timed(base, exp, mod):
    result = 1
    for bit in bin(exp)[2:]:
        result = pow(result, 2, mod)   # 平方，固定耗時
        if bit == '1':
            result = (result * base) % mod   # 乘法，多耗時
            time.sleep(0.0001)  # 模擬額外耗時
    return result
```

記錄不同私鑰的總時間，與 Hamming weight 相關，即可推測位元分佈。

### 3.3 Hamming weight 模型與 DPA 模擬

假設功耗與中間值 Hamming weight 成正比：

```python
import numpy as np

def hw(x):
    return bin(x).count('1')

# 收集 N 組 (plaintext, trace)
# trace ≈ hw(S-box[plaintext ^ key_guess]) + noise
# 對每個 key_guess 0..255 算相關性，最高者即為候選鍵
```

### 3.4 快取側信道概念

對 AES T-table 實作，查表索引 $S[pt \oplus key]$ 會將對應快取行載入。攻擊者 flush 該快取行，受害者執行後 reload，測量時間差即知是否被訪問。

### 3.5 RSA CRT 錯誤分析

正確簽名 $s$，錯誤簽名 $\tilde{s}$（其中一次模指數錯誤）。計算 $\gcd(s - \tilde{s}, N)$ 可得 $p$ 或 $q$。

$$
s \equiv m^d \pmod p,\quad \tilde{s} \not\equiv m^d \pmod p
\quad\Rightarrow\quad p \mid (s - \tilde{s})
$$

## 4 作業清單

1. 用 Python 模擬平方-乘法模指數，記錄不同私鑰的執行時間，畫出時間 vs Hamming weight 圖。
2. 實作簡單 DPA：產生 1000 組隨機明文與對應功耗軌跡（Hamming weight + 噪聲），找出 8 位元 AES 鍵的第一個位元組。
3. 閱讀 Flush+Reload 攻擊流程，說明如何偵測 AES 查表存取。
4. 實作 RSA CRT 錯誤分析：給定正確簽名與一次錯誤簽名，用 gcd 分解 $N$。
5. 寫出恆時間模指數程式（無條件分支依據私鑰位元），與非恆時版本比較。
6. 嘗試用 Montgommery ladder 實作恆時間橢圓曲線標量乘。

## 5 賽題拆解方向

常見側信道題型：

- **時序攻擊**：給定多組輸入與伺服器回應時間，找出與秘密相關的延遲規律。
- **DPA 軌跡**：給定大量功耗/電磁軌跡與已知明文，用相關性找鍵值。
- **快取攻擊**：給定快取存取序列，推導查表索引。
- **RSA CRT 錯誤**：給定正確與錯誤簽名，分解 modulus。
- **錯誤注入**：給定故意錯誤的加密結果，推導鑰或訊息。

拆解步驟：

1. 識別側信道類型：時間、功耗、快取、錯誤。
2. 找出秘密如何影響可觀察量（分支、查表、模指數位元）。
3. 建構假設模型（如 Hamming weight、Hamming distance）。
4. 用統計方法（平均差、相關性、gcd）從多筆觀察中篩選正確鍵值。
5. 驗證候選鍵值是否能解密已知密文或通過簽章驗證。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 找出哪些操作會因為秘密值不同而花不同時間。記錄多筆輸入與對應時間，找相關性。

### 提示 B（中等）

> DPA 中，對每個可能的鍵值候選，算出假設中間值的 Hamming weight，與實測功耗算 Pearson 相關，相關最高者最可能正確。

### 提示 C（直接）

> RSA CRT 錯誤分析：設正確簽名 $s$、錯誤簽名 $\tilde{s}$，計算 $g = \gcd(s - \tilde{s}, N)$。若 $1 < g < N$，則 $g$ 即為 $p$ 或 $q$。

<details>
<summary>練習 1 答案（時序 vs Hamming weight）</summary>

私鑰位元越多（Hamming weight 越高），平方-乘法做的乘法越多，總時間越長。散點圖會呈現正相關，斜率約為每次乘法的額外耗時。

</details>

<details>
<summary>練習 2 答案（簡易 DPA）</summary>

對鍵候選 $k \in [0, 255]$，假設中間值 $v = S\text{-box}[pt \oplus k]$，計算 $hw(v)$ 與軌跡在特定取樣點的 Pearson 相關。正確 $k$ 的相關顯著高於錯誤候選。

</details>

<details>
<summary>練習 4 答案（RSA CRT 錯誤分析）</summary>

```python
g = gcd(s_correct - s_faulty, N)
if 1 < g < N:
    p = g
    q = N // g
```

</details>

<details>
<summary>練習 5 答案（恆時間模指數）</summary>

使用 Montgomery ladder：每個位元固定做一次平方與一次乘法，無條件分支，時間與私鑰位元無關。

</details>

<details>
<summary>練習 6 答案（Montgomery ladder ECC）</summary>

```
R0 = O, R1 = P
for bit from MSB to LSB:
    if bit == 0:
        R1 = R0 + R1; R0 = 2*R0
    else:
        R0 = R0 + R1; R1 = 2*R1
return R0
```

每輪固定一個加法與一個倍點，無分支依據位元。

</details>

## 7 小結

側信道攻擊繞過數學難題，從實作洩漏中找秘密。時序、功耗、快取與錯誤分析是 CTF 常見考點。掌握相關性分析與 gcd 分解，並學會寫恆時程式，是進階密碼分析必備技能。下一課講量子密碼概念。
