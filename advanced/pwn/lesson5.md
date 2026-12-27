---
layout: page
title: "P105：GOT 覆寫"
---

### 1. 這課在做什麼

GOT（全域偏移表）是動態連結二進制用來把函式名稱（如 `printf`、`exit`）對應到 libc 中實際位址的表格，儲存在可寫的 `.got.plt` 段。程式首次呼叫某個庫函式時，動態連結器會把真實位址填入 GOT，之後直接查表跳轉。如果攻擊者能透過某個漏洞（格式化字串 `%n`、堆疊溢位、堆溢位）寫入 GOT 項目，就能把原本要呼叫的函式改成別的位址，例如把 `exit@GOT` 改成 `system` 或後門函式，達成控制流劫持。

這課講為什麼 GOT 覆寫比直接蓋回傳位址更隱蔽且常更可靠：不需要精確控制堆疊對齊，也不一定需要 canary 洩漏（若寫入管道已經能控制），而且程式在覆寫後仍會繼續執行到呼叫該函式的那一行，天然提供「第二次機會」。重點在於選擇適當的被覆寫函式（程式之後一定會再呼叫的，如 `exit`、`printf`、`puts`）、計算 GOT 絕對位址（若開 PIE 需先洩漏基址）、以及寫入的值要是可執行的函式位址（二進制內或 libc 內）。

不放挑戰密碼，實作以練習二進制為主。

### 2. 常見卡點

- GOT 覆寫的前提是 GOT 可寫（Partial RELRO 或無 RELRO），Full RELRO 下 GOT 為唯讀無法直接修改。
- 被覆寫的函式必須在 payload 送出之後仍會被程式呼叫，常見選 `exit`，因幾乎每個程式結束都會呼叫。
- PIE 下 GOT 位址也是隨機化的，必須先洩漏二進制或 libc 位址，算出基址後再求 GOT 絕對位址。
- 覆寫為 `system` 時，需確保呼叫時的參數寄存器（如 `rdi`）已指向 `"/bin/sh"`，或用 ROP 小 gadget 先設定參數再跳 system。

### 3. 實作步驟

1. 偵察：`checksec` 看 PIE、canary、NX、`RELRO`（Full RELRO 會把 GOT 設為唯讀，此法較難；Partial RELRO 則 GOT 可寫）；`objdump -d` 或 `readelf -r` 找可覆寫的 GOT 項目與對應 PLT。
2. 選擇目標函式：挑一個程式在漏洞觸發後一定會再呼叫的函式，常見 `exit`（程式結束前呼叫）、`printf`、`puts`。避免選只會被呼叫一次且已經過的函式。
3. 取得 GOT 位址：`readelf -r chall | grep <func>` 或 `objdump -R chall | grep <func>`，得出 `.got.plt` 中該項目的虛擬位址；PIE 下需先洩漏基址再加偏移。
4. 取得寫入值：若寫入二進制內的後門/win 函式，用其位址；若寫入 libc 內的 `system`，需先透過 ret2libc 流程（P103）算出 libc 基址與 `system` 位址。
5. 建立寫入管道：搭配 P104 格式化字串 `%hhn`，或搭配 P101/P106 的溢位寫入，將目標位址與寫入值組裝成 payload。
6. 觸發與驗證：程式再次呼叫被覆寫函式時，CPU 會跳轉到寫入的新位址；在 GDB 下確認控制流確實改變，再確認最終效果（印出訊息、呼叫 system 等）。
7. 若開啟 Full RELRO，GOT 唯讀，此方法失效，需轉向覆寫 `.fini_array`、函式指標或退回 ROP/ret2libc，留到進階課。

### 4. 作業清單

1. 用 `readelf -r` 找出練習二進制中 `exit@GOT` 與 `printf@GOT` 的位址。
2. 撰寫一個能寫入任意記憶體的漏洞利用（格式化字串或溢位），將 `exit@GOT` 覆寫為後門函式位址。
3. 確認程式在呼叫 `exit` 時確實跳到後門函式，而非正常結束。
4. 改成覆寫為 libc 內的 `system`，並安排參數（如 `rdi` 指向 `"/bin/sh"`），取得 shell。
5. 開啟 PIE 後重複步驟 2～4，先洩漏位址計算 GOT 絕對位址與 system 位址。
6. 撰寫短文比較 GOT 覆寫與直接蓋回傳位址的優缺點，以及 Full RELRO 為什麼會擋住此法。

### 5. 分級提示

提示一：GOT 覆寫的前提是 GOT 可寫（Partial RELRO 或無 RELRO），Full RELRO 下 GOT 為唯讀無法直接修改。
提示二：被覆寫的函式必須在 payload 送出之後仍會被程式呼叫，常見選 `exit`，因幾乎每個程式結束都會呼叫。
提示三：PIE 下 GOT 位址也是隨機化的，必須先洩漏二進制或 libc 位址，算出基址後再求 GOT 絕對位址。

<details><summary>參考作答（摺疊）</summary>

1. `readelf -r chall | grep exit` 可看到 R_386_JMP_SLOT 或 R_X86_64_JMP_SLOT 重定位項目，對應 GOT 位址。
2. 覆寫 `exit@GOT` 為後門：程式跑完 main 呼叫 `exit(0)` 時，會跳到後門函式而非結束程式。
3. 覆寫為 `system` 時，需確保呼叫時的參數寄存器（如 `rdi`）已指向 `"/bin/sh"`，或用 ROP 小 gadget 先設定參數再跳 system。
4. PIE 下：先 `%p` 洩漏某 `.text` 位址得基址，GOT 位址 = 基址 + `.got.plt` 段偏移；system 位址 = libc 基址 + system 偏移。
5. 優缺點：GOT 覆寫不需要精確堆疊對齊、可複利用同一漏洞多次，但需 GOT 可寫且目標函式會再被呼叫。
6. Full RELRO 在程式載入後就把 GOT 設為唯讀，任何對 GOT 的寫入會導致段錯誤（segfault）。
</details>

### 完成前檢查清單

- 能用 readelf/objdump 找出特定函式的 GOT 位址
- 成功將 GOT 項目覆寫為另一個函式位址
- 確認程式在呼叫該函式時跳轉到新位址
- 理解 Full RELRO 會阻止 GOT 覆寫

### 6. 補充概念與防禦思考

GOT 覆寫的防禦關鍵是 Full RELRO（`-Wl,-z,relro,-z,now`），它讓程式載入時即解析所有函式並把 GOT 設為唯讀，任何寫入 GOT 都會導致段錯誤。Partial RELRO 則只保留部分唯讀，GOT 仍可寫，因此編譯時應強制 Full RELRO。

補充防禦包括控制流完整性（CFI）限制間接呼叫目標，以及 seccomp 封鎖 `execve` 等危險系統呼叫，即使 GOT 被竄改也難以執行 shell。中階課程著重在「找出可寫 GOT 項目並選擇正確目標函式」，Full RELRO 之後的繞過技術留到進階課。

本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 7. pwntools 實作範例框架

以下是以 pwntools 撰寫 GOT 覆寫 exploit 的骨架（以本地練習程式為例）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./chall')
got_exit = elf.got['exit']
backdoor = elf.symbols['backdoor']
# payload 透過格式化字串 %hhn 或堆疊溢位寫入 got_exit = backdoor
payload = fmtstr_payload(offset, {got_exit: backdoor})
io.sendline(payload)
io.interactive()
```

實作時請依本課的漏洞類型替換：用 `readelf -r` 找 GOT 位址、選擇程式後續會呼叫的函式（如 exit）、確認 RELRO 不是 Full。務必先在本地驗證再送遠端。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[← 上一課：P104 格式化字串](lesson4.html) | [→ 下一課：P106 堆漏洞入門](lesson6.html) | 
### 8. 與前後課的聯繫與學習建議

本課教你透過覆寫 GOT 項目改變控制流，常與 P104 格式化字串配合作為寫入管道，也可搭配 P106 堆溢位或 P107 UAF 達成任意寫入。GOT 覆寫的前提是 GOT 可寫（非 Full RELRO），且被覆寫函式須在 payload 後仍會被呼叫。後續 P112 綜合題中，若開啟 Full RELRO 擋住 GOT 寫入，就需轉向 P102 ROP 或 P103 ret2libc。建議先用 `readelf -r` 熟練找出 GOT 位址，再選擇適當的目標函式。

[回中階目錄](../pwn-r1.html)
