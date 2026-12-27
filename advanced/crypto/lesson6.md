---
layout: page
title: "C106：雜湊長度延伸"
---

# C106：雜湊長度延伸

## 為什麼要學這一課

MD5、SHA-1、SHA-2 等基於 Merkle-Damgård 結構的雜湊函數，存在「長度延伸攻擊」：已知 H(m) 與 m 的長度，無需知道 m 內容，就能算出 H(m || padding || m') 的雜湊，並偽造有效的訊息驗證碼（MAC）。這使 H(key || message) 這種 MAC 建構不安全。

本課教你為什麼不能直接用雜湊做 MAC，以及如何利用長度延伸附加惡意片段。理解後，你能在題目看到 `hash = sha256(secret + data)` 時立刻判斷可攻，並選用 HMAC 或 SHA-3 避免。本課不給出題目 flag。

## 實作步驟

### 步驟 1：確認雜湊函數與結構

確認題目用的是 MD5、SHA-1 或 SHA-256（Merkle-Damgård），並已知雜湊輸出與原始訊息長度（或可推斷）。SHA-3（Keccak）與 HMAC 不受此攻擊，先排除。若題目用 HMAC(key, message)，長度延伸不適用。

### 步驟 2：還原雜湊內部狀態

Merkle-Damgård 的雜湊輸出即為最後一次壓縮後的內部狀態。若已知 H(m)，可將該狀態當作新訊息的初始狀態，接續處理 padding 與附加的 m'，無需重新從頭雜湊 m。這是長度延伸的核心觀察。

### 步驟 3：構造 Merkle-Damgård padding

原始訊息長度 L（位元組）後，補上 0x80，再補 0x00 直到長度 ≡ 56 mod 64，最後補 8 位元組的 L×8（位元長度，小端）。這塊 padding 會變成新訊息的一部分，攻擊者必須正確產生它。

### 步驟 4：延伸並計算新雜湊

以 H(m) 為初始狀態，雜湊 padding || m'，得到 H(m || pad || m')。這個新雜湊等於直接對完整延伸訊息做雜湊，可用來偽造簽章或 MAC。hashpumpy 等工具即依此原理。

### 步驟 5：偽造訊息驗證碼

若伺服器用 `MAC = H(secret || message)` 驗證，攻擊者可在不知 secret 下，延伸出 `message' = message || pad || extension` 與對應 MAC'，伺服器會誤以為合法。這是長度延伸最常見的 CTF 應用。

### 步驟 6：驗證與防禦

用目標雜湊函數獨立計算延伸訊息雜湊，與攻擊結果比對確認一致。防禦：改用 HMAC(key, message)、SHA-3，或雜湊後再加金鑰（H(message || key) 仍有風險，不推薦）。

## 常見陷阱與除錯

- 不要假設所有雜湊都可長度延伸：SHA-3 與 HMAC 免疫，先確認題目使用的雜湊函數。
- 原始訊息長度須精確，包括 secret 長度若 unknown 則需嘗試多個候選長度。
- padding 長度欄位是位元長度（位元組 × 8），不是位元組長度，易混淆。
- 延伸後的訊息會包含 padding，伺服器若檢查訊息格式可能拒絕，需考慮。

## 作業清單

- [ ] 撰寫 MD5/SHA-1/SHA-256 長度延伸腳本：輸入雜湊、原始長度、附加訊息，輸出新雜湊與延伸訊息。
- [ ] 正確產生 Merkle-Damgård padding（0x80、0x00 填充、長度欄位）。
- [ ] 以已知雜湊當初始狀態，接續雜湊 padding 與 extension。
- [ ] 模擬 H(secret || message) MAC 偽造：延伸後訊息與 MAC 皆被伺服器接受。
- [ ] 撰寫防禦建議：為什麼 HMAC 安全、為什麼 SHA-3 不受影響、何時應避免 H(key || message)。

## 分級提示與摺疊答案

<details>
<summary>提示 A（入門）：為什麼 H(key || message) 不安全？</summary>
Merkle-Damgård 的雜湊輸出等於處理完整個訊息後的內部狀態。攻擊者可把 H(key || message) 當作新狀態，接續 padding 與惡意內容，算出合法延伸訊息的雜湊，而不需知道 key。
</details>

<details>
<summary>提示 B（中階）：padding 長度欄位要填什麼？</summary>
填入原始訊息的位元長度（位元組長 × 8），以 64 位元小端整數寫在最後。padding 結構為：0x80，接 0x00 直到剩 8 位元組，最後 8 位元組為原始位元長度。
</details>

<details>
<summary>提示 C（進階）：如何用已知雜湊當初始狀態？</summary>
MD5/SHA-1/SHA-256 的最終輸出就是最後一個區塊處理後的狀態（a,b,c,d...）。以這個狀態初始化雜湊器，直接餵入 padding || extension，即得延伸訊息的雜湊。hashpumpy 等工具即依此原理。
</details>

<details>
<summary>參考答案（摺疊，僅供自檢，不含題目 flag）</summary>
padding = b'\x80' + b'\x00'*k + 原始位元長度.to_bytes(8,'little')，使總長 ≡ 0 mod 64。新雜湊 = hash_update(state=H(m), data=padding+extension)。MAC 偽造：訊息 = msg + padding + extension，MAC = 延伸雜湊。防禦：HMAC(key,msg) 或 SHA-3；避免 H(secret||msg) 與 H(msg||secret)。
</details>

---

[回 Crypto 課程目錄](STRUCTURE.html) | [回課程目錄](../index.html)
