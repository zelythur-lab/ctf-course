---
layout: page
title: "P209：ROP鏈自動化"
---

### 1. 這課在做什麼

ROP（Return-Oriented Programming）鏈自動化是指用工具自動搜尋二進制中的 gadget（以 ret 結束的小指令片段），並根據目標（如呼叫 system("/bin/sh")、覆寫 GOT、建立任意讀寫）自動組裝 ROP 鏈，而非人工逐個尋找 gadget 與計算堆疊佈局。現代二進制常開啟 NX（DEP），使得直接執行堆疊 shellcode 失效，ROP 成為繞過 NX 的標準技術；但隨著 gadget 數量增多、呼叫約定複雜與 ASLR 隨機化，手工構造 ROP 鏈耗時且容易出錯，自動化工具因此變得重要。

這課講「為什麼」ROP 鏈自動化值得學習：ROP  exploit 的核心是將堆疊佈裝成一系列返回位址，每次函式返回都跳到下一個 gadget，最後達成預期操作。手工尋找 gadget 需反彙組整個二進制、篩選以 ret 結尾的指令、確認每個 gadget 的副作用（會修改哪些暫存器）、並精確計算堆疊偏移；自動化工具（如 ROPgadget、ROPper、pwntools 的 ROP 模組、angr）能快速列出所有可用 gadget、根據約束（如避免包含 null 位元組、指定暫存器值）搜尋組合，並產生可直接送入 target 的 payload。

實作環境建議：Linux ELF（32/64 位元）、開啟 NX 關閉 ASLR 先練手、工具用 pwntools（ROP 模組）、ROPgadget、ROPper、objdump/radare2。本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- gadget 副作用難以預測：某個 `pop rdi; ret` 看似只影響 rdi，但若後續指令還會改寫 rsp 或其他暫存器，可能破壞後續 ROP 鏈。
- null 位元組（0x00）與壞字元（badchars）會截斷 payload，若目標使用 `strcpy` 或 `gets` 輸入，ROP 鏈中的位址不能包含這些字元。
- 64 位元下堆疊必須 16 位元組對齊，否則某些函式（如 system 內部呼叫的 SSE 指令）會觸發段錯誤，需插入對齊 gadget（如 `ret`）。
- ASLR 讓程式碼段位址隨機化，ROP 鏈中的 gadget 位址需配合位址洩漏（leak）動態計算，純靠硬編碼位址通常無法在遠端成功。
- 某些函式需要多個參數（如 `open(filename, flags, mode)` 需 rdi, rsi, rdx），需找到能依序設定多個暫存器的 gadget（如 `pop rdi; pop rsi; pop rdx; ret`），不一定每個二進制都有。

### 3. 實作步驟

1. 準備練習二進制，開啟 NX 關閉 ASLR，確認可透過 pwntools 與 GDB 除錯。
2. 用 `ROPgadget --binary chall` 或 `ropper --file chall` 列出所有 gadget，重點尋找 `pop rdi; ret`、`pop rsi; ret`、`pop rdx; ret`、`pop rax; ret`、`syscall; ret` 及 `ret`（對齊用）。
3. 用 pwntools 的 `ROP` 模組載入二進制：`rop = ROP('./chall')`，檢查可用的 gadget 與呼叫約定。
4. 確認目標：若是 ret2libc，需先洩漏 libc 位址（例如透過 GOT 讀取），再計算 system 與 "/bin/sh" 在 libc 中的偏移；若是 ret2plt，直接呼叫 PLT 中的函式（如 puts）洩漏位址。
5. 構造 ROP 鏈：`rop.raw(padding) + rop.call(system, [binsh])` 或手工組裝 `pop rdi; binsh_addr; system_addr`，注意 64 位元堆疊對齊插入 `ret`。
6. 在本地執行驗證：`io = process('./chall')`，送出 payload，確認程式如預期呼叫 system 並取得 shell。
7. 若需遠端，先加入 leak 階段（呼叫 puts@plt 印出 GOT 中的 libc 位址），再計算 libc 基址並組裝第二階段 ROP 鏈，再次送出 payload。

### 4. 作業清單

1. 用 ROPgadget 列出練習二進制的所有 gadget，找出 `pop rdi; ret` 與 `ret` 的位址。
2. 用 pwntools ROP 模組自動構造呼叫 `puts@plt` 並傳入 GOT 中某個函式（如 `puts` 或 `printf`）的 GOT 位址的 ROP 鏈，洩漏 libc 位址。
3. 計算 libc 基址後，構造呼叫 `system("/bin/sh")` 的第二階段 ROP 鏈。
4. 處理 64 位元堆疊 16 位元組對齊，插入 `ret` gadget 消除段錯誤。
5. 處理 badchars：若輸入經過 `strcpy`，確認 ROP 鏈位址不含 0x00，必要時尋找不含 null 的替代 gadget。
6. 用 angr 或 ROPper 尋找更複雜的多參數 gadget（如 `pop rdi; pop rsi; pop rdx; ret`），練習呼叫 `open`、`read`、`write`。
7. 用 pwntools 將 leak 與第二階段 ROP 整合為自動化遠端 exploit 腳本，在本地練習程式上驗證。

### 5. 分級提示

提示一：ROP 鏈是以 ret 結束的 gadget 序列，每次返回都跳到下一個 gadget，堆疊佈局即為一系列地址的串列。
提示二：64 位元 Linux 的前六個參數依序經 rdi, rsi, rdx, rcx, r8, r9 傳遞，system 僅需 rdi 指向 "/bin/sh" 字串。
提示三：64 位元下 `call` 指令前堆疊必須 16 位元組對齊，若崩潰於 SSE 指令，嘗試在 ROP 鏈開頭插入一個 `ret` gadget。
提示四：ASLR 讓程式碼位址隨機化，需先透過 ret2plt 洩漏 libc GOT 位址，再計算 system 與 "/bin/sh" 的實際位址。

<details><summary>參考作答（摺疊）</summary>

1. `ROPgadget --binary chall --only "pop|ret"` 可快速過濾出 pop + ret 類 gadget，記錄 `pop rdi; ret` 與單純 `ret` 的位址。
2. 第一階段 payload：padding + `pop rdi; puts_got_addr; puts_plt_addr; main_addr`，執行後程式會印出 puts 在 libc 中的位址，返回 main 等待第二階段。
3. libc 基址 = 漏洞位址 - puts 在 libc 中的偏移（如 0x809c0），system = libc_base + system_offset，binsh = libc_base + 欲尋找的 "/bin/sh" 偏移。
4. 第二階段 payload：padding + [ret 對齊] + `pop rdi; binsh_addr; system_addr`，執行後應取得 shell。
5. 64 位元對齊：若發生段錯誤，在 ROP 鏈最前面加入 `p64(ret_gadget)`，使堆疊偏移 8 位元組，恢復 16 位元組對齊。
6. badchars 處理：若位址含 0x00 會被截斷，尋找位址不含 null 的 gadget，或改用 ret2syscall（透過 syscall 直接執行 execve，減少對 libc 的依賴）。
7. pwntools 整合：`rop = ROP('./chall')`, `rop.call(puts_plt, [puts_got])`, `rop.call(main)`, 送出後讀取 leak、計算 libc、組裝第二階段 `rop.system(next(libc.search(b"/bin/sh")))`，再送出並 `io.interactive()`。
</details>

### 完成前檢查清單

- 能用 ROPgadget/pwntools 找出 `pop rdi; ret` 與 `ret` gadget
- 能構造第一階段 ROP 洩漏 libc 位址
- 能計算 libc 基址並構造 `system("/bin/sh")` 第二階段 ROP
- 能處理 64 位元堆疊 16 位元組對齊與 badchars

### 6. 補充概念與防禦思考

ROP 自動化工具雖強大，但仍有限制：ROPgadget 與 ROPper 主要做靜態 gadget 搜尋，不會執行程式，因此無法得知執行時的實際狀態（如堆疊對齊、暫存器值）；pwntools 的 ROP 模組需二進制有符號資訊或已知 PLT/GOT；angr 則能做符號執行與路徑探索，但速度較慢，對大型二進制可能難以擴展。CFG（Control Flow Guard）、CET（Control-flow Enforcement Technology，包含 Shadow Stack 與 IBT）與 PAC（Pointer Authentication）會直接限制 ROP 的可行性，因為它們會驗證間接跳轉目標是否為合法的函式入口或返回位址。

防禦方面，開發人員應啟用 NX、ASLR、Stack Canary、RELRO 與 CFG/CET，並避免將使用者輸入直接當作格式化字串或長度傳給危險函式。偵測 ROP 攻擊可從異常的返回位址序列（同一函式內大量 ret 指令、非函式入口的返回位址）入手，EDR 與反惡意軟體產品常會行為監控這類模式。

### 7. pwntools 實作範例框架

```python
from pwn import *
context(log_level='debug', arch='amd64')
elf = ELF('./chall')
libc = ELF('./libc.so.6')
rop = ROP(elf)
# 第一階段：洩漏 puts GOT 位址
rop.call(elf.plt['puts'], [elf.got['puts']])
rop.call(elf.sym['main'])
payload = flat({offset: rop.chain()})
io = process('./chall')
io.sendline(payload)
leak = u64(io.recvline().strip().ljust(8, b'\x00'))
libc.address = leak - libc.sym['puts']
# 第二階段：system("/bin/sh")
rop2 = ROP(libc)
rop2.system(next(libc.search(b'/bin/sh')))
payload2 = flat({offset: [ret_gadget] + rop2.chain()})
io.sendline(payload2)
io.interactive()
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際偏移、gadget 與 libc 符號需依目標二進制重新確認。

---

[→ 下一課：P210 符號執行angr](lesson10.html) | 
### 8. 與前後課的聯繫與學習建議

本課是 ROP 鏈自動化的導論，介紹 gadget 搜尋、ret2plt 洩漏與 ret2libc 第二階段構造。它與前面的 P201–P208 堆利用、FSOP、核心 Pwn 等課程互補：當程式開啟 NX 時，ROP 通常是達成控制流劫持的首選；後續 P210 符號執行（angr）則可進一步自動化尋找漏洞觸發輸入與路徑，與 ROP 自動化形成「找漏洞 + 構造 exploit」的完整自動化鏈。建議先徹底掌握本課的 gadget 搜尋、堆疊對齊與 leak + 二階段 ROP 流程，再進入符號執行等更進階的自動化技術。

[回中階目錄](../pwn-r1.html)
