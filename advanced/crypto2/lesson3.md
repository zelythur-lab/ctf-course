---
layout: page
title: "C203：zk密碼學"
---

# C203：zk密碼學

零知識證明（Zero-Knowledge Proof, ZKP）讓證明者能向驗證者證明「我知道一個秘密」，而不洩漏秘密本身。本課從互動式證明、Σ 協議到 Fiat–Shamir 轉換與 zk-SNARKs 概念，並用 Python 與 SageMath 實作經典範例。

## 1 為什麼要學 zk 密碼學

ZKP 是現代隱私保護與區塊鏈的基礎，CTF 也日益出現相關題目。學習重點在於：

- 理解「完整性、健全性、零知識」三個屬性，判斷一個協議是否安全。
- 掌握 Σ 協議結構（承諾、挑戰、回應），這是許多 ZKP 的骨架。
- 學會 Fiat–Shamir 將互動證明轉為非互動，適合區塊鏈上鏈驗證。
- 瞭解 zk-SNARKs 與 zk-STARKs 的差異與信任設定（trusted setup）風險。

## 2 核心概念

### 2.1 三個屬性

- **完整性（Completeness）**：陳述為真，誠實證明者能讓驗證者接受。
- **健全性（Soundness）**：陳述為假，惡意證明者無法以非可忽略機率驗證通過。
- **零知識（Zero-Knowledge）**：驗證者除了確認陳述為真外，無法從證明中學到任何額外資訊。

### 2.2 Σ 協議

三段式互動：

1. **承諾（Commitment）**：證明者隨機化秘密，發送 $t$。
2. **挑戰（Challenge）**：驗證者隨機發送 $c \in \{0,1\}$ 或較大空間。
3. **回應（Response）**：證明者根據 $c$ 與秘密計算 $z$ 並發送。

驗證者檢查 $t, c, z$ 的一致性。重複多輪可將作弊機率降至可忽略。

### 2.3 Fiat–Shamir 轉換

將互動中的隨機挑戰 $c$ 替換為雜湊函數輸出：$c = H(t \parallel \text{statement})$。這樣證明者可自行產生非互動證明，任何人可驗證。

### 2.4 zk-SNARKs

Succinct Non-interactive ARGuments of Knowledge。證明短、驗譊快，但通常需要可信設定產生公共參數。若設定被毒化，證明者可偽造假證明。

### 2.5 zk-STARKs

Scalable Transparent ARguments of Knowledge。無可信設定，耐量子，但證明較大。

## 3 實作步驟

### 3.1 環境準備

```bash
sudo apt install python3 python3-sage
```

### 3.2 Σ 協議：證明我知道離散對數

設 $g$ 為生成元，$y = g^x \pmod p$，證明者知道 $x$。

1. 證明者選隨機 $r$，發送 $t = g^r \pmod p$。
2. 驗證者發送隨機挑戰 $c$。
3. 證明者發送 $z = r + c \cdot x \pmod{q}$。
4. 驗證者檢查 $g^z \stackrel{?}{=} t \cdot y^c \pmod p$。

Python 實作：

```python
import random

p = 23
q = 11
g = 2
x = 5
y = pow(g, x, p)

# Prover
r = random.randint(1, q-1)
t = pow(g, r, p)

# Verifier challenge
c = random.randint(0, 1)

# Prover response
z = (r + c * x) % q

# Verify
assert pow(g, z, p) == (t * pow(y, c, p)) % p
```

### 3.3 Fiat–Shamir 非互動版

```python
import hashlib

def H(data):
    return int(hashlib.sha256(data).hexdigest(), 16) % q

t = pow(g, r, p)
c = H(str(t).encode())
z = (r + c * x) % q
# 驗證者重新算 c 並檢查
```

### 3.4 範圍證明概念

證明秘密 $x$ 在區間 $[0, 2^n)$ 而不洩漏 $x$。常見做法是位元分解後，對每個位元做零知識證明，再匯總。

### 3.5 zk-SNARKs 概念（不深入實作）

理解電路（arithmetic circuit）將計算轉為多項式約束，再用多項式承諾（如 KZG）壓縮證明。CTF 題通常給出電路或 R1CS，要求找出滑坑（unsound）的證明構造。

## 4 作業清單

1. 用 Python 實作上述離散對數 Σ 協議，驗證完整性與零知識（驗證者只能得知 $g^z = t \cdot y^c$）。
2. 改為 Fiat–Shamir 非互動版，讓單一方產生證明、另一方驗證。
3. 實作「我知道兩個離散對數的和」：給 $y_1 = g^{x_1}, y_2 = g^{x_2}$，證明知道 $x_1 + x_2 = X$。
4. 撰寫一個惡意證明者，在挑擊空間只有 $\{0,1\}$ 且只執行一輪時，試圖騙過驗證者，體驗聲音度不足。
5. 閱讀 zk-SNARKs 可信設定概念，說明「毒化設定」如何讓證明者偽造對不成立陳述的證明。
6. 嘗試用 circom 或 snarkjs 語法閱讀簡單電路（如範圍證明），理解約束如何表達。

## 5 賽題拆解方向

CTF zk 題常見型態：

- **Σ 協議破解**：給定承諾 $t$ 與回應 $z$，反推挑戰 $c$ 或秘密 $x$。
- **Fiat–Shamir 碰撞**：雜湊函數弱或可控，構造兩組不同 $t$ 產生相同挑戰。
- **範圍證明繞過**：證明 $x$ 在範圍內，但實際 $x$ 越界，利用位元約束漏洞。
- **zk-SNARK 滑坑**：給定驗證鑰與證明，找出不滿足電路卻能通過驗證的作弊證明。
- **可信設定毒化**：已知毒化陷門，偽造對假陳述的證明。

拆解步驟：

1. 識別協議型態：互動式 Σ、Fiat–Shamir 非互動，還是 SNARK。
2. 找出驗證式，了解哪些等式必須成立。
3. 檢查挑戰空間是否足夠大，是否可預測。
4. 檢查承諾是否有綁定性（binding）與隱藏性（hiding）。
5. 若涉及電路，繪製約束圖，找出欠缺約束的變數。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> Σ 協議只有三個訊息：承諾、挑戰、回應。驗證式通常形如 $g^z = t \cdot y^c$，把已知代入看哪個變數未知。

### 提示 B（中等）

> Fiat–Shamir 把隨機挑戰換成雜湊。若雜湊輸入可控，試著找兩個不同承諾對應同一雜湊輸出（碰撞）。

### 提示 C（直接）

> 離散對數 Σ 協議中，若挑戰只有 0/1 且只跑一輪，惡意證明者可先選 $z$ 與 $c$，再反算 $t = g^z \cdot y^{-c}$，騙過驗證。

<details>
<summary>練習 1 答案（Σ 協議驗證）</summary>

驗證式：$g^z \equiv t \cdot y^c \pmod p$。

代入 $z = r + cx$：
$g^{r+cx} = g^r \cdot (g^x)^c = t \cdot y^c$。成立。

零知識：驗證者只見 $t, c, z$，無法從中求出 $x$（因為 $r$ 未知）。

</details>

<details>
<summary>練習 4 答案（單輪聲音度攻擊）</summary>

惡意證明者先選 $c=0$ 與隨機 $z$，計算 $t = g^z \pmod p$ 發送。驗證者若挑剔恰為 0，則 $g^z = t \cdot y^0 = t$ 成立。成功機率 1/2；重複多次可提升。

</details>

<details>
<summary>練習 5 答案（可信設定毒化）</summary>

在 zk-SNARK 可信設定中，若生成參數時的隨機 $\tau$ 被證明者所知，則可構造不滿足電路約束的假證明，通過驗證。防護需多方安全多方計算產生參數並銷毀陷門。

</details>

## 7 小結

零知識證明將「我知道」轉為可驗證的承諾，而不洩漏內容。Σ 協議與 Fiat–Shanir 是入門核心，zk-SNARKs/STARKs 則是進階應用。CTF 中重在找出驗證式的缺陷與聲音度不足。下一課講同態加密。
