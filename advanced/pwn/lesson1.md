---
layout: page
title: "P101：堆疊溢位進階與 canary"
---

### 1. 這課在做什麼

基礎 Pwn 已經教過沒有保護的簡單堆疊溢位：蓋過回傳位址，跳到 shellcode 或 win 函式。真實比賽與二進制幾乎都會開啟保護，最常見的是 Stack Canary（保全值）。Canary 是編譯器在局部變數與回傳位址之間塞入的隨機值，函式返回前檢查它有沒被改動；若被覆寫，程式會呼叫 `__stack_chk_fail` 直接中止，攻擊者無法直接蓋回傳位址。

這課講為什麼 canary 能擋單純覆寫，以及繞過它的兩條常見路徑：第一條是洩漏 canary 後原樣寫回，讓檢查通過再控制流；第二條是完全不碰 canary，只改較淺層的目標（例如函式指標、區域變數做邏輯繞過）。重點在於「先偵察保護，再決定攻擊面」，而非盲目覆蓋整個堆疊。

Canary 的限制也很重要：它只防護「回傳位址被覆寫」，若攻擊目標在 canary 上方，或根本不觸碰回傳位址，檢查機制不會觸發。這就是為什麼 P105 GOT 覆寫、P107 UAF 等技術在開 canary 的程式上仍可行。

實作環境建議：32 位元或 64 位元 ELF、關閉 ASLR 先練手、開啟 NX 與 canary。工具用 pwntools 與 GDB/GEF。這課不放任何比賽 flag 或挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- canary 是隨機的，每次執行不同，不能硬編碼，必須先從程式某處洩漏出來。
- payload 長度要精確，多寫一個位元組就可能改掉 canary 的最低位元組，導致 `__stack_chk_fail` 觸發。
- 洩漏管道若被堵，切勿強行蓋 canary，應轉向不碰 canary 的較淺目標。
- 64 位元下記得保存的 rbp 也佔 8 位元組，漏掉會導致回傳位址偏移錯誤。

### 3. 實作步驟

1. 偵察保護：`checksec --file=chall` 確認 Canary、NX、PIE、ASLR 狀態；`file chall` 看位元與連線方式。
2. 找溢位偏移：用 cyclic 產生模式輸入，崩潰時用 `cyclic -l <eip/rip>` 找到蓋到 canary 與回傳位址需要多少位元組。
3. 洩漏 canary：若程式有格式化字串、讀取越界或錯誤訊息回傳，將 canary 值印出；canary 位於緩衝區之後、回傳位址之前。
4. 組裝 payload：`padding 到 canary + canary 原值 + 保存的 rbp（可用 junk 填滿）+ 回傳位址`。覆寫 canary 時必須一模一樣，否則 `__stack_chk_fail` 觸發。
5. 若無法洩漏 canary，改攻擊較淺目標：例如只蓋過緩衝區與 canary 之區域的函式指標，或改動區域變數讓程式進入後門分支，完全不碰 canary 與回傳位址。
6. 在 GDB 下單步執行，確認 canary 檢查通過、控制流確實跳到預期位置，再送至遠端或本地程式驗證。
7. 若開啟 NX，不能直接跳 shellcode，改跳現有程式碼（ROP）或 ret2libc，留到後續課程深入。

### 4. 作業清單

1. 編譯一個帶 canary 的易受攻擊程式：`gcc -fstack-protector-strong -no-pie -o vuln vuln.c`，找出 canary 與回傳位址的偏移。
2. 撰寫 pwntools 腳本，洩漏 canary 並組裝 payload 讓程式印出「成功」字串而不崩潰。
3. 改成不洩漏 canary 的版本，只覆寫緩衝區後方的函式指標，觸發後門功能。
4. 開啟 PIE 再重複步驟 2，記錄位址隨機化對 payload 的影響與因應方式。
5. 用 `objdump -d` 找 `__stack_chk_fail` 的呼叫點，確認 canary 被改動時程式確實中止於該處。
6. 撰寫一份短文（不超過 200 字）說明 canary 為什麼無法防禦「不覆寫 canary」的攻擊。

### 5. 分級提示

提示一：canary 是隨機的，每次執行不同，不能硬編碼；必須先從程式某處洩漏出來，再原樣寫回。
提示二：payload 長度要精確，多寫一個位元組就可能改掉 canary 的最低位元組，導致檢查失敗。
提示三：若洩漏管道被堵，思考「可以不碰 canary，只改攻擊目標」：函式指標、全域變數或區域變數都可作為繞過點。

<details><summary>參考作答（摺疊）</summary>

1. 偏移範例：64 位元 `char buf[64]`，canary 在 `rbp-0x10` 附近，回傳位址在 `rbp+0x0`；cyclic 找到 canary 起始偏移後再推回傳位址。
2. payload 結構：`b"A"*64 + p64(canary) + b"B"*8 + p64(target)`，其中 target 是後門或 win 函式位址。
3. 不洩漏版本：只寫 `b"A"*64 + p64(function_ptr_target)`，可覆寫緩衝區後方儲存的函式指標，不動 canary。
4. PIE 下所有程式碼位址隨機化，需先洩漏一個程式碼位址計算基址，再算出目標相對偏移。
5. `__stack_chk_fail` 會比較 canary 與預期值，不相等則呼叫 abort，程式中止。
6. canary 只保護「回傳位址被覆寫」的情況，若攻擊目標在 canary 上方或完全不觸及回傳位址，檢查機制不會觸發。
</details>

### 完成前檢查清單

- 確認 checksec 顯示 Canary 已開啟
- 能精確說出 canary 與回傳位址的偏移
- payload 送出後程式不崩潰、進入預期分支
- 理解 canary 無法防禦不覆寫 canary 的攻擊


### 6. 補充概念與防禦思考

canary 的核心假設是「攻擊者無法預測隨機值」，這依賴編譯器與 C 語言庫的正確實作，以及作業系統提供足夠的隨機性來源（如 /dev/urandom）。若 canary 本身被洩漏（透過格式化字串、堆疊讀越位等），保護形同虛設，這也是 P104 格式化字串常與 canary 一起出現的原因。

從防禦角度看，canary 只能擋「蓋過 canary 再蓋回傳位址」的單次溢位，對「只改區域變數」、「只改函式指標」、「只改 GOT」等較淺層的控制流劫持無效。現代防禦會把 canary 與 NX、RELRO、PIE 結合使用，單靠一項保護不足以防禦完整的 Pwn 攻擊鏈。

實戰中，遇到開 canary 的題目時，優先確認是否有洩漏管道；若沒有，再評估是否可不碰 canary 達成目標。這個決策順序本身就是中階 Pwn 的思考習慣。

可搭配的防禦檢查：啟用 `-fstack-protector-strong` 與 `-D_FORTIFY_SOURCE=2`，並在執行期開啟 ASLR 與 seccomp 限制不必要的系統呼叫，縮小攻擊面。

本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 7. pwntools 實作範例框架

以下是以 pwntools 撰寫的腳本骨架（以本地練習程式為例，遠端請改用 remote(host, port)）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./chall')
# 先偵察：io.sendline(cyclic(200)) 後查 core dump 找偏移
# io = process('./chall') 或 remote(host, port)
# payload = flat({offset: canary}, 'A'*8, p64(target))
io.sendline(payload)
io.interactive()
```

實作時請依本課的漏洞類型替換 payload 組裝邏輯：先用 cyclic 找偏移、再洩漏 canary、最後組裝 `padding + canary + junk + 回傳位址`。務必先在本地驗證再送遠端。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[→ 下一課：P102 ROP 進階](lesson2.html) | 
### 8. 與前後課的聯繫與學習建議

本課是中階 Pwn 的起點，解決「有 canary 怎麼繞過」的問題。後續課程會在此基礎上延伸：P102 ROP 進階教你在無 win 函式、NX 開啟時如何劫持控制流；P103 ret2libc 則教你利用 libc 載入的函式；P104 格式化字串與 P105 GOT 覆寫則提供洩漏 canary 與位址的管道。建議先徹底掌握本課的 canary 偏移與 payload 組裝，再進入後續課程，否則較複雜的利用鏈會難以除錯。實作時務必先在本地驗證，確認 canary 寫回正確後再嘗試遠端。

[回中階目錄](../pwn-r1.html)
