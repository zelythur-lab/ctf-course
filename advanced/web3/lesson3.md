---
layout: page
title: W303
lang: zh-TW
---

# W303 Web專家主題 WASM安全（地圖版）

## 概念為什麼

WebAssembly 讓瀏覽器可執行接近原生效能的二進位模組，但其記憶體模型與 JS 邊界呼叫介面擴大了瀏覽器攻擊面。WASM 模組擁有線性記憶空間，可直接執行負載與記憶體操作，與 JavaScript 的動態型別模型形成對比。跨語言邊界的型別檢查與記憶體共享，常成為記憶體損壞與沙箱逃脫漏洞的來源。研究 WASM 安全可發現跨語言邊界與沙箱逃脫相關漏洞，是現代瀏覽器安全研究的重要方向。

## 研究方向

- WASM 線性記憶（Linear Memory）與配置模式，特別是 memory.grow 與現有指標失效的情境。
- JS 與 WASM 邊界呼叫（Import / Export）的型別檢查，以及參數傳遞的簽章驗證。
- 垃圾回收與弱參考在 WASM 模組中的行為，特別是 JS 物件與 WASM 記憶體的互相參考。
- SIMD 與多執行緒（Threads）指令的記憶體存取，及共享緩衝區的競爭條件。
- WASM 模組驗證與編譯階段的安全邊界，包括指令驗證與控制流完整性檢查。
- WASM 模組與瀏覽器引擎 JIT 編譯器的互動，及編譯後機器碼的安全屬性。

## 閱讀步驟

1. 閱讀 WebAssembly 規格文件，理解模組結構、區段（Section）與記憶體模型。
2. 研究 V8 / SpiderMonkey 對 WASM 的編譯與最佳化管線，及 Liftoff 與 TurboFan 對 WASM 的處理。
3. 追蹤 Chromium 與 Firefox 對 WASM 漏洞的修補紀錄（CVE），分析記憶體安全與驗證漏洞。
4. 分析公開 WASM 沙箱逃脫與記憶體損壞利用案例，特別是越界讀寫與型別繞過的段落。
5. 建立 WASM 模組，嘗試對記憶體讀寫邊界進行模糊測試，並觀察瀏覽器回應。
6. 使用 wasm-tools 或 wasmobjdump 解析模組，找出可疑的 Import / Export 函數與記憶體操作指令。

## 作業

- 撰寫一份 WASM 線性記憶讀寫邊界分析報告，列出可能導致越界存取的輸入模式與記憶體操作序列。
- 使用 wasm-tools 或 wasmobjdump 解析模組，找出三個可疑的 Import / Export 呼叫及其型別簽章。
- 撰寫一個最小化 JS 腳本，呼叫 WASM 函數並觀察跨邊界參數傳遞行為與型別轉換。
- 建立測試模組，觸發 memory.grow 後舊指標失效的情境，觀察記憶體讀寫行為。
- 撰寫一份 WASM 模組驗證與編譯階段安全檢查清單，列出指令驗證與控制流檢查項目。

## 賽題方向

- WASM 記憶體越界讀寫導致的 Renderer 資訊洩漏，達成跨來源資料讀取。
- JS 與 WASM 邊界型別繞過利用，跨語言邊界存取非授權記憶體。
- WASM 多執行緒競爭條件與沙箱邊界繞過，達成多執行緒間的資料竄改。

## 分級提示與答案

<details>
<summary>初級提示</summary>

關注 WASM 線性記憶的增長操作（memory.grow）與現有指標是否失效，以及越界索引是否被檢查。
</details>

<details>
<summary>中級提示</summary>

觀察 JS 傳遞給 WASM 的參數類型是否在編譯階段與執行階段保持一致，及跨邊界呼叫的型別簽章驗證邊界。
</details>

<details>
<summary>進階提示與參考方向</summary>

將 WASM 記憶體損壞轉為任意讀寫的路徑，需配合構造假 WASM 物件與欺騙編譯器型別檢查，建議先在除錯版本引擎下重現崩潰，切勿在未授權環境測試。
</details>

## 參考資料與延伸閱讀

- WebAssembly 規格文件（WebAssembly 官方規格）。
- V8 / SpiderMonkey 對 WASM 的編譯與最佳化管線技術文件。
- Chromium 與 Firefox 對 WASM 漏洞的修補紀錄（CVE）。
- 公開 WASM 沙箱逃脫與記憶體損壞利用案例分析。
- wasm-tools 與 wasmobjdump 使用文件。
