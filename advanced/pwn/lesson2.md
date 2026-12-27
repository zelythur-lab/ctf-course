---
layout: page
title: "P102：ROP 進階"
---

### 1. 這課在做什麼

Ret2win（直接跳到 win 函式）是最簡單的控制流劫持，但現實比賽題目幾乎沒有 win，且常開啟 NX，使得在堆疊上執行 shellcode 失敗。ROP（Return-Oriented Programming）的核心觀念是：程式已經載入記憶體的現有程式碼片段（gadget，以 `ret` 結尾的短指令序列）本身就是合法指令，攻擊者只需串聯這些 gadget 的位址，就能在不插入新指令的情況下完成任意計算。

這課講為什麼 NX 不等於安全：CPU 只執行標記為可執行的頁面，而現有程式碼段（.text）就是可執行的，重用它不違反 NX。重點在於找 gadget、組裝 ROP chain、處理 64 位元的 calling convention（參數放在 rdi, rsi, rdx…）與 stack alignment（16 位元組對齊，否則某些函式會崩潰）。實作目標：不靠 win 函式，透過 ROP 呼叫 `system("/bin/sh")` 或等效操作。

ROP 的限制：每個 gadget 都必須以 `ret` 結尾，且中間不能有會破壞控制流的指令；找到的 gadget 必須都在可執行段內。若開啟 PIE，程式碼位址隨機化，需先洩漏位址計算基址，這部分與 P103/P104 配合。

不放挑戰密碼，實作以練習二進制為主。

### 2. 常見卡點

- 找不到可用的 `pop rdi; ret` 時，可找 `pop rsi; pop r15; ret` 等組合，或用 `ret` 做對齊填充。
- 64 位元系統呼叫或函式呼叫若崩潰，多半是 stack 沒 16 位元組對齊，在 chain 最前面插一個 `ret`。
- 32 位元與 64 位元的參數傳遞與 register 名稱不同，別混用。
- gadget 位址若含 `\x00`，在某些輸入管道（如 `scanf("%s")`）會被截斷，需換 gadget。

### 3. 實作步驟

1. 偵察：`checksec` 確認 NX 開啟、無 win 函式；`file` 看 32/64 位元與 PIE 狀態。
2. 找溢位偏移：同 P101，確認蓋到回傳位址需要多少位元組。
3. 找 gadget：用 `ROPgadget --binary chall` 或 `ropper -f chall --console` 找 `pop rdi; ret`、`pop rsi; pop r15; ret`、`ret`（用於對齊）與 `system` 的 PLT 位址。
4. 尋找 `/bin/sh` 字串：`strings -a -t x chall | grep /bin/sh`；若無，可透過 ROP 寫入或使用已有字串（如 `/bin/sh` 在 libc 中，留到 P103 ret2libc）。
5. 組裝 ROP chain：`padding + pop_rdi_ret + addr_of_binsh + system_plt`；64 位元若需要對齊，在開頭加一個 `ret` gadget 讓 stack 16 位元組對齊。
6. 在 GDB 下單步驗證：確認 `pop rdi` 正確載入參數、`call system` 實際執行、程式未在 gadget 間崩潰。
7. 送 payload 給本地程式或遠端，確認獲得 shell 或程式執行預期操作。

### 4. 作業清單

1. 撰寫一個沒有 win 函式、開啟 NX 的 32 位元程式，透過 ROP 呼叫 `system("/bin/sh")`。
2. 用 `ROPgadget` 列出該程式所有 `pop rdi; ret`（32 位元用 `pop eax; ret` 等）並標記位址。
3. 撰寫 pwntools 腳本，將 ROP chain 組裝後送入，驗證能取得 shell。
4. 改成 64 位元版本，處理 16 位元組 stack alignment，加入 `ret` 對齊 gadget。
5. 嘗試在沒有 `/bin/sh` 字串的二進制中，透過 ROP 呼叫 `execve`（需準備參數陣列，留到 P109 shellcode 與 P103 ret2libc 後再深入）。
6. 撰寫短文說明 ROP 為什麼能繞過 NX，以及 `ret` gadget 在 chain 中的兩種角色。

### 5. 分級提示

提示一：ROP chain 的每個元素都是一個位址，CPU 會從該位址開始執行直到碰到 `ret`，再彈出下一個位址繼續。
提示二：64 位元 Linux 的第一個參數放在 `rdi`，`system` 的原型是 `int system(const char *command)`，所以先 `pop rdi; <addr>; ret` 再跳 `system`。
提示三：若程式在 `system` 後崩溃，通常是 stack 沒 16 位元組對齊；在 chain 最前面插一個 `ret` gadget 即可修正。

<details><summary>參考作答（摺疊）</summary>

1. 32 位元範例：`padding + p32(pop_eax_ret) + p32(0xb) + p32(pop_ebx_ret) + p32(binsh_addr) + p32(system_plt)`，實際依找到的 gadget 調整。
2. `ROPgadget --binary chall` 輸出包含 gadget 位址與指令，直接複製位址放入腳本。
3. pwntools 用 `flat()` 組裝 chain，`io.sendline(payload)` 送入，再 `io.interactive()` 取得 shell。
4. 64 位元對齊：在 `pop rdi` 之前放一個 `ret` 位址，使 `call system` 時 rsp 是 16 的倍數。
5. 無 `/bin/sh` 時，先在可寫記憶體（如 .data 或 BSS）寫入字串，再傳址給 `execve`；詳細做法屬 P109/P103 範圍。
6. NX 只阻止在資料段執行新指令，.text 已經是可執行且合法指令，重用不違規；`ret` 既可當跳板也可當對齊填充。
</details>

### 完成前檢查清單

- 能從二進制中找出至少一個可用的 `pop <reg>; ret` gadget
- 組裝出完整 ROP chain 並成功呼叫 `system`
- 理解 64 位元參數傳遞與 stack 對齊需求
- 不依賴 win 函式即可完成控制流劫持

### 6. 補充概念與防禦思考

ROP 的本質是「重複使用既已存在的合法指令片段」，因此防禦的重點不在於刪除 gadget（幾乎不可能），而在於讓攻擊者難以組裝完整 chain。常見防禦包括 NX（阻止資料段執行）、PIE（讓 gadget 位址隨機化，需先洩漏）、CFI（控制流完整性，限制間接跳轉目標）與 Shadow Stack（保護回傳位址不被竄改）。

從攻擊面來看，ROP 需要兩個前提：一是能精確控制堆疊內容（通常靠溢位），二是知道 gadget 位址（PIE 關閉時較容易，PIE 開啟時需洩漏）。中階課程著重在第一個前提，PIE 洩漏與 CFI 繞過留到進階課。

防禦實務上，編譯時加入 `-fpie -pie` 與 `-fcf-protection`，執行期開啟 seccomp 限制 `execve` 等危險系統呼叫，可大幅提高 ROP 利用門檻。

本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 7. pwntools 實作範例框架

以下是以 pwntools 撰寫 ROP 的腳本骨架（以本地練習程式為例，遠端請改用 remote(host, port)）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./chall')
padding = b'A' * offset
rop = flat([
    ret_gadget,          # 16 位元組對齊
    pop_rdi_ret, binsh_addr,
    system_plt,
])
io.sendline(padding + rop)
io.interactive()
```

實作時請依本課的漏洞類型替換：用 `ROPgadget` 找 `pop rdi; ret` 與 `system@plt`，用 `strings` 找 `/bin/sh`，若程式崩潰則在 chain 最前面加一個 `ret` 對齊。務必先在本地驗證再送遠端。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[← 上一課：P101 堆疊溢位進階與 canary](lesson1.html) | [→ 下一課：P103 ret2libc](lesson3.html) | 
### 8. 與前後課的聯繫與學習建議

本課解決「無 win 函式、NX 開啟」時如何劫持控制流，是 P101 canary 繞過之後的自然延伸。ROP 需要兩個前提：能精確控制堆疊內容（來自 P101 的溢位偏移），以及知道 gadget 位址（PIE 開啟時需配合 P103/P104 洩漏位址）。後續 P103 ret2libc 與 P105 GOT 覆寫都會大量使用 ROP chain 組裝技巧。建議先在沒有 PIE 的程式上熟練找 gadget 與 stack 對齊，再挑戰開 PIE 的題目。

[回中階目錄](../pwn-r1.html)
