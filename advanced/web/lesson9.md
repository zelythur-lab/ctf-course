---
layout: page
title: "W109：WASM 逆向"
---

# W109：WASM 逆向

## 一、為什麼要學這個（概念）

WebAssembly（WASM）是一種在瀏覽器中執行的二進位指令格式，設計目標是讓 C、C++、Rust、Go 等語言編譯後能在 Web 中以接近原生效能運行。WASM 模組以 `.wasm` 副檔名儲存，透過 JavaScript 的 `WebAssembly.instantiate` 或 `WebAssembly.compile` 載入，與 JS 互操作。

越來越多 Web 應用程式（線上圖片編輯器、視訊會議、遊戲、加密工具）會將核心邏輯放進 WASM，原因包括效能、程式碼保護、或跨平台複用既有程式庫。對逆向分析者來說，WASM 帶來新的挑戰：

1. **二進位格式難閱讀**：WASM 是位元組碼，不是原始碼，直接看是二進位資料。
2. **與 JS 互操作**：WASM 模組通常匯出（Export）函式供 JS 呼叫，也匯入（Import）JS 函式，理解這個邊界是關鍵。
3. **偵錯工具較少**：瀏覽器開發人員工具對 WASM 的偵錯支援在進步，但仍不如 JS 成熟。

WASM 逆向的常見目標包括：

- 找出前端驗證邏輯（如 license 檢查、付費功能解鎖）。
- 找出加密與雜湊演算法，並找出金鑰或輸入驗證條件。
- 找出與後端通訊的端點或參數。
- 找出可被利用的記憶體安全問題（較少見於 Web 情境）。

本課的目標是讓你認識 WASM 檔案結構、學習反組譯工具，並在實驗環境中練習將 WASM 還原為可讀邏輯。所有分析必須在有授權的環境進行，不得將逆向所得用於未授權目標。

## 二、實作步驟

以下以一個假想的網頁應用為例，其核心驗證邏輯編譯為 `https://target.com/verify.wasm`，由 `app.js` 載入。請僅在有授權的實驗環境操作。

### 步驟 1：找到並下載 .wasm 檔案

使用瀏覽器開發人員工具（F12 → Network，濾條選 Wasm 或 All）找到 `.wasm` 請求，或在 HTML/JS 中搜尋 `.wasm` 副檔名。用 `curl` 下載：

```bash
curl -s https://target.com/verify.wasm -o verify.wasm
```

確認檔案開頭四個位元組為 `\0asm`（WASM 二進位魔術數字，十六進位 `00 61 73 6d`）。

### 步驟 2：反組譯為 WAT

WASM 的人類可讀文字格式稱為 WAT（WebAssembly Text Format）。使用 `wasm2wat`（WABT 工具組的一部分）將 `.wasm` 轉為 `.wat`：

```bash
wasm2wat verify.wasm -o verify.wat
```

若沒有 WABT，也可使用線上反組譯器（僅限非敏感檔案）或 `wasm-dis`。WAT 檔案會顯示模組的匯入（import）、匯出（export）、函式、全域變數、記憶體宣告。

### 步驟 3：分析匯出與匯入函式

開啟 `verify.wat`，重點觀察：

- **匯出函式（export）**：供 JavaScript 呼叫的函式，通常是應用程式對外暴露的入口點，如 `verify_license`、`calculate_hash`。
- **匯入函式（import）**：WASM 呼叫的 JavaScript 函式，如 `console.log`、`fetch`、瀏覽器 API，這些能暗示 WASM 做了什麼（網路請求、輸出日誌）。

找出與目標功能相關的匯出函式，例如名稱含 `check`、`verify`、`decode`、`encrypt` 的函式。

### 步驟 4：還原函式邏輯

WAT 是堆疊式指令集，每個函式都有自己的區塊與區域變數（local）。逐函式閱讀：

- `local.get`、`local.set`：讀取與設定區域變數。
- `i32.add`、`i32.mul`、`i64.eqz` 等：整數運算。
- `call`：呼叫其他函式（匯入或匯出）。
- `if`、`block`、`loop`：控制流程。
- `memory`、`i32.load`、`i32.store`：記憶體讀寫。

將邏輯對應回高階語言概念（if-else、迴圈、陣列存取），推斷該函式在做什麼驗證或計算。

### 步驟 5：搭配 JavaScript 偵錯（選擇性）

在瀏覽器開發人員工具中，有些版本可對 WASM 設定斷點或查看呼叫堆疊。也可在 `app.js` 中找到呼叫 WASM 匯出函式的地方，設定斷點觀察傳入的參數與回傳值。這能幫助確認靜態分析的推斷是否正確。

### 步驟 6：重新實作或驗證

根據 WAT 邏輯，用 Python 或 JavaScript 重新實作相同的驗證/加密演算法，用已知輸入測試輸出是否一致。若一致，代表你已經理解該 WASM 模組的邏輯，可進一步分析如何構造合法輸入或繞過驗證（僅在授權環境）。

## 三、作業清單

完成本課後，請確認你能獨立做到以下項目：

- [ ] 能從網頁找到 `.wasm` 檔案並用 curl 下載。
- [ ] 能確認 WASM 魔術數字 `\0asm`（`00 61 73 6d`）。
- [ ] 能使用 `wasm2wat` 將 `.wasm` 反組譯為可讀的 WAT 文字格式。
- [ ] 能區分 WAT 中的匯入（import）與匯出（export）函式，並找出可能的入口點。
- [ ] 能閱讀 WAT 指令（local.get、i32 加減乘除、call、if/block/loop、memory load/store），還原基本控制流程。
- [ ] 能搭配瀏覽器開發人員工具觀察 JS 呼叫 WASM 的參數與回傳值（選擇性）。
- [ ] 能用另一種語言重新實作 WASM 中的簡單驗證或雜湊邏輯，並比對輸出。
- [ ] 了解 WASM 常見於核心驗證、加密與效能關鍵邏輯，逆向需謹慎且僅限授權環境。

## 四、分級提示

<details>
<summary>提示 1（基礎）：WASM 檔案長什麼樣，如何下載？</summary>

WASM 副檔名為 `.wasm`，開頭四個位元組是 `\0asm`。在瀏覽器開發人員工具 Network 面板找到 `.wasm` 請求後，可用右鍵「儲存為」或 `curl` 下載到本機。
</details>

<details>
<summary>提示 2（進階）：WAT 裡哪些部分最重要？</summary>

優先看 `export` 區塊（供 JS 呼叫的函式，通常是邏輯入口）與 `import` 區塊（WASM 呼叫的外部函式，暗示它會做網路、日誌等什麼事）。然後對應函式名稱含 `verify`、`check`、`decode`、`encrypt` 的函式內容。
</details>

<details>
<summary>提示 3（破題）：WAT 堆疊指令難以閱讀，怎麼理解邏輯？</summary>

把 WAT 想像成組合語言：`local.get` 是取變數、`i32.add` 是加法、`call` 是呼叫函式、`if` 是條件、`block`/`loop` 是迴圈。逐行對應成 if-else 與迴圈，並搭配瀏覽器偵錯觀察實際傳入的參數與回傳值，能大幅輔助理解。
</details>

<details>
<summary>答案參考（不含 Flag/密碼）</summary>

WASM 逆向的核心是將二進位 `.wasm` 反組譯為 WAT，從匯出/匯入函式邊界進入，還原堆疊式指令對應的高階邏輯（條件、迴圈、記憶體操作），並可搭配 JS 偵錯驗證。驗證成功的標準是你能用另一種語言重新實作相同的驗證或雜湊邏輯，且輸出一致。修復方案包括：重要的安全驗證不應只放在前端 WASM 中（後端需再做一次獨立驗證）、WASM 也可被反組譯所以不應儲存金鑰。本課不提供任何靶機的 WASM 模組、金鑰或 Flag。
</details>

---
[回中階 Web 課程目錄](../index.html) | [回課程結構](../STRUCTURE.html)
