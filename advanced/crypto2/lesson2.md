---
layout: page
title: "C202：ECC攻擊深入"
---

# C202：ECC攻擊深入

橢圓曲線密碼學（ECC）以較小的金鑰長度提供相當安全性，但實作上的陷阱極多。本課涵蓋離散對數攻擊（Pohlig–Hellman、BSGS、Pollard rho）、異常曲線、小次序點、同構映射與側信道洩漏，並搭配 SageMath 與 PARI/GP 實作。

## 1 為什麼要學 ECC 攻擊

ECC 在 CTF 與實務中極為常見，尤其是 TLS、區塊鏈與嵌入式設備。其安全性依賴於橢圓曲線離散對數問題（ECDLP），但以下情形會顯著削弱或直接破解：

- 曲線參數選錯（異常曲線、親近性曲線、小餘因子）。
- 臨時金鑰重複使用或非隨機（ECDSA 私鑰洩漏）。
- 點壓縮解壓縮不當導致畸形點攻擊。
- 雙線性配對（Pairing）可將 ECDLP 降到有限域離散對數（MOV 攻擊）。
- 側信道洩漏標量乘法的中間值。

理解這些攻擊不只能解題，更能幫你審計實作是否安全。

## 2 核心概念

### 2.1 橢圓曲線與點加法

Weierstrass 形式：$y^2 = x^3 + ax + b \pmod p$。點加法遵循 chord–tangent 法則，單位元為無遠點 $\mathcal{O}$。

### 2.2 ECDLP

給定 $P, Q = dP$，求整數 $d$。一般情況下最佳通用攻擊複雜度為 $O(\sqrt{n})$（$n$ 為群序），比有限域離散對數困難。

### 2.3 異常曲線（Anomalous）

若曲線過有限域 $\mathbb{F}_p$ 的點數恰好等於 $p$（即 $\#E(\mathbb{F}_p) = p$），則存在 $p$-adic 離散對數攻擊，複雜度多項式時間，可直接求 $d$。

### 2.4 親近性曲線與 MOV 攻擊

若曲線的嵌入度 $k$ 很小，雙線性配對可將 ECDLP 映射到 $\mathbb{F}_{p^k}$ 的離散對數，後者可用 index calculus 高效解決。

### 2.5 小次序與畸形點

若群序含小因子，可用 Pohlig–Hellman 分解；若接受不在曲線上的點（畸形點），則點加法退化為模 $p$ 乘法，直接洩漏私鑰。

## 3 實作步驟

### 3.1 環境準備

```bash
sudo apt install sagemath pari-gp
```

### 3.2 建構曲線與點

```python
p = 23
a = 1
b = 1
E = EllipticCurve(GF(p), [a, b])
P = E(3, 10)   # 確實在曲線上的點
Q = E(9, 7)    # Q = dP，求 d
```

### 3.3 朴素離散對數（BSGS）

適用於群序較小（< 2^20）：

```python
d = P.discrete_log(Q)
```

### 3.4 Pohlig–Hellman

當群序分解為小質數冪時，Sage 自動使用：

```python
n = E.order()
factor(n)      # 檢查是否光滑
d = P.discrete_log(Q, operation='+')
```

### 3.5 異常曲線攻擊（Smart 攻擊）

若 $\#E = p$，用 $p$-adic 提升：

```python
assert E.order() == p
# 將點提升到 p-adic，求離散對數，複雜度多項式
```

### 3.6 ECDSA 再使用 nonce 攻擊

兩個簽章共用相同 $k$：

$$
s_1 k = h_1 + r_1 d,\quad s_2 k = h_2 + r_2 d
$$

消去 $k$ 得：

$$
d = \frac{s_1 h_2 - s_2 h_1}{s_1 r_2 - s_2 r_1} \pmod n
$$

### 3.7 畸形點攻擊

伺服器未檢查輸入點是否在曲線上，選取小次序點 $P'$，觀察輸出 $dP'$ 的次序，逐位復原 $d$。

## 4 作業清單

1. 在 SageMath 中建構 $y^2 = x^3 + 2x + 3 \pmod{97}$，驗證點加法與倍點。
2. 以 BSGS 求 $Q = dP$（群序約 1000 級）。
3. 找出一個 $\#E = p$ 的異常曲線，執行 Smart 攻擊求 $d$。
4. 給定兩個共用 nonce 的 ECDSA 簽章，復原私鑰 $d$。
5. 嘗試畸形點攻擊：伺服器接受不在曲線上的點，透過查詢小次序點推測 $d$。
6. 閱讀 MOV 攻擊條件，判斷某給定曲線是否易受嵌入度攻擊。

## 5 賽題拆解方向

常見 ECC 題型與拆解：

- **ECDLP 小序**：直接用 Sage `discrete_log`。
- **異常曲線**：檢查 `E.order() == field.characteristic()`。
- **ECDSA 重複 $k$**：蒐集兩簽章，代公式求 $d$。
- **畸形點**：輸入不在曲線上的點，觀察回應次序。
- **配對題**：給定雙線性配對參數，用 `weil_pairing` 或 `ate_pairing` 降維。
- **側信道**：功耗或時間差異洩漏標量乘位元，逐位猜測。

拆解檢查清單：

1. 曲線係數 $a, b$ 與場 $p$ 是什麼？群序分解？
2. 點 $P, Q$ 是否確實在曲線上？
3. 是否有重複使用的 nonce 或可預測隨機數？
4. 伺服器是否驗證輸入點？
5. 是否涉及配對（pairing）？

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 先算群序，用 `factor()` 看看是不是光滑。若群序很小，直接跑 `discrete_log`。

### 提示 B（中等）

> 若群序等於場特徵 $p$，這是異常曲線，用 $p$-adic 攻擊。若兩個簽章的 $r$ 值關聯，可能是 nonce 重複。

### 提示 C（直接）

> 畸形點攻擊：給一個不在曲線上的點 $P' = (x, y)$，伺服器仍會做標量乘。觀察輸出的次序，就能逐位推出私鑰位元。

<details>
<summary>練習 1 答案（點加法驗證）</summary>

```python
p = 97
E = EllipticCurve(GF(p), [2, 3])
P = E(3, 6)   # 6^2 = 36, 3^3+2*3+3 = 36, 在曲線上
2*P           # 倍點
P + P         # 同上
```

</details>

<details>
<summary>練習 2 答案（BSGS 離散對數）</summary>

```python
p = 1009
E = EllipticCurve(GF(p), [1, 1])
P = E.random_point()
d = randint(1, E.order())
Q = d * P
recovered = P.discrete_log(Q)
assert recovered == d
```

</details>

<details>
<summary>練習 4 答案（ECDSA 共用 nonce）</summary>

設兩簽章 $(r_1, s_1, h_1), (r_2, s_2, h_2)$ 共用 $k$，群序 $n$：

$$
k = \frac{h_1 - h_2}{s_1 - s_2} \pmod n,\quad
d = \frac{s_1 k - h_1}{r_1} \pmod n
$$

代入驗證 $s_1^{-1}(h_1 + r_1 d) \equiv k \pmod n$。

</details>

<details>
<summary>練習 5 答案（畸形點）</summary>

選 $P' = (x, y)$ 不滿足曲線方程，但 $x^3+ax+b-y^2 \pmod p$ 為非零平方數或非平方數皆可。伺服器回傳 $dP'$，其次序若為小質數 $\ell$，則 $d \bmod \ell$ 可推。蒐集多個 $\ell$ 後用 CRT 合併求 $d$。

</details>

## 7 小結

ECC 的安全性高度依賴參數正確選擇與實作細節。離散對數攻擊、異常曲線、畸形點與 ECDSA nonce 問題是 CTF 高頻考點。掌握 SageMath 的橢圓曲線 API 與數論公式，能快速定位漏洞。下一課進入零知識證明。
