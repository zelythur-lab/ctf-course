---
layout: page
title: "P207：Windows pwn概念"
---

### 1. 這課在做什麼

Windows Pwn 是針對 Windows 作業系統與應用程式二進制的漏洞利用技術。與 Linux ELF 不同，Windows 二進制使用 PE（Portable Executable）格式，記憶體配置、例外處理（SEH、VEH）、動態連結函式（IAT/EAT）與緩衝區溢位保護（GS Cookie、DEP/NX、ASLR、CFG）皆有其獨特機制。Windows Pwn 常見於伺服器應用程式、驅動程式與客戶端軟體，攻擊目標通常是達成程式碼執行（RCE）或權限提升。

這課講「為什麼」Windows Pwn 與 Linux Pwn 思考方式不同：Windows 使用例外處理鏈（Structured Exception Handling, SEH）作為錯誤處理機制，舊版程式中 SEH 記錄儲存在堆疊上，溢位可覆寫 SEH 指標（SEHOP 出現前）達成控制流劫持。Windows 的函式匯出與匯入透過 IAT（Import Address Table）與 EAT（Export Address Table）管理，ret2plt 在 Windows 上較少見，常見的利用原始碼為 ret2libc（透過 ntdll.dll / kernel32.dll / user32.dll）與 ROP。DEP（Data Execution Prevention，對應 NX）阻止執行資料頁面，ASLR 隨機化模組基址，CFG（Control Flow Guard）驗證間接呼叫目標，這些都需要針對 Windows 環境調整 exploit。

實作環境建議：Windows 7/10 虛擬機（較舊版本較易練習）、PE 二進制、工具用 x64dbg、WinDbg、pwntools（windows 區）與 mona.py（Immunity Debugger 外掛）。練習時可關閉 DEP 與 ASLR 以降低難度。本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- PE 格式的區塊（.text、.data、.rdata、.idata）與區段權限需理解，IAT 儲存匯入函式位址，覆寫 IAT 可達成類似 GOT 覆寫的效果。
- SEH 鏈頭存於 FS:[0]（x86）或 GS:[0]（x64），每個 SEH 記錄包含 Next 與 Handler 指標，溢位覆寫 Handler 可控制例外處理流程（SEH-based exploit）。
- GS Cookie（Stack Cookie）與 Linux Stack Canary 類似，函式返回前檢查，不匹配會呼叫 __security_check_cookie 並終止程式。
- DEP 阻止執行堆疊與堆上的 shellcode，需用 ROP 或 VirtualProtect 將頁面標記為可執行（PAGE_EXECUTE_READWRITE）。
- ASLR 隨機化 EXE 與 DLL 基址，需先洩漏一個模組位址（例如透過例外資訊或記憶體洩漏）才能組裝精確的 ROP 鏈。

### 3. 實作步驟

1. 準備 Windows 練習環境（虛擬機）與除錯工具（x64dbg/WinDbg/Immunity Debugger），確認可附加目標行程。
2. 偵察保護機制：用 checksec 或 PE 檢視工具確認 DEP、ASLR、GS Cookie、CFG、SafeSEH 狀態，練習時可先關閉 DEP 與 ASLR。
3. 找出溢位點：用盡量長的輸入（如 5000 個 'A'）觸發崩潰，在除錯器中觀察 EIP/RIP 是否被覆寫，用 `!mona findmsp` 或 pattern_offset 確認精確偏移。
4. 確認控制流劫持方式：舊版程式可嘗試 SEH 覆寫，較新程式則直接覆寫回傳位址（SEHOP 開啟後 SEH 利用變困難）。
5. 尋找 ROP gadget：用 `!mona rop` 或 x64dbg 搜尋 `pop pop ret`、`pop eax; ret` 等 gadget，注意 DEP 開啟時需從非 ASLR 模組（如程式本身或舊版 DLL）取 gadget。
6. 構造 exploit：若 DEP 關閉，可直接將 shellcode 放在堆疊並覆寫返回位址；若 DEP 開啟，構造 ROP 鏈呼叫 VirtualProtect 將 shellcode 頁面標記為可執行，再跳到 shellcode。
7. 在 Windows 虛擬機中驗證 exploit 成功（計算機彈出或 shell 出現），確認無誤後可嘗試開啟 DEP/ASLR/CFG 的較困難環境。

### 4. 作業清單

1. 撰寫一個 Windows 易受攻擊的 C 程式，編譯為 PE，關閉 DEP/ASLR 後找出堆疊溢位與返回位址偏移。
2. 在 x64dbg/WinDbg 中附加行程，觸發崩潰並觀察 EIP/RIP 與 SEH 鏈（FS:[0] / GS:[0]）。
3. 使用 pattern_create 與 pattern_offset 確認覆寫返回位址所需的精確位元組數。
4. 搜尋 ROP gadget（`pop pop ret`、`push esp; ret`等），記錄可用位址（注意 ASLR 與模組基址）。
5. 撰寫 DEP 關閉時的 shellcode exploit，將 shellcode 放於堆疊並覆寫返回位址跳轉。
6. 撰寫 DEP 開啟時的 ROP exploit，呼叫 VirtualProtect 將 shellcode 頁面設為可執行後跳轉。
7. 撰寫短文（不超過 200 字）說明 Windows SEH 與 Linux Stack Canary 在防禦機制上的差異。
8. 用 pwntools 或 Python 將 exploit 整合為自動化腳本，在 Windows 虛擬機中驗證。

### 5. 分級提示

提示一：Windows 例外處理鏈（SEH）儲存在堆疊上，舊版程式溢位可覆寫 SEH Handler 達成控制流劫持，SEHOP 開啟後會驗證鏈完整性。
提示二：DEP 阻止執行資料頁面，開啟後不能直接跳到堆疊 shellcode，需用 ROP 呼叫 VirtualProtect。
提示三：IAT 儲存匯入函式位址，覆寫 IAT 可達到類似 Linux GOT 覆寫的效果。
提示四：ASLR 隨機化模組基址，需先洩漏一個 DLL 或 EXE 位址才能計算精確的 ROP gadget 位址。

<details><summary>參考作答（摺疊）</summary>

1. 編譯命令範例：`cl.exe /GS- /nologo /Ox /D "WIN32" /D "_CONSOLE" /D "_CRT_SECURE_NO_WARNINGS" vuln.c`，關閉 GS 與優化以練習。
2. SEH 鏈頭位於 FS:[0]（32 位元）或 GS:[0]（64 位元），每個記錄結構為 {Next, Handler}，溢位覆寫 Handler 後觸發例外即跳轉。
3. 用 `!mona findmsp`（Immunity Debugger）或 x64dbg 的 pattern 搜尋功能，確認覆寫 EIP 需要的偏移（例如 260 個位元組）。
4. 非 ASLR 模組（如程式本身若未開 ASLR，或舊版 DLL）的 gadget 位址固定，可用於構造 ROP 鏈。
5. DEP 關閉時：payload = padding + shellcode + 返回位址（指向堆疊上 shellcode 位置，如 `jmp esp`）。
6. DEP 開啟時：構造 ROP 呼叫 `VirtualProtect(lpAddress, dwSize, flNewProtect, &flOldProtect)`，將 shellcode 所在頁面標記為 PAGE_EXECUTE_READWRITE，再跳到 shellcode。
7. GS Cookie 與 Stack Canary 概念相近，都是函式返回前檢查隨機值，不匹配則終止程式，但 Windows 實作細節（如 __security_cookie 全域變數）不同。
8. 腳本依序：產生 payload、啟動目標行程、送入輸入、觸發崩潰/例外、觀察控制流、互動 shell。
</details>

### 完成前檢查清單

- 能在 Windows 除錯器中找出堆疊溢位與返回位址偏移
- 能說明 DEP、ASLR、GS Cookie 與 CFG 對 Windows exploit 的影響
- 能構造 DEP 開啟時的 ROP 鏈呼叫 VirtualProtect
- 理解 SEH 與直接覆寫返回位址兩種控制流劫持方式的適用情境

### 6. 補充概念與防禦思考

Windows 現代防禦機制豐富：DEP/NX 阻止資料頁面執行、ASLR 隨機化模組位址、GS Cookie 防禦堆疊溢位、SafeSEH 與 SEHOP 驗證例外處理鏈完整性、CFG（Control Flow Guard）驗證間接呼叫目標是否為合法函式入口、ACG（Arbitrary Code Guard）與 W^X 限制 JIT 程式碼頁面。這些機制共同使得 Windows exploit 需組合多種繞過技術（如 ROP + 洩漏模組基址 + CFG 繞過）。

開發人員應啟用 /GS（Stack Cookie）、/DYNAMICBASE（ASLR）、/NXCOMPAT（DEP）與 /guard:cf（CFG）編譯選項，並對使用者輸入做嚴格的長度與邊界檢查。偵測工具如 Application Verifier、PageHeap 與 AddressSanitizer 可協助在開發階段發現 Windows 應用程式的記憶體漏洞，從根源上降低 Windows Pwn 的攻擊面。

### 7. pwntools / Python 實作範例框架

```python
from pwn import *
context(log_level='debug', arch='i386', os='windows')
# io = process('chall.exe')  # Windows 本地
# io = remote(host, port)
# 第一階段：溢位覆寫返回位址
offset = 260  # 依實際二進制調整
payload = b"A"*offset
# 範例：jmp esp 或 pop pop ret 位址（需依模組與 ASLR 調整）
ret = p32(0x00401234)
shellcode = b"\xcc" * 100  # 置換為真實 shellcode
payload += ret + shellcode
io.sendline(payload)
io.interactive()
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際偏移、gadget 與 shellcode 需依目標 Windows 二進制重新確認。

---

[→ 下一課：P208 沙箱逃逸深入](lesson8.html) | 
### 8. 與前後課的聯繫與學習建議

本課是 Windows Pwn 的概念導論，介紹 PE 格式、SEH、DEP、ASLR 與 GS Cookie 等 Windows 特有機制。後續課程可深入 Windows 核心（驅動程式）漏洞、CFG 繞過與權限提升。建議先徹底掌握本課的 Windows 崩潰分析、ROP gadget 搜尋與 VirtualProtect 繞過 DEP 的思路，再進入較複雜的 Windows exploit。實作時務必先在關閉 DEP/ASLR 的 Windows 虛擬機中驗證，確認 exploit 邏輯正確後再嘗試開啟完整保護的環境。

[回中階目錄](../pwn-r1.html)
