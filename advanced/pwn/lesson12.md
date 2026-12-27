---
layout: page
title: "P112：Pwn 賽題綜合"
---

### 1. 這課在做什麼

前面十一課各攻一點：canary、ROP、ret2libc、格式化字串、GOT 覆寫、堆漏洞、UAF、整數溢位、shellcode、沙箱、核心概念。真實比賽題目很少只考單一技術，通常是幾個漏洞鏈在一起：例如整數溢位造成堆溢位，再透過 UAF 洩漏 libc，搭配 ret2libc 取得 shell，最後還在 seccomp 沙箱內只能讀 flag。這課把完整流程從拿到題目到提交 flag 獨立成一課，練習「不看解答、獨自拆解中階 pwn 題」。

這課講為什麼綜合能力比單一技術更重要：偵察決定你能用什麼技術，保護（canary/NX/PIE/RELRO/seccomp/KASLR）決定哪些技術可用，漏洞鏈決定順序。重點在於五步流程：偵察、定位漏洞、建立原始碼/行為模型、撰寫 exploit、驗證與調適。

適合的題目來源（自己挑一題，不要挑已經看過解答的）：picoCTF Pwn Medium、CTFtime 近期中階 pwn 題、AIS3 / 醜鴨子校內賽 pwn 題，或練習環境中的綜合二進制。不放挑戰密碼，也不提供特定比賽題目的解答。

### 2. 常見卡點

- 保護決定可用技術，NX 開則不能直接跑 shellcode、Full RELRO 則 GOT 不可寫、seccomp 擋 `execve` 則不能彈 shell，先看 checksec 再決定路線。
- 若一次 payload 无法完成全部，改成兩階段：先洩漏位址計算基址、回到 main，再發第二階段 payload；若無法回 main，考慮一次性 payload 或 one-gadget。
- 遠端與本地環境可能 libc 版本不同，洩漏出的位址要用對應 libc 版本反推，否則算出的 system 位址會錯。
- 遠端 exploit 成功率不足時，可能是堆布局或時序問題，加入 `sleep` 或重複嘗試，並確認遠端 libc 與本地一致。

### 3. 實作步驟

1. 偵察：`checksec`、`file`、`strings`、`ldd`、`readelf -r`、`objdump -d`，記錄保護（Canary、NX、PIE、RELRO、seccomp）、位元、是否動態連結 libc、有沒有 win/后門函式、有沒有 `/bin/sh` 字串。
2. 找漏洞：從程式提供的操作（新增/編輯/刪除/顯示、輸入長度、格式化字串入口）找出可利用點，判斷是堆疊溢位、格式化字串、GOT 可寫、堆漏洞、UAF、整數溢位，或多個漏洞的組合。
3. 建立模型：用 Python/pwntools 建立與程式互動的腳本框架（start / add / edit / delete / show / interactive），先讓溝通管道穩定，再逐步加入 payload。
4. 分階段 exploit：若開 ASLR，第一階段洩漏位址（canary、libc、二進制基址），計算基址；第二階段組裝 ROP/ret2libc/GOT 覆寫/shellcode，達成控制流劫持；若有沙箱，最後以允許的 syscall 讀取資料。
5. 在本地除錯：用 GDB 與 `gdbscript` 自動下斷點，單步確認 canary 是否正確寫回、ROP chain 是否按預期跳轉、記憶體是否被按預期修改。
6. 送至遠端或實機驗證：處理網路連線、Timeout、輸入緩衝（`sendlineafter` 與 `recvuntil` 搭配）、可能的重試（部分漏洞利用成功率不是 100%）。
7. 撰寫短文記錄這題用了哪幾課的技術、卡在哪、怎麼解決，作為下次綜合題的參考。

### 4. 作業清單

1. 從來源挑一題沒看過解答的中階 pwn 題，只做偵察步，寫下格式、保護、strings 三個關鍵字串與題型猜測。
2. 定位漏洞點，說明是單一漏洞還是漏洞鏈，並標記每個漏洞對應前面哪一課的技術。
3. 撰寫 pwntools 腳本框架，能穩定與程式（本地或遠端）收發資料。
4. 完成 exploit：若有 ASLR 做兩階段（洩漏 + 利用），若有沙箱僅使用允許的 syscall 讀出資料。
5. 在 GDB 下驗證關鍵步驟（canary 寫回、ROP 跳轉、GOT 覆寫生效等），並紀錄斷點與觀察值。
6. 遠端送 exploit 並確認能讀取目標資料或取得 shell；若成功率不足，調整 payload 與時序後重試。
7. 撰寫一份短文（不超過 300 字）回顧這題綜合了哪些技術與心得，不包含 flag 或挑戰密碼。

### 5. 分級提示

提示一：保護決定可用技術，NX 開則不能直接跑 shellcode、Full RELRO 則 GOT 不可寫、seccomp 擋 `execve` 則不能彈 shell，先看 checksec 再決定路線。
提示二：若一次 payload 无法完成全部，改成兩階段：先洩漏位址計算基址、回到 main，再發第二階段 payload；若無法回 main，考慮一次性 payload 或 one-gadget。
提示三：遠端與本地環境可能 libc 版本不同，洩漏出的位址要用對應 libc 版本反推，否則算出的 system 位址會錯。

<details><summary>參考作答（摺疊）</summary>

1. 偵察記錄範例：ELF 64-bit、Canary 開、NX 開、PIE 開、Partial RELRO、strings 有 "Welcome" 與一個看似 flag 格式的提示，猜測是堆疊溢位搭配 ret2libc。
2. 漏洞鏈範例：整數溢位導致 `malloc` 太小 → 堆溢位覆寫下一個 chunk 函式指標 → 洩漏 libc → ret2libc 呼叫 system；每個環節分別對應 P108/P106/P103。
3. 腳本框架：用 `process('./chall')` 或 `remote(host, port)`，包裝 `add/edit/delete/show` 函式，統一用 `sendlineafter` 與 `recvuntil`。
4. 兩階段 payload：第一階段 `puts@plt(puts@got)` 洩漏位址並回 `main`；第二階段算出 `system` 與 `/bin/sh` 後發 ROP chain。
5. GDB 驗證：在 `main` 回傳前下斷點，檢查 stack 上 canary 是否未變；在 `system` 處下斷點，檢查 `rdi` 是否指向 `/bin/sh`。
6. 遠端成功率：若 exploit 偶爾失敗，可能是堆布局或時序問題，加入 `sleep` 或重複嘗試，並確認遠端 libc 與本地一致。
7. 短文回顧應回答：這題考了哪幾課技術、最難的步驟是什麼、下次遇到類似題要從哪裡開始。
</details>

### 完成前檢查清單

- 題目是自己挑的、沒先看過解答
- 偵察完整並記錄所有保護與關鍵資訊
- 成功寫出 exploit 並在本地驗證
- 遠端送出並能讀取目標資料（或取得 shell）
- 撰寫不含 flag/密碼的短文回顧

### 6. 補充概念與防禦思考

從防禦者角度看，中階 Pwn 題目組合了多種漏洞與保護，說明單靠一項防禦（如僅開 canary 或僅開 NX）不足以防禦完整攻擊鏈。縱深防禦（NX + RELRO + PIE + canary + seccomp + ASLR）才能大幅提高利用門檻；對開發者而言，避免 `printf(input)`、檢查整數運算後再配置記憶體、釋放後置 NULL、強制 Full RELRO，都是降低被利用風險的基本做法。

中階課程的目標是讓學習者從「懂單一技術」進階到「獨自拆解綜合題目」，這與實際比賽與滲透測試的需求更貼近。完成這 12 課後，建議轉向進階 P2xx（堆漏洞全套、核心 pwn、瀏覽器 JIT 漏洞概念）繼續深化。

本課不放挑戰密碼，也不提供特定比賽題目的解答。

### 7. pwntools 實作範例框架

以下是以 pwntools 撰寫綜合 exploit 的骨架（以本地練習程式為例，遠端請改用 remote(host, port)）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./chall')
# 第一階段洩漏位址（可選），第二階段組裝 ROP/ret2libc/GOT/shellcode
payload1 = flat({leak_offset: leak_plt, main, leak_got})
io.sendline(payload1)
leak = u64(io.recvline().strip().ljust(8, b'\x00'))
payload2 = flat({offset: ret, pop_rdi, binsh, system})
io.sendline(payload2)
io.interactive()
```

實作時請依本課的漏洞類型替換：偵察保護、定位漏洞鏈、分階段 exploit、本地 GDB 驗證、再送遠端。務必先在本地驗證再送遠端。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[← 上一課：P111 核心漏洞概念](lesson11.html) | [回中階目錄](../pwn-r1.html)
