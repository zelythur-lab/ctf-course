---
layout: page
title: "W116：原型污染"
---

# W116：原型污染

## 一、為什麼要學這個（概念）

原型污染（Prototype Pollution）是 JavaScript 特有的漏洞，源於 JavaScript 的原型繼承機制。每個物件都有一個原型（prototype），當程式碼存取物件屬性不存在時，會沿著原型鏈向上查找。若攻擊者能透過不安全的物件合併（merge）、複製或反序列化，將屬性寫入 `Object.prototype`，則應用中所有繼承自該原型的物件都會受到影響，可能導致權限提升、跨站腳本（XSS）、程式碼執行或伺服器端請求偽造（SSRF）。

學習原型污染的目的在於理解「使用者輸入不應直接進入物件合併或反序列化」，以及凍結原型、使用 `Object.create(null)` 等防禦方式：

1. **JavaScript 原型鏈基礎**：`Object.prototype` 是幾乎所有物件的最頂層原型，污染它會影響所有一般物件。
2. **污染路徑**：不安全的 `merge` 函式（如 lodash `_.merge` 舊版）、jQuery `$.extend`、Express `body-parser`、`JSON.parse` 配合不安全複製、反序列化庫（如 `json-parse`、`yaml`）等。
3. **利用方式**：污染 `__proto__`、`constructor.prototype`、`prototype`，設定如 `isAdmin`、`polluted`、`toString` 等屬性，讓應用在後續檢查權限或渲染時誤判。
4. **客戶端影響**：XSS（污染 `innerHTML` 相關屬性）、路徑操作、繞過前端權限檢查。
5. **伺服器端影響（Node.js）**：若應用在後端合併使用者輸入，污染後可能影響所有請求處理，甚至與不安全的 `eval`、`child_process` 串接達到 RCE（僅概念說明，本課不提供可執行 exploit）。

所有實驗僅限授權環境，且僅使用無害標記（如設定 `polluted: true`），不修改真實應用行為或執行破壞性程式碼。

## 二、實作步驟

以下以一個假想的 Node.js 應用為例，示範原型污染偵測。請僅在授權環境操作。

### 步驟 1：理解目標的物件合併流程

找出應用中會合併使用者輸入到物件的地方：設定更新、個人資料編輯、查詢參數解析、JSON 設定檔載入。確認是否使用了已知易受原型污染的函式庫（如舊版 lodash `_.merge`、`_.defaultsDeep`、`jQuery.extend`）。

查看前端 JavaScript 或後端原始碼（若開放），找出使用者可控的鍵值如何進入物件。

### 步驟 2：偵測原型污染（客戶端）

在瀏覽器 Console 中，建立一個空物件並檢查原型屬性：

```js
let obj = {};
console.log(obj.polluted); // 預期 undefined
```

若應用有合併功能，傳送含 `__proto__` 或 `constructor.prototype` 的 JSON，例如：

```json
{"__proto__": {"polluted": true}}
```

合併後，再檢查 `({}).polluted` 是否變成 `true`。若是，代表 `Object.prototype` 被污染，所有空物件都會繼承 `polluted`。

### 步驟 3：偵測伺服器端原型污染（概念）

若目標為 Node.js 應用，可透過 API 傳送含 `__proto__` 的 JSON 設定，伺服器若使用易受攻擊的 merge 函式，可能污染後端 `Object.prototype`。之後發送一般請求，觀察伺服器是否將 `polluted` 作為所有物件的預設屬性，導致回應內容或權限判斷異常。

僅使用無害標記（`polluted: true`），不執行任何系統命令或存取檔案。

### 步驟 4：驗證影響範圍

污染後，檢查應用中依賴原型屬性的邏輯。範例：

- 權限檢查：`if (user.isAdmin)`，若污染了 `isAdmin: true`，一般使用者可能被誤判為管理員。
- 設定回顯：頁面顯示所有使用者的 `theme` 設定，若污染了 `theme`，所有頁面可能顯示攻擊者指定的值。
- XSS：若應用將物件屬性直接寫入 `innerHTML`，污染 `toString` 或特定屬性可能導致腳本執行。

觀察頁面行為變化，確認污染是否產生實際影響，而不只是理論上的屬性新增。

### 步驟 5：修復方案（防禦觀點）

從防禦者角度思考如何封閉原型污染：

- 凍結原型：應用啟動時呼叫 `Object.freeze(Object.prototype)`，防止屬性被新增或修改。
- 使用安全合併：避免使用易受攻擊的 `_.merge` 舊版，或在合併前過濾掉 `__proto__`、`constructor.prototype`、`prototype` 等關鍵鍵。
- 建立無原型物件：`Object.create(null)` 建立的物件不繼承 `Object.prototype`，污染不會影響。
- JSON 反序列化：使用安全庫，或在解析後遞迴檢查並移除危險鍵。
- 輸入驗證：不要將使用者輸入的鍵值不加檢查地合併到應用物件。

## 三、作業清單

完成本課後，請確認你能獨立做到以下項目：

- [ ] 能說明 JavaScript 原型鏈與 `Object.prototype` 的基本概念。
- [ ] 能找出應用中可能將使用者輸入合併到物件的地方（前端 JavaScript 與後端 Node.js）。
- [ ] 能在瀏覽器 Console 偵測客戶端原型污染（檢查 `({}).polluted` 是否受影響）。
- [ ] 了解 `__proto__`、`constructor.prototype`、`prototype` 是常見污染路徑。
- [ ] 能說明原型污染可能導致的影響：權限繞過、設定竄改、XSS、伺服器端 RCE（概念層面）。
- [ ] 能列出防禦方案：`Object.freeze(Object.prototype)`、安全合併庫、`Object.create(null)`、過濾危險鍵。
- [ ] 知道所有原型污染實驗必須在有授權的環境進行，僅使用無害標記。
- [ ] 不提供或使用任何可執行系統命令或存取檔案的 exploit 腳本。

## 四、分級提示

<details>
<summary>提示 1（基礎）：什麼是原型污染？</summary>

JavaScript 物件會繼承 `Object.prototype` 的屬性。若攻擊者能將屬性寫入 `Object.prototype`，所有繼承自它的物件都會擁有該屬性，這就是原型污染。
</details>

<details>
<summary>提示 2（進階）：常見的污染路徑有哪些？</summary>

`__proto__`、`constructor.prototype`、`prototype` 是常見路徑；常見函式庫包括舊版 lodash `_.merge`、`jQuery.extend`，以及不安全的 JSON/YAML 反序列化與物件複製。
</details>

<details>
<summary>提示 3（破題）：污染後如何確認有實際影響，而不只是多了一個屬性？</summary>

檢查應用是否依賴該原型屬性做邏輯判斷，例如 `isAdmin` 權限檢查、`theme` 設定顯示，或將屬性直接寫入 `innerHTML` 導致 XSS。觀察頁面行為是否因污染而改變。
</details>

<details>
<summary>答案參考（不含 Flag/密碼）</summary>

原型污染的核心是將使用者輸入寫入 `Object.prototype`，使所有繼承該原型的物件受影響。常見路徑為 `__proto__`、`constructor.prototype`，常見於不安全的物件合併與反序列化。防禦上應凍結原型、使用安全合併庫、以 `Object.create(null)` 建立無原型物件，並過濾危險鍵。本課僅提供概念與步驟，不含任何靶機 Flag、密碼或可直接執行的攻擊腳本。
</details>

---

[回中階 Web 課程目錄](../index.html) | [回課程結構](../STRUCTURE.html)
