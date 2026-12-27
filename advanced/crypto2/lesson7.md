---
layout: page
title: "C207：量子密碼概念"
---

# C207：量子密碼概念

量子密碼學利用量子力學性質達成經典密碼無法提供的安全保證。本課介紹量子位元、疊加、糾纏、BB84 金鑰分發與量子雜湊概念，並用 Python 模擬 BB84 流程。

## 1 為什麼要學量子密碼概念

量子計算威脅現有公鑰密碼（Shor 演算法破解 RSA/ECC），同時量子密碼分發（QKD）提供資訊論安全的金鑰交換。CTF 與實務中：

- 理解為何後量子密碼學必要（Shor 與 Grover 的影響）。
- 掌握 BB84 原理，知道監聽會引入誤碼，可被發現。
- 瞭解量子雜湊與不可克隆定理，為何量子資訊不可被完美複製。
- 為後量子密碼（格基、編碼碼、多項式雜湊）建立動機。

## 2 核心概念

### 2.1 量子位元 (qubit)

量子位元狀態 $\ket{\psi} = \alpha\ket{0} + \beta\ket{1}$，其中 $|\alpha|^2 + |\beta|^2 = 1$。量測後坍縮為 $\ket{0}$ 或 $\ket{1}$，機率分別為 $|\alpha|^2, |\beta|^2$。

### 2.2 疊加與測量基底

計算基底 $\{\ket{0}, \ket{1}\}$ 與 Hadamard 基底 $\{\ket{+}, \ket{-\}}$，其中 $\ket{+} = (\ket{0}+\ket{1})/\sqrt{2}$，$\ket{-} = (\ket{0}-\ket{1})/\sqrt{2}$。

### 2.3 不可克隆定理

無法對未知量子狀態建立完全相同的複本。這是 QKD 安全性的核心：竊聽者無法複製量子位元再轉寄。

### 2.4 BB84 金鑰分發

1. Alice 隨機選比特與基底，發送量子位元。
2. Bob 隨機選基底量測。
3. 兩人經典頻道公開基底，捨棄基底不符的比特。
4. 比對小段雜湊檢查誤碼率，過高則認為有竊聽，丟棄金鑰。
5. 隱私放大與糾錯得最終金鑰。

### 2.5 Shor 與 Grover 演算法

- Shor：多項式時間分解大整數與求離散對數，破解 RSA/ECC。
- Grover：二次加速無結構搜尋，對對稱密鑰搜尋複雜度從 $2^n$ 降至 $2^{n/2}$（加倍鍵長可補償）。

## 3 實作步驟

### 3.1 環境準備

```bash
sudo apt install python3 python3-numpy
```

### 3.2 BB84 模擬

```python
import random
import numpy as np

# 基底：0=計算基底(Z), 1=Hadamard基底(X)
def encode(bit, basis):
    if basis == 0:
        return np.array([1,0]) if bit==0 else np.array([0,1])
    else:
        plus  = np.array([1,1])/np.sqrt(2)
        minus = np.array([1,-1])/np.sqrt(2)
        return plus if bit==0 else minus

def measure(state, basis):
    if basis == 0:
        return 0 if random.random() < abs(state[0])**2 else 1
    else:
        p_plus = abs(np.dot(np.array([1,1])/np.sqrt(2), state))**2
        return 0 if random.random() < p_plus else 1

n = 100
alice_bits = [random.randrange(2) for _ in range(n)]
alice_basis = [random.randrange(2) for _ in range(n)]
bob_basis   = [random.randrange(2) for _ in range(n)]

states = [encode(b, ba) for b, ba in zip(alice_bits, alice_basis)]
bob_bits = [measure(s, bb) for s, bb in zip(states, bob_basis)]

# 公開基底，保留一致者
sifted_alice = [alice_bits[i] for i in range(n) if alice_basis[i]==bob_basis[i]]
sifted_bob   = [bob_bits[i]   for i in range(n) if alice_basis[i]==bob_basis[i]]
```

無竊聽時兩者應高度一致。加入竊聽 Eve 隨機基底量測並重發，會造成約 25% 誤碼，可被發現。

### 3.3 誤碼率檢查

```python
mismatches = sum(1 for a,b in zip(sifted_alice, sifted_bob) if a != b)
qber = mismatches / len(sifted_alice)
print("QBER:", qber)  # 無竊聽接近 0，有竊聽約 0.25
```

### 3.4 隱私放大概念

將經過驗證的生鑰經過雜湊函數壓縮，減少竊聽可能已知的部分資訊，得到較短但安全的最終金鑰。

## 4 作業清單

1. 用 Python 跑通 BB84 模擬，驗證無竊聽時誤碼率接近 0。
2. 加入竊聽 Eve（隨機基底量測重發），觀察誤碼率上升到約 25%。
3. 改变基底不一致比例，觀察保留下來的金鑰長度變化。
4. 實作簡單的誤碼率閾值判斷：QBER > 11% 則判定有竊聽並丟棄金鑰。
5. 閱讀 Shor 演算法高階流程，說明為何它能多項式時間分解整數。
6. 計算 Grover 演算法對 AES-128 的有效安全級別（$2^{64}$），說明加倍鍵長到 AES-256 的意義。
7. 解釋不可克隆定理為何阻止竊聽者完美複製量子位元。

## 5 賽題拆解方向

CTF 量子題通常偏概念與簡單模擬：

- **BB84 鑰匙重建**：給定 Alice 與 Bob 的基底序列與 Bob 的量測結果，找出保留後的原始金鑰。
- **竊聽偵測**：給定誤碼率，判斷是否有竊聽並決定是否捨棄金鑰。
- **量子雜湊**：理解量子狀態不可複製，無法對未知量子位元進行克隆攻擊。
- **後量子動機**：辨識哪些公鑰系統被 Shor 破解，哪些對稱鍵長需加倍。

拆解步驟：

1. 找出 Alice 比特、Alice 基底、Bob 基底三個序列。
2. 保留 Alice 基底 == Bob 基底的位置。
3. 取該處 Bob 的量測結果，即為原始金鑰（若無雜訊）。
4. 若給誤碼率，與閾值比較判斷安全性。
5. 若涉及後量子，辨識系統類別（格、編碼碼、雙變量多項式等）。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> BB84 中只有 Alice 與 Bob 選同一基底的比特才有效，其餘捨棄。有效比特的 Bob 量測結果即等於 Alice 原始比特。

### 提示 B（中等）

> 竊聽 Eve 若隨機量測重發，基底猜錯機率 1/2，且量測會破壞疊加，最終造成約 25% 的誤碼率。

### 提示 C（直接）

> QBER 閾值常見為 11%（相當於 Eve 可取得約 0.5 比特資訊時的界線）。超過則判定金鑰不安全，應丟棄並重新分發。

<details>
<summary>練習 1 答案（BB84 無竊聽）</summary>

無竊聽時 Bob 基底若與 Alice 相同，量測結果必定等於 Alice 發送的比特。保留後的兩序列應完全相等，QBER ≈ 0。

</details>

<details>
<summary>練習 2 答案（竊聽誤碼）</summary>

Eve 基底猜錯機率 1/2，猜錯後重發的狀態在 Bob 正確基底下量測有 1/2 機率錯誤。總誤碼率 = 1/2 × 1/2 = 1/4 = 25%。

</details>

<details>
<summary>練習 4 答案（QBER 閾值）</summary>

```python
THRESHOLD = 0.11
if qber > THRESHOLD:
    discard_key()
else:
    proceed_to_error_correction_and_privacy_amplification()
```

</details>

<details>
<summary>練習 5 答案（Shor 影響）</summary>

Shor 演算法在量子電腦上多項式時間解整數分解與離散對數，因此 RSA、Diffie-Hellman、ECC 在大規模容錯量子電腦下不再安全，需轉用後量子密碼（格基、編碼碼等）。

</details>

<details>
<summary>練習 6 答案（Grover 對 AES）</summary>

Grover 將無結構鍵搜尋從 $2^{128}$ 降到 $2^{64}$，AES-128 有效安全級別約 64 位元。使用 AES-256 則有效級別約 128 位元，可抵禦 Grover。

</details>

<details>
<summary>練習 7 答案（不可克隆）</summary>

不存在統一量子運算 $U$ 使得對任意 $\ket{\psi}$， $U(\ket{\psi}\ket{0}) = \ket{\psi}\ket{\psi}$。故竊聽者無法複製量子位元並轉寄，任何量測都會干擾狀態並留下痕跡。

</details>

## 7 小結

量子密碼學以物理定律而非計算難題保證安全，BB84 是最經典的金鑰分發協議。理解量子位元、基底不一致捨棄、誤碼率閾值與不可克隆定理，能建立後量子密碼學的動機。下一課講後量子密碼深入。
