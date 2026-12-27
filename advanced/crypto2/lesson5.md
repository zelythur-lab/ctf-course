---
layout: page
title: "C205：多方計算概念"
---

# C205：多方計算概念

多方計算（Multi-Party Computation, MPC）讓多方共同計算函數，而不必向其他方洩露各自的輸入。本課介紹秘密分享（Shamir）、加密式 MPC 與 garbled circuits 概念，並用 Python 實作簡單的門檻解密與安全加總。

## 1 為什麼要學多方計算

MPC 在聯邦學習、區塊鏈與隱私運算中廣泛應用。CTF 題目常以「幾份份數拼湊秘密」或「多方共同解密」出現。學習重點：

- 理解 $t$-of-$n$ 門檻秘密分享：少於 $t$ 份無法還原，$t$ 份可唯一還原。
- 掌握 Shamir 秘密分享的拉格朗日插值還原。
- 瞭解 MPC 與同態加密的差異：MPC 強調多方輸入隱私，HE 強調單方資料不解密運算。
- 識別重放與惡意行為（惡意模型 vs 半誠實模型）。

## 2 核心概念

### 2.1 秘密分享

將秘密 $s$ 分成 $n$ 份，任何 $t$ 份可重建，少於 $t$ 份對 $s$ 沒有資訊（資訊論安全）。

### 2.2 Shamir 秘密分享

以 $t-1$ 次多項式 $f(x) = s + a_1 x + \dots + a_{t-1} x^{t-1} \pmod p$，份數為 $(i, f(i))$。任取 $t$ 點用拉格朗日插值求 $f(0) = s$。

### 2.3 安全加總（加密式 MPC）

各方加密自己的數值，將密文相加後共同解密，只得總和，不見個別輸入。可搭配 Paillier 等加法同態加密。

### 2.4 Garbled Circuits

兩方計算任意布林電路，一方「加密」電路（garble），另一方評估，過程中不洩露輸入。適合兩方安全函數運算。

### 2.5 半誠實 vs 惡意模型

- 半誠實：各方依照協議行事，但會竊看收到的資料。
- 惡意：各方可能偏離協議，需零知識證明或承諾機制防禦。

## 3 實作步驟

### 3.1 環境準備

```bash
sudo apt install python3
```

### 3.2 Shamir 秘密分享與重建

```python
import random

p = 2083516173160915494132861  # 大質數

def share(s, n, t):
    coeffs = [s] + [random.randrange(p) for _ in range(t-1)]
    def f(x):
        return sum(c * pow(x, i, p) for i, c in enumerate(coeffs)) % p
    return [(i, f(i)) for i in range(1, n+1)]

def lagrange_zero(points, p):
    # points: list of (x, y), reconstruct f(0)
    s = 0
    for i, (xi, yi) in enumerate(points):
        num, den = 1, 1
        for j, (xj, _) in enumerate(points):
            if i == j: continue
            num = num * (0 - xj) % p
            den = den * (xi - xj) % p
        s = (s + yi * num * pow(den, -1, p)) % p
    return s
```

測試：

```python
s = 12345
shares = share(s, n=5, t=3)
subset = random.sample(shares, 3)
assert lagrange_zero(subset, p) == s
```

### 3.3 門檻解密概念

$n$ 方各持私鑰份數，任何 $t$ 方合作可解密，少於 $t$ 方無法。常用於閾值 RSA 或閾值 ECDSA。

### 3.4 安全加總（簡化版）

各方選隨機掩碼，將掩碼分給鄰居，公開 $(x_i + \text{mask}_{i-1} - \text{mask}_i)$，加總後掩碼抵消，得總和，個別 $x_i$ 不洩漏。

## 4 作業清單

1. 用 Python 實作 Shamir $(t, n)$ 分享，驗證任取 $t$ 份可重建，少於 $t$ 份不可。
2. 修改一份份數（惡意篡改），觀察重建結果是否錯誤，理解無驗證分享的弱點。
3. 實作簡單的安全加總：三方各輸入一數，只公開總和，互不見對方輸入。
4. 用 Lagrange 插值從三個點重建二次多項式常數項。
5. 閱讀閾值簽名概念，說明 $t$ 份簽章份數如何合併成一個有效簽章。
6. 比較 Shamir 分享與 XOR 分享的差異與適用場景。

## 5 賽題拆解方向

常見 MPC 題型：

- **秘密拼湊**：給 $n$ 份份數，要求取 $t$ 份重建秘密。
- **份數篡改**：一份份數被偽造，需找出正確的 $t$ 份或識別惡意方。
- **門檻解密**：多份私鑰片段，合併後解密密文。
- **安全加總驗證**：給定中間掩碼與總和，反推個別輸入是否可能。

拆解步驟：

1. 識別 $t$ 與 $n$，確認需要多少份才能重建。
2. 欄位為有限域 $\mathbb{F}_p$，確認 $p$ 是否給定。
3. 用拉格朗日插值在 $x=0$ 處求值。
4. 若涉及惡意份數，嘗試所有 $t$-組合，找出一致重建結果。
5. 若是閾值解密，將份數合併後對密文進行閾值解密操作。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> Shamir 分享的本質是多項式。給定 $t$ 個點，用拉格朗日插值求多項式在 $x=0$ 的值，就是秘密。

### 提示 B（中等）

> 少於 $t$ 份對秘密完全沒資訊；多出的份數可用來驗證一致性，找出被篡改的份數。

### 提示 C（直接）

> 拉格朗日在 $x=0$：$s = \sum_i y_i \prod_{j\ne i} \frac{0 - x_j}{x_i - x_j} \pmod p$。全部模 $p$ 運算，分母用模逆元。

<details>
<summary>練習 1 答案（Shamir 分享重建）</summary>

```python
p = 2083516173160915494132861
s = 98765
shares = share(s, 5, 3)
subset = shares[:3]
recovered = lagrange_zero(subset, p)
assert recovered == s
```

少於 3 份：對 $s$ 的後驗機率分佈仍為均勻，無法區分任何 $s$。

</details>

<details>
<summary>練習 2 答案（惡意篡改偵測）</summary>

無驗證的 Shamir 分享無法偵測惡意份數。用多組 $t$-子集重建，若結果不一，表示至少有一份被篡改。需加入承諾（如 Feldman 或 KZG 承諾）方可驗證份數正確。

</details>

<details>
<summary>練習 3 答案（安全加總）</summary>

三方 $A,B,C$，輸入 $x_A,x_B,x_C$。$A$ 選隨機 $r_{AB}, r_{AC}$，分別傳給 $B,C$；$B$ 選 $r_{BA}, r_{BC}$；$C$ 選 $r_{CA}, r_{CB}$。各方公開 $y_i = x_i + \sum r_{i\to j} - \sum r_{j\to i}$。$\sum y_i = \sum x_i$，隨機掩碼抵消。

</details>

<details>
<summary>練習 5 答案（閾值簽名）</summary>

閾值簽名中，$t$ 份簽章份數 $\sigma_i$ 經拉格朗日加權合併：$\sigma = \sum \lambda_i \sigma_i$，得與完整私鑰簽章驗證相同的結果。驗證者只需公鑰。

</details>

## 7 小結

多方計算讓多方共同計算而不暴露輸入，Shamir 秘密分享是最基本且常見於 CTF 的構件。掌握拉格朗日插值與門檻概念，能快速拆解秘密拼湊與閾值解密題目。下一課講側信道攻擊。
