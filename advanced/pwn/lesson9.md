---
layout: page
title: "P109：shellcode 撰寫"
---

### 1. 這課在做什麼

Shellcode 是攻擊者讓程式執行的最小機器碼片段，典型目標是呼叫 `execve("/bin/sh", NULL, NULL)` 取得 shell，或執行 `read`/`write` 與 `open` 讀取 flag。與之前課程透過現有程式碼（ROP/ret2libc）不同，shellcode 是攻擊者自己插入新指令，因此需要記憶體區域同時具備可寫與可執行（W^X 被關閉，NX 為 off），或利用已可執行的區域。

這課講為什麼撰寫 shellcode 需要理解系統呼叫（syscall）約定、位元組順序與空字元避免：Linux x86_64 的 syscall 透過 `syscall` 指令觸發，系統呼叫號放在 `rax`，參數依序放在 `rdi`、`rsi`、`rdx`、`r10`、`r8`、`r9`；`execve` 的號碼是 59。許多漏洞利用的輸入會被 C 語言字串函式處理，遇到 `\x00` 會截斷，因此 shellcode 應盡量避免空字元（null-free shellcode），或將輸入放在不被當作 C 字串的地方。另外，取得 `/bin/sh` 字串位址通常透過 `call` 指令跳回取得下一條指令的位址（call-pop 技巧）。

Shellcode 與 NX 是對立的：若 NX 開啟，堆疊與堆不可執行，shellcode 無法在其上跑，需轉回 P102 ROP 或 P103 ret2libc。不放挑戰密碼，實作以練習二進制為主，工具用 nasm/ld 編譯、objdump 檢查、pwntools 的 `asm()` 與 `shellcraft` 輔助。

### 2. 常見卡點

- 空字元會被 `strcpy`、`scanf("%s")` 等截斷輸入，導致 shellcode 不完整；避免空字元或把輸入交給 `read`（按長度讀取）可繞過此限制。
- x86_64 `execve` 的系統呼叫號是 59（`rax = 59`），參數 `rdi = "/bin/sh"` 位址、`rsi = 0`、`rdx = 0`，執行 `syscall` 即可。
- `call label` 會將下一條指令位址壓入堆疊；把 `/bin/sh` 字串緊跟在 `call` 後，`pop rdi` 就能拿到字串位址，不需知道絕對記憶體位置。
- 測試程式需記得 `mprotect` 或 `mmap` 加 `PROT_EXEC`，否則現代系統會因 NX 拒絕執行該記憶體。

### 3. 實作步驟

1. 偵察：確認目標程式 NX 是否關閉（否則無法在堆疊/堆上執行 shellcode，需轉 ROP/ret2libc）；確認可控輸入能寫入哪塊記憶體（堆疊、堆、BSS）以及輸入長度限制。
2. 撰寫組合語言：以 nasm 語法寫出呼叫 `execve("/bin/sh", 0, 0)` 的片段，包括建構 `/bin/sh` 字串、設定寄存器、發出 `syscall`。
3. 避免空字元：檢查編譯後的位元組是否含 `\x00`；若有，改用 `xor rax, rax` 清零後再設定低位元組，或以位元運算構造常數，避免直接 `mov rax, 0x...` 產生空字元。
4. 取得字串位址：用 `call` 指令跳過 `/bin/sh` 字串，字串緊接在 `call` 之後，執行 `call` 時會將下一條指令（即字串起始）的位址壓入堆疊，再 `pop rdi` 取得。
5. 編譯與提取：`nasm -f elf64 shellcode.asm -o shellcode.o && ld -o shellcode shellcode.o`，用 `objdump -d` 反組譯，複製機器碼位元組；或直接用 pwntools `asm(code)` 轉成位元組。
6. 測試：撰寫一個小 C 程式把 shellcode 複製到可執行記憶體（如 `mmap` `PROT_READ|PROT_WRITE|PROT_EXEC`）並跳轉執行，確認彈出 shell。
7. 送入目標：將 shellcode 放入漏洞輸入，讓程式跳轉到 shellcode 位址（需先知道該記憶體位址，或配合堆疊溢位蓋回傳位址為 shellcode 位址）。

### 4. 作業清單

1. 撰寫 64 位元 Linux shellcode，呼叫 `execve("/bin/sh", NULL, NULL)` 並確認不含 `\x00`。
2. 用 nasm/ld 編譯後，用 `objdump -d` 檢查機器碼，記錄總長度與空字元分佈。
3. 撰寫測試程式，用 `mmap` 配置可執行記憶體、複製 shellcode 並跳轉執行，驗證能取得 shell。
4. 改寫成呼叫 `write(1, "msg", len)` 印出自訂訊息的 shellcode，練習不同系統呼叫與參數設定。
5. 改寫成讀取 `/flag` 並輸出的 shellcode（僅在練習環境、不含實際比賽 flag 檔案路徑或以 `flag.txt` 代稱）。
6. 撰寫短文說明 shellcode 為什麼需要「空字元避免」以及 `call-pop` 技巧的作用。

### 5. 分級提示

提示一：x86_64 `execve` 的系統呼叫號是 59（`rax = 59`），參數 `rdi = "/bin/sh"` 位址、`rsi = 0`、`rdx = 0`，執行 `syscall` 即可。
提示二：`call label` 會將下一條指令位址壓入堆疊；把 `/bin/sh` 字串緊跟在 `call` 後，`pop rdi` 就能拿到字串位址，不需知道絕對記憶體位置。
提示三：避免空字元時，用 `xor reg, reg` 清零再 `mov al, 值` 設定單一位元組，或用 `push` 小常數，比直接 `mov rax, 大常數` 更不容易產生 `\x00`。

<details><summary>參考作答（摺疊）</summary>

1. shellcode 骨架：`xor rsi, rsi; xor rdx, rdx; mov rax, 0x3b; mov rdi, <binsh_addr>; syscall`；字串透過 `call`+`pop` 取得位址。
2. 檢查空字元：`objdump -d shellcode` 查看機器碼，任何 `\x00` 都要改寫；pwntools `asm()` 也會直接輸出位元組，可用 Python 檢查 `b'\x00' in shellcode`。
3. 測試程式需記得 `mprotect` 或 `mmap` 加 `PROT_EXEC`，否則現代系統會因 NX 拒絕執行該記憶體。
4. `write` shellcode：`rax = 1` (sys_write), `rdi = 1` (stdout), `rsi = 訊息位址`, `rdx = 長度`, `syscall`。
5. 讀取檔案 shellcode 需 `open` → `read` → `write` 三段，練習時可用 `flag.txt` 代稱實際比賽檔名，不放真實 flag。
6. 空字元會被 `strcpy`、`scanf("%s")` 等截斷輸入，導致 shellcode 不完整；避免空字元或把輸入交給 `read`（按長度讀取）可繞過此限制。
</details>

### 完成前檢查清單

- 能撰寫並編譯出不含 `\x00` 的 64 位元 `execve("/bin/sh")` shellcode
- 在可執行記憶體上測試並確認彈出 shell
- 理解系統呼叫號與參數寄存器約定（rax/rdi/rsi/rdx）
- 理解 `call-pop` 取得字串位址的原理

### 6. 補充概念與防禦思考

shellcode 的防禦核心是 W^X（Write XOR Execute）：記憶體頁面不可同時可寫與可執行，即 NX 保護。開啟 NX 後，攻擊者無法在堆疊或堆上執行自插入的 shellcode，必須轉而重用現有程式碼（ROP/ret2libc）。補充防禦包括 seccomp 封鎖 `execve`、`mprotect` 等危險系統呼叫，以及 PIE 增加取得 shellcode 位址的難度。

中階課程著重在「撰寫與測試 null-free shellcode」，理解為何 NX 會擋住 shellcode，以及 `call-pop` 如何不需絕對位址即可取得字串。shellcode 與沙箱的關係留到 P110，與核心漏洞的提權 shellcode 留到進階課程。

本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 7. pwntools 實作範例框架

以下是以 pwntools 生成與傳送 shellcode 的骨架（以本地練習程式為例）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
shellcode = asm(shellcraft.sh())  # 或手寫 asm 後確認不含 \\x00
io = process('./chall')
io.sendline(shellcode)
io.interactive()
```

實作時請依本課的漏洞類型替換：確認 NX 已關閉、用 `asm()`/`shellcraft` 生成機器碼、檢查不含 `\x00`、跳轉到 shellcode 位址。務必先在本地驗證再送遠端。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[← 上一課：P108 整數溢位](lesson8.html) | [→ 下一課：P110 沙箱逃逸入門](lesson10.html) | 
### 8. 與前後課的聯繫與學習建議

本課教你自己插入新指令執行，解決「沒有可用函式可跳、需直接取得 shell」的問題，但需要 NX 關閉（或可執行頁面），這正好與 P102 ROP、P103 ret2libc 形成對比：ROP/ret2libc 重用現有程式碼、shellcode 則插入新程式碼。後續 P110 沙箱逃逸會討論即使取得控制流也可能被 syscall 限制，P112 綜合題則需依據保護狀況選擇 shellcode、ROP 或 ret2libc。建議先在本地用 `mmap` + `mprotect` 測試 shellcode，確認不含 `\x00`。

[回中階目錄](../pwn-r1.html)
