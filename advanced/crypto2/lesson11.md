---
layout: page
title: "C211：隨機數深入"
---

# C211：隨機數深入

隨機數是密碼學的基石，金鑰、nonce、IV 與醋池皆依賴高品質熵源。本課介紹偽隨機數生成器（PRNG）、安全偽隨機數生成器（CSPRNG）、熵源與常見攻擊：LCG 破解、MT19937 狀態回溯、隨機數重複與 Debian OpenSSL 熵漏洞，並用 Python 實作 LCG 與 MT19937 攻擊。

## 1 為什麼要學隨機數攻擊

弱隨機數是密碼系統最常見的崩潰點：

- LCG 線性同餘式可從少量輸出反推參數與內部狀態。
- MT19937 從 624 個連續輸出可完全回溯狀態，預測過去與未來輸出。
- UUID v1、時間種子可預測。
- 兩筆簽章共用相同 nonce（ECDSA、RSA）可直接求私鑰。
- Debian OpenSSL 熵源缺陷使金鑰空間縮小至約 32768 個。

掌握隨機數攻擊不只能解題，也能幫你檢查金鑰生成是否使用不安全的 random 模組。

## 2 核心概念

### 2.1 PRNG 與 CSPRNG 差異

PRNG 僅追求統計隨機性，可從輸出預測狀態；CSPRNG 追求不可預測性，即使知道部分輸出也無法預測下一個輸出（如 /dev/urandom、ChaCha20）。

### 2.2 線性同餘生成器 (LCG)

$$
x_{n+1} = (a \cdot x_n + c) \bmod m
$$

若 $a, c, m$ 公開且 $x_0$ 未知，從連續輸出可反推 $x_0$ 與參數。模數為 $2^k$ 時更易破解。

### 2.3 Mersenne Twister (MT19937)

內部狀態 624 個 32 位元整數。每次輸出經過 tempering 變換，可逆推回狀態字。從 624 個連續輸出重建整個狀態，預測所有後續與之前輸出。

### 2.4 熵源與種子

CSPRNG 需要高熵種子（硬體雜訊、鍵盤時鐘、中斷時間）。種子可預測（如系統時間、PID），則所有後續隨機數皆可預測。

### 2.5 隨機數重複

ECDSA nonce $k$ 重複兩筆簽章，可直接求私鑰；RSA 做質數生成若隨機數不足，兩組金鑰可能共用質數（gcd 攻擊）。

## 3 實作步驟

### 3.1 環境準備

```bash
sudo apt install python3
```

### 3.2 LCG 破解（模數為 2^k）

給定連續輸出 $y_0, y_1, y_2$，LCG 為 $x_{n+1} = (a x_n + c) \bmod 2^k$，輸出為高位元。可透過格法或暴力參數恢復狀態。簡單情況若 $c=0$ 且 $m$ 公開，從比值可解 $a$。

### 3.3 MT19937 狀態回溯

Python `random` 模組基於 MT19937。取 624 個連續輸出，反 tempering 回狀態字，設定 `random.setstate`，即可預測所有後續輸出。

```python
import random

outputs = [random.getrandbits(32) for _ in range(624)]
# 反 tempering 每個輸出得到狀態字 mt[0..623]
# ...
random.setstate((3, tuple(mt + [624]), None))
next_val = random.getrandbits(32)  # 與原程式下一個輸出相同
```

### 3.4 時間種子攻擊

若 PRNG 種子為 `time.time()` 或時間 + PID，攻擊者可在合理時間範圍內暴力所有可能種子，比對第一個隨機輸出，找到正確種子後預測後續。

### 3.5 ECDSA 共用 nonce 攻擊

兩筆簽章 $(r, s_1, h_1), (r, s_2, h_2)$ 共用相同 $k$（r 值相同）：

$$
k = \frac{h_1 - h_2}{s_1 - s_2} \pmod n,\quad
d = \frac{s_1 k - h_1}{r_1} \pmod n
$$

## 4 作業清單

1. 用 Python 實作 LCG，給定參數與種子，產生連續輸出序列。
2. 從 LCG 連續輸出中反推參數 $a, c, m$（小模數可暴力）。
3. 攝取 Python `random` 624 個連續輸出，反 tempering 回狀態，預測第 625 個輸出。
4. 用 `time.time()` 做種子的 PRNG，嘗試在 ±100 秒內暴力種子並比對輸出。
5. 給定兩筆共用 ECDSA nonce 的簽章，用公式復原私鑰 $d$。
6. 閱讀 Debian OpenSSL 熵漏洞（CVE-2008-0166），說明金鑰空間為何縮小。
7. 比較 `random.random()` 與 `secrets` 模組，說明前者不適合密碼用途。

## 5 賽題拆解方向

CTF 隨機數題目常見：

- **LCG 預測**：給定幾個輸出，預測下一個隨機數作為金鑰或 nonce。
- **MT19937 預測**：給定 624 個 `random.getrandbits` 輸出，預測下一個輸出。
- **種子暴力**：隨機數以時間種子，嘗試所有可能種子。
- **ECDSA 共用 nonce**：兩簽章 r 相同，復原私鑰。
- **RSA 共用質數**：兩組金鑰因隨機數不足共用質數，用 gcd 分解。
- **UUID v1 預測**：基於時間與 MAC 地址，預測 UUID。

拆解步驟：

1. 識別隨機數來源：Python `random`、`random.randint`、`os.urandom`、`time`、UUID。
2. 確認是否能攝取足夠輸出（LCG 需少量，MT19937 需 624 個）。
3. 若是時間種子，嘗試暴力種子範圍。
4. 若涉及 ECDSA，檢查 r 值是否重複（共用 nonce）。
5. 若涉及 RSA，對多組公鑰兩兩 gcd，找共用質數。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 先看用什麼隨機函數。Python `random` 是 MT19937，給 624 個輸出就能完全復原狀態；LCG 則是線性公式，少量輸出可反推參數。

### 提示 B（中等）

> MT19937 的輸出經過 tempering，需要反 tempering 還原成內部狀態字，再用 `setstate` 接下去產生。

### 提示 C（直接）

> ECDSA 共用 nonce：$r$ 相同表示用同一 $k$。$k = (h_1 - h_2) \cdot (s_1 - s_2)^{-1} \bmod n$，再 $d = (s_1 k - h_1) \cdot r^{-1} \bmod n$。

<details>
<summary>練習 1 答案（LCG 產生）</summary>

```python
def lcg(seed, a, c, m, n):
    x = seed
    out = []
    for _ in range(n):
        x = (a * x + c) % m
        out.append(x)
    return out
```

</details>

<details>
<summary>練習 3 答案（MT19937 預測）</summary>

Python `random` 模組內部狀態為 624 個整數。取 624 個輸出，對每個執行反 tempering（undo MT19937 的位移與 XOR 操作），得到 `mt` 陣列，設 `index = 624` 以觸發下一次 twist，即可預測後續所有輸出。

</details>

<details>
<summary>練習 5 答案（ECDSA 共用 nonce）</summary>

設群序 $n$，兩簽章共用 $k$：

$$
k = \frac{h_1 - h_2}{s_1 - s_2} \pmod n,\quad
d = \frac{s_1 \cdot k - h_1}{r} \pmod n
$$

代入驗證 $s_1 \equiv k^{-1}(h_1 + r d) \pmod n$。

</details>

<details>
<summary>練習 6 答案（Debian OpenSSL 熵漏洞）</summary>

2008 年 Debian 修改 OpenSSL 移除了未初始化記憶體的雜訊來源，導致熵源僅依賴 PID。金鑰空間縮小至約 $2^{15}$ (32768) 個可能，攻擊者可暴力所有可能金鑰。

</details>

<details>
<summary>練習 7 答案（random vs secrets）</summary>

`random` 是 MT19937，可預測，不適合密碼用途。`secrets` 與 `os.urandom` 取自作業系統 CSPRNG，不可預測，適合產生金鑰、token 與密碼。

</details>

## 7 小結

隨機數品質直接決定密碼系統安全上限。LCG 與 MT19937 可從輸出預測狀態，時間種子可暴力，ECDSA 共用 nonce 可直接求私鑰。識別弱隨機來源並正確利用，是 CTF 與實務密碼分析的重要技能。下一課講密碼賽題流程，總結前面所有主題。
