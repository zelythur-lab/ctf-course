---
layout: page
title: "P212：漏洞挖掘流程"
---

### 1. 這課在做什麼

漏洞挖掘流程（Vulnerability Research Workflow）是從目標選定、靜態與動態分析、模糊測試、崩潰分類、根本原因分析到 exploit 建構與驗證的完整實作過程。單靠某一種技術（如模糊測試或符號執行）往往不足以找出並利用真實世界的漏洞，實戰中通常需要組合多種方法：先用靜態分析找出可疑函式與輸入進入點，再用模糊測試快速發現崩潰，接著用 GDB 與符號執行分析根本原因，最後構造 exploit 驗證可利用性。

這課講「為什麼」需要系統化的漏洞挖掘流程：CTF 題目與真實軟體都越來越複雜，漏洞可能隱藏在邏輯錯誤、競爭條件、類型混淆或多模組交互中，盲目嘗試單一技術效率低且易遺漏。標準化流程能確保分析完整、可重複，並方便團隊協作（分工做靜態分析、模糊測試、exploit 開發）。流程中的每個階段都有明確的產出（如 CFG 圖、crash 檔案、根本原因報告、exploit 腳本），便於回溯與匯報。

實作環境建議：Linux、IDA/Ghidra/radare2（靜態分析）、GDB/GEF/pwndbg（動態分析）、AFL++（模糊測試）、angr（符號執行）、pwntools（exploit 建構）。練習時可從簡單的 CTF pwn 題目開始，逐步過渡到較大型的開源專案。本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- 靜態分析時難以判斷哪個函式是真正的輸入進入點，容易在無關程式碼上浪費時間，應優先分析主函式、命令列參數處理、網路/檔案 I/O 與外部輸入函式。
- 模糊測試找到 crash 後，不一定能判斷是記憶體漏洞還是單純的邏輯錯誤，需用 GDB 檢查暫存器與堆疊，確認是否能控制程式碼執行路徑。
- 根本原因分析需區分「症狀」（段錯誤）與「原因」（沒有邊界檢查的 memcpy、未初始化的指標、use-after-free），否則修補只能治標不治本。
- exploit 建構時常因 NX、ASLR、Stack Canary、RELRO 失敗，需回頭確認目標保護機制，選擇適當的繞過技術（ROP、ret2libc、FSOP、shellcode）。
- 文件記錄不足會導致發現的漏洞無法重現或難以匯報，應每階段都紀錄工具版本、編譯選項、crash 輸入與分析結論。

### 3. 實作步驟

1. 目標選定：選擇練習二進制或開源專案的某個模組，確認有授權進行安全測試，準備原始碼（若有）與編譯後的二進制。
2. 資訊蒐集：`file`、`checksec`、`ldd`、`strings`、`objdump -d`、`readelf`，確認架構、位元、保護機制（NX、ASLR、Canary、RELRO、PIE）、相依函式庫與可疑字串。
3. 靜態分析：用 Ghidra/IDA 建立專案，檢視控制流圖（CFG），找出所有讀取使用者輸入的函式（如 scanf、gets、fread、read、recv）與記憶體操作函式（memcpy、strcpy、sprintf、malloc、free），標記可疑漏洞點。
4. 動態分析與模糊測試：編譯插桩版本（afl-gcc），準備種子，啟動 AFL++ 模糊測試，收集 crash 與 hang 檔案。
5. 崩潰分類：將 crash 依類型分類（段錯誤、中止、無限迴圈），用 GDB 分析每個 crash 的暫存器、堆疊、指令指標，確認是否能控制 EIP/RIP。
6. 根本原因分析：回到靜態分析結果，找出導致 crash 的精確程式碼行與條件（例如長度檢查缺失、指標未經驗證直接解引用），撰寫簡短的根本原因說明。
7. Exploit 建構：根據漏洞類型與保護機制，選擇適當技術（溢位→ROP/ret2libc、堆漏洞→tcache/unlink、格式化字串→洩漏位址、FSOP→偽造 FILE），用 pwntools 撰寫 exploit 腳本。
8. 驗證與文件：在本地執行 exploit 確認成功（取得 shell 或預期行為），撰寫漏洞報告（影響、複現步驟、根本原因、建議修補），並紀錄所有工具版本與輸入檔案。

### 4. 作業清單

1. 選擇一個練習 pwn 二進制，執行 `file`、`checksec`、`strings` 並記錄所有保護機制與可疑字串。
2. 用 Ghidra 或 IDA 開啟二進制，繪製 main 與易受攻擊函式的控制流圖，標記所有使用者輸入進入點。
3. 編譯 afl 插桩版本，準備種子，啟動 AFL++ 模糊測試至少 10 分鐘，收集 crash 檔案。
4. 用 GDB 分析每個 crash，確認暫存器與堆疊狀態，判斷是否可控制程式碼執行。
5. 找出 crash 的根本原因程式碼行，說明為什麼會發生（例如缺少邊界檢查）。
6. 根據漏洞類型與保護機制，選擇 exploit 技術（ROP、ret2libc、tcache 等）並用 pwntools 撰寫 exploit 腳本。
7. 在本地執行 exploit，確認能達到預期目標（如印出 flag 字串或取得 shell）。
8. 撰寫漏洞報告（不超過 500 字），包含影響、複現步驟、根本原因與建議修補。
9. 整理所有工具版本、編譯選項、crash 輸入與 exploit 腳本，確保流程可重複。
10. 撰寫短文（不超過 200 字）說明漏洞挖掘流程中「靜態分析 → 模糊測試 → 崩潰分析 → exploit 建構」各階段的價值。

### 5. 分級提示

提示一：漏洞挖掘是循序漸進的流程，靜態分析找可疑點、模糊測試找 crash、GDB 分析可利用性、exploit 建構驗證影響，缺一不可。
提示二：靜態分析時應優先關注讀取外部輸入的函式（scanf、gets、read、recv）與記憶體操作函式（memcpy、strcpy、malloc、free）。
提示三：crash 不等於可利用漏洞，需用 GDB 確認是否能控制 EIP/RIP 或達成任意讀寫。
提示四：exploit 建構前務必確認目標保護機制（NX、ASLR、Canary、RELRO），選擇對應的繞過技術。

<details><summary>參考作答（摺疊）</summary>

1. 資訊蒐集輸出範例：ELF 64-bit LSB，Canary 無，NX 啟用，PIE 啟用，RELRO Full，相依 libc-2.31，可疑字串包含 "admin" 與 "/bin/sh"。
2. 靜態分析：main 函式呼叫 vulnerable()，vulnerable 中用 `gets(buf)` 無邊界檢查，buf 位於 rbp-0x40，返回位址在 rbp+0x0，溢出 72 位元組可覆寫返回位址。
3. AFL 模糊測試：種子為 "test\n"，運行後產生多個 crash 檔案，位於 findings/crashes/。
4. GDB 分析：crash 時 rip 被 0x4141414141414141 覆寫，rsp 指向可控堆疊，確認可控制程式碼執行。
5. 根本原因：gets() 不檢查輸入長度，導致堆疊緩衝區溢出，應替換為 fgets() 並限制長度。
6. Exploit：NX 啟用，用 ret2libc，先洩漏 puts GOT 位址計算 libc 基址，再構造 system("/bin/sh") ROP 鏈。
7. 驗證：本地執行 exploit 取得 shell，`id` 顯示當前使用者，確認 exploit 有效。
8. 漏洞報告結構：標題、影響（程式碼執行）、複現步驟（編譯、執行、輸入 payload）、根本原因（gets 無邊界檢查）、建議修補（用 fgets、開啟編譯器保護）。
9. 可重複性：紀錄 afl-gcc 版本、GDB 版本、pwntools 版本、crash 輸入檔案與 exploit 腳本。
10. 各階段價值：靜態分析縮小搜尋範圍、模糊測試快速發現 crash、崩潰分析確認可利用性、exploit 建構證明實際影響。
</details>

### 完成前檢查清單

- 能執行完整漏洞挖掘流程（資訊蒐集→靜態分析→模糊測試→崩潰分析→根本原因→exploit→報告）
- 能用 Ghidra/IDA 分析控制流圖並找出使用者輸入進入點
- 能用 AFL++ 發現 crash 並用 GDB 判斷可利用性
- 能撰寫 exploit 並產出可重複的漏洞報告

### 6. 補充概念與防禦思考

漏洞挖掘流程並非一次性的線性過程，實務上常為迴圈：exploit 建構失敗時需回到崩潰分析重新確認根本原因，靜態分析發現新可疑點時需再啟動模糊測試。大型專案通常採用「攻防紅藍對抗」模式，紅隊負責找漏洞與建構 exploit，藍隊負責修補與偵測，兩者互饋提升整體安全性。

防禦端應將漏洞挖掘流程納入開發生命週期（SDLC）：程式碼審查（靜態分析）、CI/CD 中的自動化模糊測試、編譯器保護（Stack Canary、NX、ASLR、RELRO、CFI）與執行期防護（seccomp、AppArmor、SELinux）。當外部研究員回報漏洞時，應建立明確的漏洞回報與修補流程（如 CVE 申請、補丁發布），並從根本原因出發修補，而非僅修補特定 crash 輸入，防止同類漏洞再次出現。

### 7. 漏洞挖掘流程範例框架

```bash
# 1. 資訊蒐集
file chall && checksec --file=chall && strings chall | grep -E "flag|admin|/bin/sh"
# 2. 編譯插桩版本並準備種子
afl-gcc -o chall_asan -fsanitize=address chall.c
mkdir -p seeds findings && echo "AAAA" > seeds/seed1
# 3. 模糊測試
afl-fuzz -i seeds -o findings -- ./chall_asan @@
# 4. GDB 分析 crash
gdb --args ./chall_asan < findings/crashes/id:000001
# 5. pwntools 撰寫 exploit（範例框架）
# from pwn import *
# io = process('./chall')
# payload = b"A"*offset + p64(target)
# io.sendline(payload); io.interactive()
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際偏移、目標與工具版本需依練習二進制重新確認。

---

[回中階目錄](../pwn-r1.html)
