---
layout: page
title: "P103：ret2libc"
---

### 1. 這課在做什麼

ROP 雖能重用現有程式碼，但若二進制連 `system` 的 PLT 都沒有，或 `system` 位址無法直接用，就需要退一級利用程式已載入的 C 函式庫（libc）。ret2libc（return-to-libc）的觀念是：不跳到二進制本身的程式碼，而是跳到 libc 內已載入的函式，最典型是 `system("/bin/sh")`，或 `execve("/bin/sh", 0, 0)`。

這課講為什麼 ret2libc 需要兩個資訊：libc 基址與目標函式在 libc 中的偏移。若沒有資訊洩漏，libc 基址因 ASLR 而隨機，無法直接算出 `system` 位址；因此第一步通常是透過 GOT 入口、格式化字串或其他漏洞洩漏一個 libc 函式（如 `puts`）的實際位址，再用該位址減去該函式在 libc 中的已知偏移，求出 libc 基址，進而算出 `system` 與 `/bin/sh` 位址。

實作需同一版本的 libc 檔案（可從題目環境取得，或根據洩漏位址反查版本）。ret2libc 不需要二進制內有 `system`，只需要 libc 載入。不放挑戰密碼，實作以練習二進制為主。

### 2. 常見卡點

- 洩漏出的位址是該 libc 實際執行時的位址，減去該版本 libc 中 `puts` 的偏移，得到 libc 載入基址；用錯版本 libc 會算出錯誤的 `system` 位址。
- 64 位元 `system` 呼叫需先 `pop rdi; binsh_addr; ret`，再跳 `system`，別漏參數。
- 若只能發一次輸入，無法兩階段，可考慮一次 payload 做完全部，或尋找 one-gadget（進階主題）。
- `/bin/sh` 字串位址需用 `next(libc.search(b'/bin/sh'))` 找，並非每個 libc 版本都有相同偏移。

### 3. 實作步驟

1. 偵察：確認二進制動態連結 libc、NX 開啟、PIE 可能開啟；用 `ldd chall` 看連結的 libc 版本。
2. 找溢位偏移與可洩漏管道：找到能把某個 GOT 入口（如 `puts@GOT`）印出來的輸入點，或搭配 PLT 呼叫 `puts(puts_got)` 洩漏位址。
3. 第一階段 payload：蓋回傳位址為 `puts@plt`，參數為 `puts@got`，回傳後跳回 `main` 以便再發第二階段（reentrant）。
4. 洩漏 `puts` 實際位址：程式印出 4/8 個位元組，組成 `puts_libc_addr`。
5. 確認 libc 版本：用洩漏的 `puts` 位址搜尋對應 libc（或題目附贈 libc），找出 `system`、`/bin/sh` 與 `puts` 在 libc 中的偏移。
6. 計算：`libc_base = puts_libc_addr - puts_offset`；`system_addr = libc_base + system_offset`；`binsh_addr = libc_base + binsh_offset`。
7. 第二階段 payload：ROP chain `padding + [ret 對齊] + pop rdi; ret + binsh_addr + system_addr`（32 位元相應調整），送出後取得 shell。
8. 若只能發一次輸入（無 reentrant），需一次 payload 同時完成洩漏與利用，或使用 one-gadget，留到進階課。

### 4. 作業清單

1. 準備一個動態連結 libc、無 system PLT 的練習二進制，找出可洩漏 GOT 入口的漏洞點。
2. 撰寫第一階段 payload，洩漏 `puts` 實際記憶體位址。
3. 用洩漏位址反推 libc 基址，並計算 `system` 與 `/bin/sh` 位址。
4. 撰寫第二階段 ROP chain，呼叫 `system("/bin/sh")` 並取得 shell。
5. 更換另一個版本的 libc 重複上述過程，記錄偏移值如何隨版本變化。
6. 撰寫短文說明為什麼 ret2libc 必須先洩漏資訊，以及 ASLR 在此機制中的角色。

### 5. 分級提示

提示一：ret2libc 不需要二進制內有 `system`，只需要 libc 載入且你知道 `system` 在 libc 裡的相對偏移。
提示二：洩漏出的位址是該 libc 實際執行時的位址，減去該版本 libc 中 `puts` 的偏移，得到 libc 載入基址。
提示三：若只能發一次輸入，無法兩階段，可考慮一次 payload 做完全部，或尋找 one-gadget（進階主題）。

<details><summary>參考作答（摺疊）</summary>

1. 洩漏管道常見做法：`puts@plt(puts@got)`，讓程式把 `puts` 在記憶體裡的真實位址印到 stdout。
2. 計算公式：`libc_base = leak_puts - libc.symbols['puts']`；`system = libc_base + libc.symbols['system']`；`binsh = libc_base + next(libc.search(b'/bin/sh'))`。
3. pwntools 可用 `ELF('./libc.so.6')` 載入 libc，直接用 `.symbols` 取偏移，不用手算十六進位。
4. 第二階段 payload 與 P102 類似，差在目標位址來自 libc 計算而非二進制本身。
5. 不同 libc 版本，`system` 與 `/bin/sh` 偏移通常不同，必須用對應版本。
6. ASLR 讓 libc 每次載入位址不同，正因為如此，不洩漏就無法直接算出 `system` 位址。
</details>

### 完成前檢查清單

- 能洩漏至少一個 libc 函式的實際記憶體位址
- 正確反推 libc 基址並算出 `system` 與 `/bin/sh`
- 兩階段 payload 分別能洩漏與取得 shell
- 理解 libc 版本對偏移值的影響

### 6. 補充概念與防禦思考

ret2libc 的防禦核心在於「讓攻擊者難以取得 libc 基址與目標函式位址」。ASLR 隨機化 libc 載入位址、Full RELRO 限制 GOT 寫入、seccomp 過濾 `system`/`execve`，都是提高利用門檻的手段。若攻擊者無法洩漏任何 libc 函式位址，ret2libc 通常無法直接進行。

另一個防禦面向是縮小可利用的 libc 界面：不需要的函式不要連結，不需要的 syscall 經 seccomp 封鎖，並使用較新的 libc（部分 one-gadget 與 util 函式在新版中已被移除或加強檢查）。這與中階課程「先偵察保護」的習慣相呼應——知道目標用哪個 libc 版本，才能判斷 ret2libc 是否可行。

本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 7. pwntools 實作範例框架

以下是以 pwntools 撰寫 ret2libc 兩階段 exploit 的骨架（以本地練習程式為例）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
libc = ELF('./libc.so.6')
io = process('./chall')
# 第一階段：洩漏 puts
payload1 = flat({offset: puts_plt, main, puts_got})
io.sendline(payload1)
leak = u64(io.recvline().strip().ljust(8, b'\x00'))
libc.address = leak - libc.symbols['puts']
system = libc.symbols['system']
binsh = next(libc.search(b'/bin/sh'))
# 第二階段：system("/bin/sh")
payload2 = flat({offset: ret, pop_rdi, binsh, system})
io.sendline(payload2)
io.interactive()
```

實作時請依本課的漏洞類型替換 offset 與位址，並確認 libc 版本與本地一致。務必先在本地驗證再送遠端。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[← 上一課：P102 ROP 進階](lesson2.html) | [→ 下一課：P104 格式化字串](lesson4.html) | 
### 8. 與前後課的聯繫與學習建議

本課教你退一級利用 libc 已載入的函式，解決「二進制內沒有 system / system 位址無法直接用」的問題。ret2libc 需要先洩漏 libc 函式位址，這正好可用 P104 格式化字串或 P105 GOT 相關管道；洩漏後的利用則大量複用 P102 的 ROP chain 組裝。後續 P109 shellcode 與 P112 綜合題也會碰到需要先算出 libc 基址的情況。建議準備好對應版本的 libc 檔案，並用 pwntools 的 ELF('.symbols') 取偏移，避免手算錯誤。

[回中階目錄](../pwn-r1.html)
