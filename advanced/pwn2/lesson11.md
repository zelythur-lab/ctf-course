---
layout: page
title: "P211：模糊測試AFL"
---

### 1. 這課在做什麼

模糊測試（Fuzzing）是自動將大量半隨機或結構化的輸入送入目標程式，監控程式是否崩潰、挂起或產生異常行為，進而找出記憶體漏洞（緩衝區溢位、使用後釋放、越界讀寫等）。AFL（American Fuzzy Lop）是其中最廣泛使用的覆蓋導向型模糊測試器，透過編譯時插桩（instrumentation）紀錄程式的控制流轉移（edge coverage），優先選擇能觸發新路徑的輸入進行突變（mutation），持續擴大程式碼覆蓋率，直到找出崩潰輸入為止。

這課講「為什麼」模糊測試是漏洞挖掘的重要手段：符號執行雖能精確解析路徑，但受路徑爆炸限制，難以擴展到大型程式；模糊測試則不關心程式邏輯，只靠大量輸入與覆蓋率回饋，能快速在真實執行環境中找出邊界條件錯誤、輸入驗證缺失與記憶體管理錯誤。許多真實世界的 CVE 漏洞（包括瀏覽器、圖片庫、壓縮庫）皆是透過模糊測試發現。在 Pwn 課程中，AFL 常用於自動找到可觸發漏洞的輸入，再搭配崩潰分析（GDB）與 exploit 建構（ROP、shellcode）完成完整攻擊鏈。

實作環境建議：Linux、AFL++（AFL 的改進版，建議優先使用）、gcc/clang 與 afl-gcc/afl-clang-fast 編譯器、QEMU 模式（無原始碼時）、GDB 與 pwntools 用於崩潰分析。練習用二進制需編譯為可插桩版本（`afl-gcc -o chall chall.c`）。本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- AFL 需要編譯時插桩，若無原始碼只能用 QEMU 模式（`afl-qemu-trace`），速度較慢且覆蓋率較粗糙。
- 初始種子（seed corpus）品質影響結果：若種子太簡單，模糊測試長時間都無法深入程式內部邏輯，應準備多個具代表性的輸入檔案。
- 目標程式若讀取 stdin，直接當作 fuzz 目標；若讀取檔案或網路，需寫出一個小的 harness（包裝程式）將 AFL 傳入的資料轉給目標函式。
- 崩潰輸入不一定等於可利用漏洞：有些崩潰只是 Denial of Service，需用 GDB 分析是否能控制 EIP/RIP、是否能達成任意讀寫。
- AFL 的字典（dictionary）與縮減（tmin、afl-cmin）可顯著提升效率：字典提供常見關鍵字（如 "admin"、"{}"、特殊符號），tmin 將崩潰輸入縮減為最小複現案例。
- 並行模式（主節點與從節點共享發現的路徑）可加速大型目標的模糊測試，但需注意檔案系統與鎖機制。

### 3. 實作步驟

1. 安裝 AFL++：從原始碼編譯或使用官方 Docker 鏡像，確認 `afl-gcc`、`afl-fuzz` 可執行。
2. 編譯練習二進制：`afl-gcc -o chall chall.c`（若需 ASAN 偵測記憶體錯誤，加上 `-fsanitize=address`）。
3. 準備種子資料夾：建立 `seeds/`，放入一個或多個小型合法輸入檔案。
4. 建立輸出資料夾：`mkdir -p findings`，用來儲存發現的崩潰與隊列。
5. 啟動 AFL：`afl-fuzz -i seeds -o findings -- ./chall @@`（若讀取 stdin，用 `./chall` 不帶 `@@`，AFL 會透過 stdin 傳入）。
6. 觀察 AFL 介面：executions/sec、paths total、crashes、hangs，當出現 crashes 時停止或繼續觀察。
7. 分析崩潰：將 `findings/crashes/id:*` 輸入放入 GDB（`gdb --args ./chall < crash_file`），觀察 EIP/RIP 是否被控制、堆疊狀態，確認是否可利用。
8. 縮減崩潰輸入：`afl-tmin -i crash_file -o min_crash -- ./chall @@`，取得最小複現案例，方便後續 exploit 建構。
9. 用 pwntools 根據崩潰分析結果撰寫 exploit，在本地驗證。

### 4. 作業清單

1. 安裝 AFL++ 並確認 `afl-fuzz`、`afl-gcc` 可正常執行。
2. 撰寫一個含緩衝區溢位的 C 程式，編譯為 afl 插桩二進制。
3. 準備種子輸入，啟動 AFL 模糊測試，等待出現第一個 crash。
4. 用 GDB 分析 crash 輸入，確認是否能控制返回位址或發生段錯誤。
5. 用 `afl-tmin` 縮減 crash 輸入為最小複現案例。
6. 準備一個字典（dictionary）檔案，重新啟動 AFL 觀察是否加速發現新路徑。
7. 以並行模式（一主多從）啟動 AFL，比較與單節點的速度差異。
8. 撰寫短文（不超過 200 字）說明覆蓋導向型模糊測試與黑盒模糊測試的差異。
9. 用 pwntools 將分析出的溢位偏移與 payload 整合為 exploit，在本地驗證。

### 5. 分級提示

提示一：AFL 是覆蓋導向型模糊測試器，會紀錄程式的控制流邊緣，優先突變能觸發新路徑的輸入。
提示二：種子品質很重要，準備多個具代表性的輸入檔案可讓 AFL 更快深入程式邏輯。
提示三：崩潰不一定可利用，需用 GDB 分析是否能控制 EIP/RIP 以及堆疊狀態。
提示四：`afl-tmin` 可將 crash 輸入縮減為最小複現案例，字典可提供常見關鍵字加速突變。

<details><summary>參考作答（摺疊）</summary>

1. 安裝命令範例：`git clone https://github.com/AFLplusplus/AFLplusplus && cd AFLplusplus && make && sudo make install`，或使用 `docker run -it aflplusplus/aflplusplus`。
2. 編譯：`afl-gcc -o vuln vuln.c`，若需 ASAN：`afl-gcc -fsanitize=address -o vuln_asan vuln.c`。
3. 啟動：`mkdir seeds findings && echo "test" > seeds/seed1 && afl-fuzz -i seeds -o findings -- ./vuln @@`。
4. GDB 分析：`gdb --args ./vuln < findings/crashes/id:000001,...`，或 `./vuln < crash_file` 在 GDB 下執行，用 `info registers` 查看 rip/eip。
5. 縮減：`afl-tmin -i findings/crashes/id:000001,... -o min_crash -- ./vuln @@`。
6. 字典：建立 `dict.txt` 內含常見關鍵字（每行一個），啟動時加上 `-x dict.txt`。
7. 並行：第一個節點 `-M main`，後續節點 `-S fuzzer1 -S fuzzer2`，共享 `findings` 目錄。
8. 覆蓋導向型靠編譯插桩回饋路徑，黑盒模糊測試不了解程式內部，僅靠輸入與崩潰回饋。
9. pwntools 整合：從 GDB 取得偏移後 `payload = b"A"*offset + p64(target)`，`io = process('./vuln')`, `io.sendline(payload)`, `io.interactive()`。
</details>

### 完成前檢查清單

- 能安裝 AFL++ 並啟動基本模糊測試
- 能準備種子與字典，理解它們對模糊測試效率的影響
- 能用 GDB 分析 AFL 產生的 crash 並判斷是否可利用
- 能用 afl-tmin 縮減 crash 輸入並用 pwntools 撰寫 exploit

### 6. 補充概念與防禦思考

模糊測試的變體豐富：覆蓋導向型（AFL++）靠編譯插桩回饋路徑、黑盒模糊測試（如 radamsa）不需原始碼但效率較低、灰盒模糊測試（如 libFuzzer、Honggfuzz）介於兩者之間、硬體輔助模糊測試（如 Intel PT）可取得更精確的控制流資訊。結合 ASAN（AddressSanitizer）、MSAN（MemorySanitizer）、UBSAN（UndefinedBehaviorSanitizer）可讓模糊測試更早偵測記憶體錯誤與未定義行為。

防禦方面，開發人員應將模糊測試納入 CI/CD 開發流程，對所有解析使用者輸入的程式庫（圖片、影音、壓縮、文件格式）持續執行模糊測試，並修復發現的崩溃。編譯時啟用 ASAN 與 _FORTIFY_SOURCE，執行期啟用 seccomp 限制系統呼叫，可縮小漏洞被利用後的影響。模糊測試本身是防禦工具而非攻擊載體，開發團隊越早透過模糊測試找出並修復漏洞，攻擊者能利用的攻擊面就越小。

### 7. AFL 實作範例框架

```bash
# 編譯帶插桩的練習二進制（僅供練習環境）
afl-gcc -o vuln vuln.c
# 準備種子與輸出目錄
mkdir -p seeds findings && printf 'AAAA' > seeds/seed1
# 啟動 AFL 模糊測試（@@ 表示從檔案讀取，無 @@ 則從 stdin）
afl-fuzz -i seeds -o findings -x dictionary.txt -- ./vuln @@
# 縮減 crash（僅供練習環境）
afl-tmin -i findings/crashes/id:000001 -o min_crash -- ./vuln @@
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際目標程式、種子與字典需依練習二進制重新準備。

---

[→ 下一課：P212 漏洞挖掘流程](lesson12.html) | 
### 8. 與前後課的聯繫與學習建議

本課是模糊測試的導論，介紹 AFL++ 的覆蓋導向機制、種子、字典與 crash 分析。它與 P210 符號執行（angr）形成互補：AFL 單靠大量輸入快速找出崩潰，angr 則能精確解析特定路徑並產生 exploit 輸入；兩者常結合使用（先 AFL 找漏洞，再 angr 分析與產生 exploit）。後續 P212 漏洞挖掘流程則會將靜態分析、動態分析、模糊測試與符號執行串接成完整的漏洞挖掘工作流。建議先徹底掌握本課的 AFL 啟動、crash 分析與縮減，再進入完整漏洞挖掘流程。

[回中階目錄](../pwn-r1.html)
