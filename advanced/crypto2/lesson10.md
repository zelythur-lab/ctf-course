---
layout: page
title: "C210：TLS攻擊"
---

# C210：TLS攻擊

TLS 是網路加密的基礎，其歷史上暴露出許多經典攻擊：版本降級、填充甲骨文（Padding Oracle）、心臟出血、POODLE、BEAST、CRIME、SLOTH 與研判中間人。本課介紹 TLS 握手、記錄層與常見攻擊向量，並用 Python 實作簡單版本降級與填充甲骨文模擬。

## 1 為什麼要學 TLS 攻擊

TLS 無處不在，CTF 與實務中常見 TLS 相關題目：

- 版本降級強制使用弱密碼組合（如匯出級 RSA）。
- 填充甲骨文從錯誤回應推算明文（如 CBC 模式）。
- Heartbleed 讓伺服器記憶體外洩，含私鑰與 session 金鑰。
- BEAST/CRIME 利用選擇明文與壓縮洩漏 Cookie。
- SLOTH 對雜湊雙重目的使用造成碰撞攻擊。
- 憑證驗證不當可繞過主機名檢查。

理解 TLS 握手與記錄層結構，能快速定位實作弱點。

## 2 核心概念

### 2.1 TLS 架構

握手層（Handshake）協商版本、密碼組合與金鑰；記錄層（Record）負責分段、壓縮、MAC 與加密；警報層傳送錯誤。TLS 1.3 簡化握手、移除弱算法、強制前向安全。

### 2.2 版本降級 (Downgrade)

客戶端與伺服器協商最高共同支援版本。若伺服器接受 SSLv3 或匯出級密碼組合，攻擊者可強制降級至弱版本再攻擊（如 POODLE 對 SSLv3 CBC）。

### 2.3 填充甲骨文攻擊 (Padding Oracle)

CBC 模式解密後檢查填充，伺服器回應「填充錯誤」與「其他錯誤」不同，攻擊者可逐位查詢推算明文，不需金鑰。

### 2.4 Heartbleed

OpenSSL Heartbeat 擴展未檢查 payload 長度，攻擊者請求比實際長，伺服器回應記憶體內容，可能含私鑰、session ticket 金鑰、使用者資料。

### 2.5 BEAST 與 CRIME

BEAST 對 TLS 1.0 CBC 預測 IV 攻擊；CRIME 利用 HTTP 壓縮，攻擊者注入已知前綴，觀察壓縮後長度推算秘密 Cookie。

### 2.6 SLOTH

對 TLS 握手中雜湊（MD5/SHA-1）雙重目的使用（簽名與金鑰衍生），尋找碰撞以偽造簽名或推導金鑰。

## 3 實作步驟

### 3.1 環境準備

```bash
sudo apt install python3 python3-cryptography
```

### 3.2 填充甲骨文模擬（CBC）

假設填充錯誤與其他錯誤可區分。對最後一區塊，攻擊者修改前一區塊最後一位元組 $C_{n-1}[15]$，觀察伺服器是否回應填充錯誤。當填充值為 $0x01$ 時，可推導明文最後一位元組：

$$
P_n[15] = C_{n-1}[15] \oplus 0x01 \oplus D_K(C_n)[15]
$$

逐位元組反推整個區塊。

Python 概念範例：

```python
def padding_oracle_query(ciphertext):
    # 回應 True 表示填充正確，False 表示錯誤
    ...
```

### 3.3 版本降級檢測

嘗試連線並宣告僅支援 SSLv3 或 TLS 1.0，觀察伺服器是否接受並選用弱密碼組合（如 EXPORT-RSA）。

### 3.4 Heartbleed 概念

傳送 Heartbeat Request，payload length 宣告較大但實際 payload 小，伺服器若未檢查則回應超出實際長度的記憶體片段。

## 4 作業清單

1. 用 Python 實作 CBC 加密與 PKCS#7 填充，驗證填充檢查邏輯。
2. 模擬填充甲骨文：給定一個填充甲骨文查詢介面，逐位元組解密一區塊密文。
3. 撰寫簡單 TLS Client Hello，宣告支援 SSLv3，檢查伺服器是否同意降級。
4. 閱讀 Heartbleed CVE-2014-0160，說明為何未檢查 payload 長度會洩漏記憶體。
5. 比較 TLS 1.2 與 TLS 1.3 握手訊息數量與前向安全差異。
6. 嘗試用 openssl s_client 連線目標，查看協商的密碼組合與版本。
7. 閱讀 BEAST 與 CRIME 原理，說明為何 TLS 1.0 CBC 與壓縮是風險點。

## 5 賽題拆解方向

CTF TLS 題目常見：

- **填充甲骨文**：伺服器回應錯誤型態不同，利用 CBC 填充甲骨文解密 session cookie 或旗幟。
- **版本降級**：強制 SSLv3/TLS 1.0，再用 POODLE 或匯出級 RSA 攻擊。
- **弱密碼組合**：伺服器支援匯出級或 NULL 加密，可直接解密流量。
- **憑證驗證繞過**：客戶端不驗證伺服器憑證，或伺服器不檢查客戶端憑證。
- **Heartbleed**：回應過長的記憶體，從中提取私鑰或旗幟。
- **會話重放/重協商**：重複舊 session 或重協商參數導致狀態不一致。

拆解步驟：

1. 識別 TLS 版本與密碼組合（Client Hello / Server Hello）。
2. 檢查伺服器是否接受弱版本或弱密碼組合。
3. 若有錯誤回應差異，嘗試填充甲骨文。
4. 若有 Heartbeat，測試長度欄位是否被驗證。
5. 檢查憑證鏈與主機名是否正確驗證。
6. 從洩漏資料中提取私鑰、session 金鑰或旗幟。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> TLS 攻擊常從「伺服器如何回應錯誤」入手。填充錯誤與其他錯誤若回應不同，即可能有填充甲骨文。

### 提示 B（中等）

> 版本降級：若伺服器接受 SSLv3，可用 POODLE 對 CBC 填充做攻擊；若接受匯出級 RSA，可用 FREAK 做因式分解攻擊。

### 提示 C（直接）

> Heartbleed：傳送 Heartbeat Request，宣告 payload length 為 0xFFFF 但實際只送 1 個位元組，伺服器若未檢查會回應約 64 KB 記憶體，從中搜尋私鑰或旗幟。

<details>
<summary>練習 1 答案（CBC 填充）</summary>

PKCS#7 填充：區塊不足時補 $k$ 個位元組，每個位元組值為 $k$。例如區塊 16 位元組，剩 3 位元組則補 $0x03 0x03 0x03$。解密後檢查最後一位元組值 $k$，並確認最後 $k$ 位元組皆等於 $k$。

</details>

<details>
<summary>練習 2 答案（填充甲骨文解密一區塊）</summary>

對密文區塊 $C_n$，前一區塊 $C_{n-1}$。攻擊者修改 $C_{n-1}[j]$，查詢填充是否正確。當填充值為 $v$ 時：

$$
P_n[j] = C_{n-1}[j] \oplus v \oplus D_K(C_n)[j]
$$

由 $P_n[j]$ 與已知 $v$ 推出 $D_K(C_n)[j]$，再用原始 $C_{n-1}[j]$ 得 $P_n[j]$。從最後一位元組倒推至第一個。

</details>

<details>
<summary>練習 3 答案（版本降級檢測）</summary>

```python
import socket
s = socket.create_connection((host, 443))
# 送 Client Hello 宣告最高僅 TLS 1.0 / SSLv3
# 若伺服器回應 Server Hello 同意弱版本，即可降級
```

</details>

<details>
<summary>練習 4 答案（Heartbleed 機制）</summary>

Heartbeat Request 格式：type(1) + payload_length(2) + payload。攻擊者設 payload_length 很大但實際 payload 小，OpenSSL 會依照宣告長度從記憶體複製並回傳，洩漏鄰近記憶體內容。

</details>

<details>
<summary>練習 5 答案（TLS 1.2 vs 1.3）</summary>

TLS 1.2 握手較多往返，支援靜態 RSA 金鑰交換（無前向安全），保留舊演算法。TLS 1.3 握手減至 1-RTT，移除弱密碼組合與靜態 RSA，強制前向安全，加密擴展更早。

</details>

<details>
<summary>練習 7 答案（BEAST 與 CRIME）</summary>

BEAST 對 TLS 1.0 CBC，預測下一條記錄的 IV，做選擇明文攻擊解密 Cookie。CRIME 利用 TLS/HTTP 壓縮，攻擊者注入已知前綴，觀察壓縮後密文長度變化，推算秘密 Cookie 位元組。

</details>

## 7 小結

TLS 攻擊多利用版本協商、錯誤回應與實作疏忽（如未檢查長度、弱密碼組合）。填充甲骨文、版本降級與 Heartbleed 是經典高頻考點。掌握 TLS 握手結構與錯誤型態差異，能快速拆解 TLS 相關 CTF 題目。下一課講隨機數深入。
