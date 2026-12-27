---
layout: page
title: W302
lang: zh-TW
---

# W302 Web專家主題 JS引擎（地圖版）

## 概念為什麼

JavaScript 引擎負責執行頁面腳本，其 JIT 編譯器與優化器為追求效能而捨棄部分安全檢查，成為瀏覽器記憶體損壞漏洞的主要來源。引擎在執行腳本時會進行型別推論、內聯快取與隱藏類別（HiddenClass）最佳化，當這些假設在執行時期失效，就可能產生類型混淆或越界存取。理解引擎內部表示是挖掘高影響力 Web 漏洞的關鍵，也是構建瀏覽器利用鏈的第一步。

## 研究方向

- JIT 編譯器與 Baseline / TurboFan 優化管線，特別是型別假設失效時的去優化（Deoptimization）路徑。
- HiddenClass 與物件形狀（Shape）的型別推論邏輯，及屬性新增、刪除與轉換時的形狀轉換。
- 垃圾回收（Mark-Sweep、Scavenger）與弱參考處理，特別是物件在回收期間的可達性分析。
- WebAssembly 與 JavaScript 邊界的型別檢查，以及跨語言呼叫的參數驗證。
- 原型鏈污染與物件屬性存取控制繞過，包括 __proto__ 與 prototype 污染的利用條件。
- 內聯快取（Inline Cache）與單態 / 多態快取的型別檢查邊界。

## 閱讀步驟

1. 閱讀 V8 官方部落格關於 JIT 編譯與 Ignition 解譯器的技術文章，理解 bytecode 與機器碼的對應關係。
2. 研究 V8 物件表示（Map、Properties、Elements）與內聯快取機制，及型別反饋的收集方式。
3. 追蹤 Chromium Issue Tracker 中標記為 V8 漏洞的 CVE 報告，分析 JIT 優化漏洞的觸發條件。
4. 分析公開 Pwn2Own 瀏覽器利用鏈中的 JS 引擎漏洞組成，特別是類型混淆與任意記憶體讀寫的段落。
5. 使用 d8 除錯版本，嘗試對簡單 JS 運算進行單步追蹤，觀察 HiddenClass 與 Map 的變化。
6. 撰寫測試腳本，觸發不同型別物件的形狀轉換，記錄 JIT 編譯器產生的優化假設與失效情境。

## 作業

- 撰寫一份 JavaScript 物件屬性存取邊界分析報告，列出可能導致類型混淆的操作序列與輸入模式。
- 使用 d8 觀察不同型別物件的 HiddenClass 變化，記錄三種觸發形狀轉換的輸入與對應的 Map 變更。
- 撰寫一個最小化的 JS 引擎記憶體配置觀察腳本，記錄大型陣列建立與銷毀時的記憶體行為。
- 建立測試腳本，嘗試觸發 JIT 去優化後的型別假設失效，觀察執行結果與崩潰行為。
- 撰寫一份 WebAssembly 與 JavaScript 邊界型別檢查安全檢查清單，列出 Import / Export 參數驗證項目。

## 賽題方向

- JIT 編譯器類型混淆導致的 Renderer RCE，達成任意記憶體讀寫與程式碼執行。
- WebAssembly 與 JavaScript 邊界型別繞過，跨語言邊界存取非授權記憶體。
- 垃圾回收 Use-After-Free 與物件重用利用，達成物件重構與任意執行。

## 分級提示與答案

<details>
<summary>初級提示</summary>

關注 JIT 優化後與未優化執行路徑差異，特別是型別假設失效時的行為，以及去優化路徑的物件表示是否一致。
</details>

<details>
<summary>中級提示</summary>

觀察物件屬性存取在非同步回調期間是否可能遭到外部腳本修改其形狀，導致快取型別與實際物件不符。
</details>

<details>
<summary>進階提示與參考方向</summary>

將類型混淆轉為任意記憶體讀寫的路徑，需配合構造假物件與欺騙 GC 標記，建議先在 d8 下重現崩潰再分析利用可行性，切勿在未授權環境測試。
</details>

## 參考資料與延伸閱讀

- V8 官方部落格 JIT 編譯與 Ignition 解譯器技術文章。
- Chromium Issue Tracker 中標記為 V8 漏洞的 CVE 報告。
- 公開 Pwn2Own 瀏覽器利用鏈技術報告。
- d8 除錯版本使用文件（V8 官方文件）。
- WebAssembly 與 JavaScript 邊界型別檢查規格（WebAssembly 官方規格）。
