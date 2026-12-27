---
layout: page
title: "P201：堆利用深入"
---

### 1. 這課在做什麼

堆（Heap）是程式執行期動態申請與釋放記憶體的區域，與堆疊不同，堆上的記憶體生命週期由程式碼中的 malloc/free（或 new/delete）控制，不受函式呼叫嚴格限制。進階 Pwn 將堆列為獨立主題，是因為堆上的元數據（chunk 大小、前後指標）儲存在使用者可控制的記憶體附近，攻擊者若能透過溢位、使用後釋放（UAF）或重複釋放（Double Free）修改這些元數據，就能達到任意位址讀寫甚至執行 shellcode。

這課講「為什麼」堆可被利用：glibc 的 ptmalloc 實作中，每個 chunk 都帶有大小欄位與前後塊指針（fd/bk），free 時會將 chunk 放入對應的 bin（fastbin、unsorted bin、smallbin、largebin），並嘗試與相鄰的空閒 chunk 合併（coalescing）。unlink 宏在從雙向鏈結串列移除 chunk 時，會執行 `FD->bk = BK` 與 `BK->fd = FD` 這兩次寫入，若 fd/bk 被攻擊者偽造，就能寫入任意值到任意位址。這就是堆利用的核心原則。

實作環境建議：64 位元 ELF、glibc 2.23–2.27 較容易觀察、關閉 ASLR 先練手、開啟 NX。工具用 pwntools 與 GDB/GEF，搭配 `heap` 命令觀察 chunk。本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- chunk 大小欄位最低 3 位元為旗標（PREV_INUSE、IS_MMAPED、NON_MAIN_ARENA），修改大小時必須保留這些旗標，否則下次 malloc/free 會中止。
- off-by-one 僅能多寫一個位元組，通常用於修改下一個 chunk 的 PREV_INUSE 旗標，使 free 時誤以為前塊空閒而嘗試向前合併。
- unsorted bin 的 fd/bk 指向 main_arena，洩漏其中一個值可算出 libc 基址，這是許多堆攻擊的第一步。
- double free 會將同一個 chunk 放入 fastbin 兩次，連續兩次 malloc 可取得相同位址，進而實現任意寫（需搭配 fastbin dup 或 tcache dup，視 glibc 版本）。
- House of Spirit 需偽造一個符合 fastbin 大小限制的 chunk 並 free，之後 malloc 就會回傳偽造位址。

### 3. 實作步驟

1. 編譯練習程式：`gcc -no-pie -o heap_heap heap_heap.c`，程式中含可透過輸入溢位的緩衝區與 free 邏輯。
2. 偵察保護：`checksec --file=heap_heap` 確認 NX、PIE、RELRO，`file heap_heap` 確認位元。
3. 在 GDB 下執行並下斷點於 malloc/free，用 `heap chunks` 或 `heap bins` 觀察 chunk 配置與 bin 狀態。
4. 找出可溢位的緩衝區與其對應 chunk 大小，計算溢位能覆寫到哪個欄位（通常是下一個 chunk 的 size 與 fd/bk）。
5. 製造 off-by-one：讓前一個 chunk 被 free 時，因 PREV_INUSE 被清除而與前塊合併，進而操控 unsorted bin 指標。
6. 洩漏 libc：釋放一個較大的 chunk 進入 unsorted bin，再讀取該 chunk 的 fd/bk，取得 main_arena 位址並算出 libc 基址。
7. 構造 unlink 攻擊：偽造 fd 與 bk 指向攻擊者控制的位址，觸發 free 時 `FD->bk = BK` 寫入任意值（例如覆寫 GOT 中 free 為 system 地址，或覆寫 `__free_hook`）。
8. 在本地驗證控制流是否如預期跳轉，確認無誤後再送至遠端練習環境。

### 4. 作業清單

1. 撰寫一個含 off-by-one 溢位的 C 程式，找出能覆寫到下一個 chunk size 欄位的輸入長度。
2. 在 GDB 中觀察 chunk 被 free 後進入哪個 bin，並記錄 fd/bk 指向何處。
3. 洩漏 unsorted bin 的 libc 位址，計算 libc 基址並印出 system 的位址。
4. 構造 unlink 攻擊，將 GOT 中的某個函式指標覆寫為攻擊者選定的位址。
5. 改用 `__free_hook` 作為攻擊目標，將其覆寫為 system 並觸發 free("/bin/sh")。
6. 撰寫短文（不超過 200 字）說明為什麼 chunk 大小欄位的旗標位不能隨意修改。
7. 用 pwntools 將上述步驟整合成一個自動化腳本，在本地練習程式上驗證。

### 5. 分級提示

提示一：chunk 的大小欄位最低位元是 PREV_INUSE，標記前一個 chunk 是否正在使用；修改大小時須保留此旗標。
提示二：off-by-one 多寫一個位元組通常只夠改下一個 chunk 的 size 最低位元組，清除 PREV_INUSE 即可觸發向前合併。
提示三：unsorted bin 的第一個 chunk 的 fd/bk 指向 main_arena + 偏移，洩漏後可算出 libc 基址。
提示四：unlink 會執行兩次寫入，若 fd/bk 被偽造，可將任意值寫到任意位址（受限於位址必須可寫）。

<details><summary>參考作答（摺疊）</summary>

1. 以 `char buf[64]` 溢位一位元組即可蓋到下一個 chunk 的 size 欄位最低位元，將 0x??1 改為 0x??0 清除 PREV_INUSE。
2. free 後若 chunk 進入 fastbin，fd 指向下一個 fastbin chunk 或 NULL；進入 unsorted bin 則 fd/bk 指向 main_arena。
3. 讀取 unsorted bin chunk 的 fd 值，減去 main_arena 對應偏移（例如 64 位元 libc-2.27 為 0x3ebca0），即得 libc 基址。
4. 偽造一個 chunk 使其 fd = target-0x18，bk = shellcode或system地址，觸發 unlink 後 `*(target) = system_addr`。
5. `__free_hook` 是 free 內部會呼叫的函式指標，將其覆寫為 system，再 free 一個內容為 "/bin/sh" 的 chunk 即觸發 system("/bin/sh")。
6. 旗標位被亂改會導致 glibc 誤判 chunk 狀態，在後續 malloc/free 時呼叫 abort 中止程式。
7. pwntools 腳本依序：process/remote、發送溢位輸入、讀取 leak、計算基址、組裝 payload、再次發送、interactive。
</details>

### 完成前檢查清單

- 能在 GDB 中說明 chunk 進入 fastbin 與 unsorted bin 的差異
- 能洩漏 libc 基址並計算 system 位址
- 能構造 unlink 攻擊達成單次任意寫
- 理解 `__free_hook` 與 GOT 覆寫的適用情境不同

### 6. 補充概念與防禦思考

堆利用的難點在於 glibc 版本差異極大：glibc 2.23 以前尚有較多可利用的 unlink 路徑，2.26 後加入了 fastbin 合併檢查與 tcache，2.29 後更加強了 safe-linking 與 chunk 完整性檢查。因此同一套 exploit 在不同 glibc 版本常會失敗，實戰中必須先確認目標 glibc 版本（透過 leak 或版本特定行為）。

防禦方面，現代 glibc 已加入許多檢查：fastbin 大小檢查、double free 偵測、tcache key 與 safe-linking（fd 指標經過位移與 XOR 混淆）、chunk 尾部雜湊（glibc 2.29+）。編譯時可啟用 `_FORTIFY_SOURCE` 與 AddressSanitizer，執行期則可用 seccomp 限制系統呼叫。但單靠防禦機制不足，開發人員仍應避免將使用者輸入直接當作索引或長度傳給 memcpy，並務必檢查 free 後是否仍有 dangling pointer。

### 7. pwntools 實作範例框架

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./heap_heap')
# io = remote(host, port)
# 第一階段：觸發 off-by-one 溢位，清除下一個 chunk PREV_INUSE
payload = b"A"*64 + p64(0) + p64(0x91)  # 視實際偏移調整
io.sendline(payload)
# 第二階段：釋放 chunk 進入 unsorted bin，讀取 leak 計算 libc 基址
leak = u64(io.recv(6).ljust(8, b"\x00"))
libc_base = leak - 0x3ebca0  # 偏移需依目標 glibc 調整
system = libc_base + 0x4f440
# 第三階段：構造 unlink 或 __free_hook 攻擊 payload
io.sendline(payload2)
io.interactive()
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際偏移與 libc 符號需依練習二進制重新確認。

---

[→ 下一課：P202 tcache攻擊](lesson2.html) | 
### 8. 與前後課的聯繫與學習建議

本課是堆利用的基礎，講解 chunk、bin 與 unlink 的核心原理。後續 P202 tcache 攻擊會在此基礎上介紹 glibc 2.26+ 的 tcache 結構及其攻擊面；P203 FSOP 則會教你如何透過 stdin/stdout 的 FILE 結構劫持控制流。建議先徹底掌握本課的 chunk 結構、off-by-one 與 unlink 寫任意位址，再進入後續課程，否則較複雜的堆利用鏈會難以除錯。實作時務必先在本地驗證，確認每個步驟的堆狀態符合預期。

[回中階目錄](../pwn-r1.html)
