---
layout: page
title: "P205：瀏覽器pwn概念"
---

### 1. 這課在做什麼

瀏覽器 Pwn 是針對瀏覽器引擎（如 Chrome 的 V8、Firefox 的 SpiderMonkey、Safari 的 JavaScriptCore）與渲染引擎漏洞的利用技術。瀏覽器是現代攻擊面中最複雜的目標之一：它同時執行 JavaScript、WebAssembly、CSS 配置與多媒體解碼，且必須在嚴格的沙箱（如 Chrome 的多處理架構、Sandbox）中隔離惡意網頁。瀏覽器 Pwn 的目標通常是先在渲染程序（Renderer Process）達成程式碼執行，再透過沙箱逃逸（Sandbox Escape）存取作業系統。

這課講「為什麼」瀏覽器 Pwn 與傳統二進制 Pwn 不同：瀏覽器引擎使用 Just-In-Time（JIT）編譯器將 JavaScript 編譯為原生機器碼，JIT 編譯過程中若類型推論（Type Inference）或邊界檢查（Bounds Check）出錯，就會產生類型混淆（Type Confusion）、用後釋放（UAF）或越界讀寫（OOB）。此外，瀏覽器引擎管理大量物件（ArrayBuffer、TypedArray、Object、Shape/Structure），這些物件的記憶體配置與指標關係複雜，攻擊者需理解引擎內部的物件配置（Heap Spraying、Object Spraying）才能穩定利用。

實作環境建議：較舊版本的瀏覽器（較易找到已知漏洞與符號）、關閉沙箱先練手、工具用 GDB/lldb 與瀏覽器開發人員工具，可搭配 Node.js 與 V8 的 d8 shell 練習 JavaScript 引擎漏洞。本課不放挑戰密碼，所有範例皆以練習環境為主。

### 2. 常見卡點

- JIT 編譯器會優化程式碼，類型推論錯誤可能導致生成的機器碼沒有正確的邊界檢查，觸發條件需精確的 JavaScript 程式碼（例如特定屬性存取順序與強制最佳化）。
- 瀏覽器沙箱限制渲染程序不能直接呼叫系統調用或存取檔案，單靠渲染程序 RCE 不足以完成攻擊，需額外的沙箱逃逸漏洞。
- ASLR 會隨機化瀏覽器與模組基址，需先洩漏引擎物件或程式碼位址才能組裝 ROP 鏈或 shellcode。
- 引擎的垃圾回收（GC）會不定時移動物件，Heap Spray 需大量配置物件填滿記憶體，時機與記憶體佈局難以完全預測。
- 現代瀏覽器啟用 Site Isolation 與多處理架構，同一網站的不同 iframe 可能在不同程序，利用鏈需考慮程序邊界。

### 3. 實作步驟

1. 準備練習環境：較舊版本的 Chrome/Firefox 或 Node.js/d8（V8 shell），關閉沙箱（如 Chrome 的 --no-sandbox）先練手。
2. 使用瀏覽器開發人員工具或 Node.js 檢查 JavaScript 引擎版本，確認是否有已知的 JIT 或類型混淆漏洞可供練習。
3. 撰寫觸發漏洞的 JavaScript：建立物件、觸發類型推論、強制 JIT 最佳化後再存取屬性，嘗試產生越界讀寫或類型混淆。
4. 在 GDB/lldb 下附加瀏覽器行程，下斷點於 JIT 編譯後的程式碼或引擎內部函式，觀察物件配置與指標。
5. 進行 Heap Spray：大量配置 ArrayBuffer 或 TypedArray，填滿可預測的記憶體區塊，增加命中偽造物件的機率。
6. 洩漏位址：透過越界讀取或類型混淆讓 JavaScript 物件讀取到引擎內部指標（如 map/structure 指標、程式碼位址），計算瀏覽器基址。
7. 構造 exploit：利用類型混淆或 UAF 達成任意讀寫，再建立偽造物件或覆寫函式指標（如 JIT Code 物件的入口點），達成程式碼執行。

### 4. 作業清單

1. 在 Node.js 或 d8 中撰寫觸發 JIT 類型混淆的 JavaScript，觀察引擎行為差異。
2. 建立大量 ArrayBuffer 進行 Heap Spray，在除錯器中觀察記憶體佈局。
3. 透過越界讀取洩漏一個 JavaScript 物件的內部指標（如 map 指標），計算 V8/SpiderMonkey 基址。
4. 構造類型混淆，讓一個物件被當作另一種類型存取，達成任意屬性讀寫。
5. 利用任意讀寫覆寫 JIT 函式的入口點或偽造 Function 物件，達成程式碼執行。
6. 撰寫短文（不超過 200 字）說明瀏覽器沙箱為什麼讓單靠 RCE 不足以完成攻擊。
7. 用 Python 或 JavaScript 將上述步驟整合為自動化 exploit 腳本，在練習環境中驗證。

### 5. 分級提示

提示一：JIT 編譯器的類型推論錯誤可導致生成的機器碼缺少邊界檢查，這是瀏覽器 Pwn 常見的漏洞根源。
提示二：ArrayBuffer 與 TypedArray 的後端儲存（Backing Store）可透過越界存取達到任意讀寫，是常見的利用原始碼。
提示三：Heap Spray 需大量配置同類物件填滿記憶體，增加偽造物件落在預期位置的機率。
提示四：瀏覽器沙箱限制渲染程序的系統呼叫，RCE 後仍需沙箱逃逸漏洞才能存取作業系統。

<details><summary>參考作答（摺疊）</summary>

1. 透過重複存取特定屬性強制 JIT 最佳化，再改變物件型態，可能導致 JIT 程式碼誤認為物件仍是舊型態而存取錯誤偏移。
2. 建立數百至數千個 ArrayBuffer，填入已知模式（如 0x41414141），在除錯器中搜尋該模式確認噴灑範圍。
3. 透過 TypedArray 越界讀取鄰近物件，找到 JSObject 的 map 指標，減去已知偏移得引擎基址。
4. 建立兩個型態相近但欄位配置不同的物件，透過類型混淆讓 A 物件被當作 B 物件存取，從而讀寫 B 的內部欄位。
5. 覆寫 JITCode 物件的入口點，或偽造一個 Function 物件的 code 欄位指向 shellcode，呼叫該函式即執行。
6. 沙箱限制渲染程序不能直接開啟檔案或網路連線，需額外利用核心或瀏覽器 IPC 漏洞逃出沙箱。
7. 腳本依序：載入漏洞觸發程式碼、進行 Heap Spray、洩漏位址、構造任意讀寫、建立偽造物件、觸發執行、互動 shell。
</details>

### 完成前檢查清單

- 能撰寫觸發 JIT 類型混淆或越界存取的 JavaScript
- 能進行 Heap Spray 並在除錯器中觀察記憶體佈局
- 能洩漏瀏覽器引擎位址並計算基址
- 理解沙箱對瀏覽器 exploit 完整攻擊鏈的限制

### 6. 補充概念與防禦思考

現代瀏覽器採用多層防禦：Site Isolation 將不同網站隔離至獨立程序，減少同一程序內的跨來源攻擊；沙箱（如 Chrome Sandbox）限制渲染程序的系統呼叫權限；CFI（控制流完整性）與 CET（Control-flow Enforcement Technology）保護間接呼叫與返回；JIT 程式碼頁面通常設為 W^X（寫入或執行二選一），JIT spraying 難度提升；Pointer Compression（V8）壓縮物件指標，減少位址洩漏的價值但也改變 exploit 寫法。

開發人員應盡快更新瀏覽器以修補已知 JIT 與引擎漏洞，使用內容安全政策（CSP）限制腳本來源，並對使用者輸入做嚴格驗證。偵測工具如 AddressSanitizer 與瀏覽器內建的漏洞獵殺獎金計畫（Bug Bounty）可協助在開發階段發現引擎漏洞，從根源上降低瀏覽器 Pwn 的攻擊面。

### 7. JavaScript 實作範例框架

```javascript
// 僅供架構參考，不包含任何挑戰密碼或 exploit 細節
function trigger() {
    let obj = {a: 1, b: 2};
    for (let i = 0; i < 10000; i++) {
        let temp = {a: i, b: i + 1};  // 強制 JIT 最佳化
    }
    // 此處依目標漏洞插入觸發類型混淆或越界存取的程式碼
    return obj.a;
}
// 實際 exploit 需搭配 Heap Spray、位址洩漏與任意讀寫原始碼
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際觸發條件與 exploit 細節需依目標瀏覽器版本與漏洞重新確認。

---

[→ 下一課：P206 ARM pwn](lesson6.html) | 
### 8. 與前後課的聯繫與學習建議

本課是瀏覽器 Pwn 的概念導論，介紹 JIT 引擎、類型混淆、Heap Spray 與沙箱架構。後續課程可深入具體瀏覽器引擎（V8、SpiderMonkey）的漏洞利用，以及沙箱逃逸技術。建議先掌握本課的 JavaScript 引擎物件配置與位址洩漏概念，再學習具體 exploit，因為瀏覽器環境的除錯與穩定化較傳統二進制 Pwn 複雜。實作時務必先在關閉沙箱的練習環境中驗證，確認 exploit 邏輯正確後再考慮沙箱逃逸。

[回中階目錄](../pwn-r1.html)
