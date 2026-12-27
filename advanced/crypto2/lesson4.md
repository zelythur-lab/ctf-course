---
layout: page
title: "C204：同態加密概念"
---

# C204：同態加密概念

同態加密（Homomorphic Encryption, HE）允許在不解密的情況下對密文進行運算，解密後結果等同於對明文進行相同運算。本課介紹部分同態（RSA、ElGamal）、秩序同態（Paillier）與全同態（FHE）概念，並用 Python 與 SageMath 實作範例。

## 1 為什麼要學同態加密

HE 是隱私運算的基礎，可讓雲端伺服器處理加密資料而不窺視內容。CTF 與實務中常見：

- RSA 的乘法同態：$E(m_1) \cdot E(m_2) = E(m_1 m_2)$，可用於盲簽名或選擇密文攻擊。
- Paillier 的加法同態：可對加密值做累加，適用於投票與統計。
- FHE 可任意電路運算，但效能開銷大，適合理解概念而非直接暴力破解。

掌握同態性質有助於識別「可被惡用的可運算密文」場景。

## 2 核心概念

### 2.1 同態性質

部分同態僅支持一種運算（加法或乘法）；秩序同態支持加法與常數乘法；全同態支持任意加法與乘法，故可實現任意邏輯電路。

### 2.2 RSA 乘法同態

RSA 加密 $c = m^e \bmod N$。對兩密文相乘：

$$
c_1 c_2 = (m_1 m_2)^e \bmod N = E(m_1 m_2)
$$

可用於選擇密文攻擊（CCA）：攻擊者請求解密 $c' = c \cdot r^e$，得到 $m' = m \cdot r$，再除以 $r$ 得 $m$。

### 2.3 ElGamal 乘法同態

在群中 $c = (g^k, m \cdot h^k)$。兩密文分量相乘即得 $m_1 m_2$ 的加密。

### 2.4 Paillier 加法同態

密文空間為 $\mathbb{Z}_{N^2}^*$，$E(m) = g^m r^N \bmod N^2$。兩密文相乘：

$$
E(m_1) \cdot E(m_2) = E(m_1 + m_2 \bmod N)
$$

並可對密文乘以明文常數實現常數倍。

### 2.5 附加噪聲與管理（FHE）

全同態每次運算會累積噪聲，噪聲過大導致解密錯誤，需進行「啟動」（bootstrapping）重新加密。CTF 通常不深入 FHE 實作，只需理解概念。

## 3 實作步驟

### 3.1 環境準備

```bash
sudo apt install python3 python3-sage
```

### 3.2 RSA 乘法同態範例

```python
p, q = 61, 53
N = p * q
e = 17
d = pow(e, -1, (p-1)*(q-1))

m1, m2 = 7, 11
c1 = pow(m1, e, N)
c2 = pow(m2, e, N)
c_mul = (c1 * c2) % N
m_mul = pow(c_mul, d, N)
assert m_mul == (m1 * m2) % N
```

### 3.3 選擇密文攻擊（RSA CCA）

攻擊者持有 $c = E(m)$，選隨機 $r$，計算 $c' = c \cdot r^e \bmod N$，請求解密 $c'$ 得 $m' = m \cdot r \bmod N$，則 $m = m' \cdot r^{-1} \bmod N$。

```python
r = 3
c_prime = (c * pow(r, e, N)) % N
m_prime = pow(c_prime, d, N)   # 模擬訪問解密權限
m = (m_prime * pow(r, -1, N)) % N
assert m == m_original
```

### 3.4 Paillier 加法同態範例

```python
p, q = 61, 53
N = p * q
g = N + 1

def enc(m):
    r = random coprime to N
    return (pow(g, m, N*N) * pow(r, N, N*N)) % (N*N)

c1 = enc(5); c2 = enc(3)
c_sum = (c1 * c2) % (N*N)
# 解密後得 8
```

### 3.5 驗證同態結果

解密後與明文運算結果比對，確認同態正確。注意模數邊界（Paillier 加法模 $N$）。

## 4 作業清單

1. 用 Python 驗證 RSA 乘法同態：加密兩數並相乘，解密後等於明文乘積模 $N$。
2. 實作 RSA 選擇密文攻擊：給定密文，透過請求解密被遮蔽的密文復原原訊息。
3. 實作 Paillier 加密、解密，並驗證兩密文相乘等於明文相加模 $N$。
4. 用 Paillier 做加密投票：多筆加密選票累加，解密後得總票數，個別選票不洩漏。
5. 比較 RSA 與 Paillier：哪一個可做加法？哪一個可做乘法？
6. 閱讀 FHE 噪聲與 bootstrapping 概念，說明為何全同態效能較低。

## 5 賽題拆解方向

常見同態加密題型：

- **RSA 盲簽名/CCA**：伺服器願意解密任意密文（除目標外），利用乘法同態繞過限制。
- **Paillier 投票**：給定多筆加密票數，利用加法同態偽造總數或推測單筆。
- **ElGamal 可變性**：修改密文分量，解密後明文按已知倍數變動。
- **嵌套同態**：多層加密，需依序利用同態性質剝離。

拆解步驟：

1. 識別加密方（RSA/ElGamal/Paillier）與可用運算。
2. 找出伺服器提供的「解密簽章」或「驗證」介面，是否可對任意密文操作。
3. 構造利用同態性質的變體密文，詢問伺服器。
4. 從回應中反推原始明文。
5. 注意模數邊界與逆元是否存在。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> RSA 密文相乘等於明文相乘的加密。若伺服器願意幫你解密一個「相關」密文，你就能從結果推回原訊息。

### 提示 B（中等）

> Paillier 密文相乘等於明文相加。若題目給你多筆加密數字與一個「總和驗證」，試著替換其中一筆並觀察總和變化。

### 提示 C（直接）

> RSA CCA：設 $c' = c \cdot r^e \bmod N$，請求解密得 $m' = m \cdot r \bmod N$，再算 $m = m' \cdot r^{-1} \bmod N$。

<details>
<summary>練習 1 答案（RSA 乘法同態）</summary>

```python
p, q = 61, 53
N = p*q; e = 17
d = pow(e, -1, (p-1)*(q-1))
m1, m2 = 7, 11
c1 = pow(m1, e, N); c2 = pow(m2, e, N)
assert pow((c1*c2) % N, d, N) == (m1*m2) % N
```

</details>

<details>
<summary>練習 2 答案（RSA CCA）</summary>

設原密文 $c = E(m)$。選 $r$，計算 $c' = c \cdot r^e \bmod N$。伺服器解密 $c'$ 得 $m' = m \cdot r \bmod N$。攻擊者算 $m = m' \cdot r^{-1} \bmod N$。

</details>

<details>
<summary>練習 3 答案（Paillier 加法）</summary>

Paillier 密文空間 $\mathbb{Z}_{N^2}^*$，$E(m) = g^m r^N \bmod N^2$。$E(m_1)E(m_2) = g^{m_1+m_2} (r_1r_2)^N = E(m_1+m_2 \bmod N)$。

</details>

<details>
<summary>練習 4 答案（加密投票）</summary>

各選票 $v_i \in \{0,1\}$ 加密後 $c_i = E(v_i)$。總密文 $C = \prod c_i \bmod N^2 = E(\sum v_i \bmod N)$。解密 $C$ 得總票數，無法從 $C$ 拆出單筆 $v_i$。

</details>

<details>
<summary>練習 5 答案（RSA vs Paillier）</summary>

RSA：乘法同態（$E(m_1)E(m_2)=E(m_1m_2)$）。Paillier：加法同態（$E(m_1)E(m_2)=E(m_1+m_2)$），並支援明文常數倍。

</details>

<details>
<summary>練習 6 答案（FHE 效能）</summary>

每次同態乘法增加噪聲，噪聲超過門檻會解密失敗，需 bootstrapping 重新加密以清除噪聲，運算開銷極大，故效能遠低於部分同態。

</details>

## 7 小結

同態加密讓運算與解密分離，是隱私保護運算的基礎。RSA 與 Paillier 是 CTF 高頻部分同態，理解其可變性與選擇密文攻擊能解決多類題目。下一課講多方計算。
