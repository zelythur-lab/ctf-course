---
layout: page
title: "C208：後量子深入"
---

# C208：後量子深入

後量子密碼學（PQC）設計於可抵抗量子電腦攻擊的公鑰系統。本課深入 NIST 標準化的五大家族：格基（ML-KEM/ML-DSA）、編碼碼（BIKE/HQC）、多變量多項式（Rainbow）、雜湊基（SPHINCS+/XMSS）與同構（SIKE 已被破解，作為反面教材），並用 SageMath 實作簡單格基 KEM 概念。

## 1 為什麼要學後量子密碼

Shor 演算法在大規模容錯量子電腦下可破解 RSA、ECC、Diffie-Hellman。後量子密碼是轉型關鍵。CTF 與實務中：

- NIST 已標準化 ML-KEM（金鑰 encapsulation）與 ML-DSA（數位簽名）。
- 後量子系統多建立在格、編碼碼或雜湊上，與經典 RSA 結構截然不同。
- 理解 LWE、MLWE、Module-LWE 與解碼問題，能拆解後量子 CTF 題。
- 知道 SIKE 被經典電腦攻擊破解，提醒不要輕信新算法。

## 2 核心概念

### 2.1 五大家族

1. **格基**：ML-KEM (Kyber)、ML-DSA (Dilithium)、Falcon。安全性基於 MLWE / M-SIS。
2. **編碼碼**：BIKE、HQC。基於二進制 Goppa 碼或准隨機碼解碼問題。
3. **多變量多項式**：Rainbow（已被破解）、GeMSS。基於多變量二次方程組求解困難。
4. **雜湊基**：SPHINCS+、XMSS。基於雜湊函數，僅對稱假設，耐量子。
5. **同構**：SIKE（2022 年被經典電鑰恢復攻擊破解），作為警示。

### 2.2 Learning With Errors (LWE)

給定 $A \in \mathbb{Z}_q^{m \times n}$，秘密 $s \in \mathbb{Z}_q^n$，誤差 $e$ 小。$b = As + e \pmod q$。區分 $(A, b)$ 與均勻隨機，或求 $s$，皆被認為困難。

### 2.3 Module-LWE (MLWE)

LWE 的模組變體，矩陣 $A$ 的項為環或模組上的多項式，效率更高，為 Kyber 採用。

### 2.4 解碼問題 (SD)

給定線性碼的生成矩陣 $G$ 與帶誤差的代碼字 $c = mG + e$，找回 $m$ 或 $e$。經典 McEliece 基於此，NIST 候選 BIKE/HQC 亦相關。

### 2.5 雜湊基簽名

SPHINTS+ 透過一次性簽名與 Merkle 樹構建後量子數位簽名，安全性只依賴雜湊函數抗碰撞與抗原像。

## 3 實作步驟

### 3.1 環境準備

```bash
sudo apt install sagemath
```

### 3.2 簡單 LWE 模擬

```python
import random
q = 97
n = 4
m = 8
A = [[random.randrange(q) for _ in range(n)] for _ in range(m)]
s = [random.randrange(q) for _ in range(n)]
e = [random.choice([-1,0,1]) for _ in range(m)]

b = [(sum(A[i][j]*s[j] for j in range(n)) + e[i]) % q for i in range(m)]
# 攻擊者給定 (A, b)，試圖找 s（小維度可用格約分 LWE 攻擊）
```

### 3.3 以格約分解 LWE（小維度範例）

將 LWE 轉為 CVP：構造含 $q$ 與 scale factor 的基底矩陣，LLL 約簡後找出短向量即洩漏 $s$ 與 $e$。

```python
# 這是概念範例，實際參數需遠大才安全
M = Matrix(ZZ, m+1, n+1)
# 填入 q I, A, b 並設定 scale factor
L = M.LLL()
# 檢查短向量中的 s 與 e
```

### 3.4 閱讀 NIST 標準規格

- FIPS 203：ML-KEM（金鑰 encapsulation）。
- FIPS 204：ML-DSA（數位簽名）。
- FIPS 205：SLH-DSA（SPHINCS+ 雜湊基簽名）。

## 4 作業清單

1. 用 Python 實作小維度 LWE 產生 $(A, b)$，驗證 $b = As + e \pmod q$。
2. 用 SageMath LLL 嘗試從小維度 $(A, b)$ 找回 $s$（格基 LWE 攻擊概念）。
3. 比較 ML-KEM 與 RSA：金鑰大小、密文大小、操作方式的差異。
4. 閱讀 BIKE 與 HQC 規格摘要，說明其基於解碼問題而非分解。
5. 解釋 SIKE 為何被移出 NIST 第三輪候選（2022 年經典電鑰恢復攻擊）。
6. 用 SageMath 建構二進制線性碼，實作簡單解碼（經典 McEliece 公鑰加密概念）。
7. 列出 NIST 已標準化的後量子金鑰 encapsulation 與數位簽名演算法名稱。

## 5 賽題拆解方向

CTF 後量子題目常見：

- **小參數 LWE**：給定小 $q, n$ 的 $(A, b)$，用格約分求 $s$。
- **McEliece 解碼**：給定生成矩陣與誤差代碼字，求訊息（小碼可用暴力或格方法）。
- **雜湊基簽名偽造**：若雜湊函數弱或隨機數重複，可能偽造一次性簽名。
- **參數識別**：從公鑰結構辨識是格基、編碼碼還是雜湊基。
- **SIKE 反面教材**：題目若出現同構密碼，要懷疑可能有經典電攻擊路徑。

拆解步驟：

1. 識別後量子家族：查看公鑰結構（矩陣、生成矩陣、雜湊鏈）。
2. 確認參數規模：小參數可直接格約分或暴力，大參數需找邏輯漏洞。
3. 對格基題：構造 LWE 基底矩陣，LLL 約簡，提取秘密。
4. 對編碼碼題：嘗試解碼或找出低重量誤差向量。
5. 對雜湊基題：檢查隨機數是否重複、雜湊是否可碰撞。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 後量子格基題常把秘密 $s$ 與誤差 $e$ 當成「小向量」，用 LLL 約分格基底即可找回。

### 提示 B（中等）

> 小參數 LWE 可建構含 $q$ 與 $b$ 的基底矩陣，設適當 scale factor，LLL 輸出的短向量中包含 $s$。

### 提示 C（直接）

> McEliece 小碼：將誤差向量 $e$ 視為格中的短向量，用解碼或格約分找出低 Hamming weight 的 $e$，再由 $c = mG + e$ 求 $m$。

<details>
<summary>練習 1 答案（小維度 LWE）</summary>

```python
q = 97; n = 4; m = 8
A = [[random.randrange(q) for _ in range(n)] for _ in range(m)]
s = [random.randrange(q) for _ in range(n)]
e = [random.choice([-1,0,1]) for _ in range(m)]
b = [(sum(A[i][j]*s[j] for j in range(n)) + e[i]) % q for i in range(m)]
# 驗證 b[i] == (A[i] dot s + e[i]) mod q
assert all(b[i] == (sum(A[i][j]*s[j] for j in range(n)) + e[i]) % q for i in range(m))
```

</details>

<details>
<summary>練習 2 答案（LLL 找 s）</summary>

構造基底矩陣：

```python
M = Matrix(ZZ, [
    [q*I_n, 0, 0],
    [A, I_m, 0],
    [scale*b, 0, scale]
])
L = M.LLL()
```

短向量最後座標與 $s$ 有關，視 scale factor 調整後提取。

</details>

<details>
<summary>練習 5 答案（SIKE 被破解）</summary>

2022 年 Castryck–Decru 使用經典電鑰恢復攻擊（GPS 算法變體）破解 SIKE，顯示同構假設不如預期安全，SIKE 被移出 NIST 第三輪。

</details>

<details>
<summary>練習 6 答案（二進制線性碼解碼）</summary>

公鑰為加密生成矩陣 $G'$，密文 $c = mG' + e$。若可找到低重量 $e$，則 $c - e = mG'$，由線性系統求 $m$。小碼可枚舉低重量 $e$ 或用格方法。

</details>

<details>
<summary>練習 7 答案（NIST 標準化名稱）</summary>

金鑰 encapsulation：ML-KEM（FIPS 203）。數位簽名：ML-DSA（FIPS 204）、SLH-DSA（FIPS 205，SPHINCS+）。

</details>

## 7 小結

後量子密碼是後量子時代的公鑰基礎，格基（ML-KEM/ML-DSA）與雜湊基（SPHINCS+）已被 NIST 標準化。CTF 中常以小參數格 LWE 或解碼題出現，掌握 LWE 結構與格約分攻擊是核心。下一課講密碼協議分析。
