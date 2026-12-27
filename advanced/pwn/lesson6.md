---
layout: page
title: "P106：堆漏洞入門"
---

### 1. 這課在做什麼

堆（heap）是程式執行期動態配置記憶體的區域，透過 `malloc`、`calloc`、`realloc`、`free` 管理。與堆疊固定佈局不同，堆塊（chunk）由使用者大小決定、可先配置後釋放、順序不固定，因此產生了一類特定漏洞：堆緩衝區溢位（寫超過 chunk 邊界）、雙重釋放（double free）、使用後釋放（use-after-free，P107）、離界寫入（off-by-one）等。

這課講為什麼堆漏洞比堆疊漏洞更複雜：malloc 為每個 chunk 加上 header（前一個 chunk 大小、本身大小與標記位元），相鄰 chunk 透過這些 header 串成鏈表；當你溢出一個 chunk，會覆寫下一個 chunk 的 header，進而影響 `malloc`/`free` 的合併與重複利用邏輯（unlink、frontlink）。攻擊通常不直接蓋回傳位址，而是操控 chunk metadata 或 fd/bk 指標，讓 `malloc` 回傳一個攻擊者選定的記憶體位址（任意寫入/任意讀取）。

堆漏洞的目標通常不是直接取得 shell，而是達成「任意地址寫入」或「任意地址讀取」，再利用該能力改 GOT 或函式指標。這與 P101/P102 的控制流劫持是上下游關係。

不放挑戰密碼，實作以練習二進制為主，工具用 pwntools 與 GDB/GEF 的 heap 指令。

### 2. 常見卡點

- chunk header 儲存於使用者資料之前，溢出時會先蓋掉自己尾部的填補，再蓋下一個 chunk 的 header，順序很重要。
- tcache（較新 glibc）每個執行緒有自己的快取鏈，double free 會將相同位址放入 tcache 兩次，下次 malloc 就會連續回傳該位址。
- off-by-one 只改一個位元組，通常只能改 size 的最低位元組（PREV_INUSE 標記或大小低位元組），需配合特定 chunk 大小才能製造可利用的合併條件。
- 堆布局受先前分配與釋放順序影響，同一段程式在不同輸入下 chunk 位址可能不同，除錯時需用 GDB 觀察實際配置。

### 3. 實作步驟

1. 偵察：`checksec` 看保護；用 `objdump -d` 或原始碼找出程式提供哪些操作（新增、編輯、刪除、顯示）、每個操作對應的 chunk 大小是否固定或可控。
2. 理解 chunk 配置：在 GDB 下 `heap chunks`（GEF）觀察每個 malloc 回傳的位址、大小欄位、是否在 fastbin、tcache 或 unsorted bin。
3. 練習堆溢位：配置兩個相鄰 chunk，對第一個寫入超過其大小的資料，覆寫第二個 chunk 的 `prev_size` 與 `size` 欄位，觀察 `free(第二個)` 時是否觸發 unlink 或合併異常。
4. 練習 double free：對同一個指標連續 `free` 兩次，觀察 tcache/fastbin 如何將相同位址重複放入自由鏈，導致後續 `malloc` 回傳同一位址兩次（可達成任意寫入的雛型）。
5. 練習 off-by-one：寫入剛好多一個位元組覆蓋下一個 chunk size 的最低位元組，使 chunk 看起來更小或標記位元改變，影響後續配置與合併。
6. 任意寫入雛型：透過 double free 或堆溢位控制某個 chunk 的 `fd` 指標，讓下次 `malloc` 回傳攻擊者選定的位址（如 GOT 入口或函式指標），再寫入該位址。
7. 在 GDB 下單步追蹤 `malloc` 與 `free`，確認 chunk 鏈狀態與你預期的一致，再嘗試達成簡單效果（如修改全域變數、印出資訊）。

### 4. 作業清單

1. 撰寫一個最小的堆漏洞練習程式（提供 add/edit/delete/show），編譯後找出每個操作的 chunk 大小。
2. 在 GDB 下用 `heap chunks` 觀察三個連續 malloc 的 chunk 位址與大小欄位。
3. 達成一次堆緩衝區溢位，覆寫下一個 chunk 的 metadata，並觀察 free 時的異常行為。
4. 達成一次 double free，使兩次 malloc 回傳相同位址，並透過其中一個指標修改另一個指標所見內容。
5. 達成一次 off-by-one，只覆寫下一個 chunk size 的最低位元組，觀察後續配置變化。
6. 撰寫短文說明為什麼堆漏洞通常不直接蓋回傳位址，而改操控 chunk metadata 與自由鏈。

### 5. 分級提示

提示一：chunk header 儲存於使用者資料之前，溢出時會先蓋掉自己尾部的填補，再蓋下一個 chunk 的 header，順序很重要。
提示二：tcache（較新 glibc）每個執行緒有自己的快取鏈，double free 會將相同位址放入 tcache 兩次，下次 malloc 就會連續回傳該位址。
提示三：off-by-one 只改一個位元組，通常只能改 size 的最低位元組（PREV_INUSE 標記或大小低位元組），需配合特定 chunk 大小才能製造可利用的合併條件。

<details><summary>參考作答（摺疊）</summary>

1. 練習程式範例：提供選單：1. add(size, content), 2. edit(index, content), 3. delete(index), 4. show(index)。
2. `heap chunks` 會列出每個 chunk 的位址、大小、標記（Mmaped、Prev Inuse 等），與 tcache/fastbin 歸屬。
3. 堆溢位範例：chunk A 大小 0x20，寫入 0x30 個位元組，最後 0x10 個位元組會蓋到 chunk B 的 prev_size 與 size。
4. double free：`free(ptr); free(ptr);` 後 tcache 存兩個相同 ptr，接下來兩次 `malloc(size)` 都回傳 ptr，透過一個寫入會影響另一個。
5. off-by-one：若 chunk B size 原為 `0x21`（最低位元 1 表示前一個 chunk 在用），多寫一個 `\x00` 變成 `0x20`，malloc 會誤判前一個chunk已釋放，嘗試合併。
6. 堆漏洞目標通常是取得「任意地址寫入」或「任意地址讀取」，再利用該能力改 GOT 或函式指標，而非直接蓋回傳位址。
</details>

### 完成前檢查清單

- 能說明 chunk header 與使用者資料的配置關係
- 成功觀察並解釋一次堆溢位對下一個 chunk header 的影響
- 達成 double free 並讓兩次 malloc 回傳相同位址
- 理解為什麼堆攻擊側重操控 metadata 與自由鏈

### 6. 補充概念與防禦思考

堆漏洞的防禦側重於「讓 metadata 不易被竄改」與「縮短 dangling 指標的存活時間」。現代 glibc 的 tcache 每個桶只放單向鏈、double free 檢查更嚴格；編譯時可加入 `-D_FORTIFY_SOURCE=2` 與 AddressSanitizer 偵測越界寫入與 double free；執行期可用 seccomp 限制危險 syscall。

不過防禦不能只靠其中一項：tcache 被繞過的方法很多，ASan 多用於開發除錯而非上線服務。中階課程著重在「理解 chunk metadata 與自由鏈如何被操控」，具體堆利用技術（unlink、house of 系列、tcache poison）留到進階課程。

本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 7. pwntools 實作範例框架

以下是以 pwntools 撰寫堆漏洞 exploit 的骨架（以本地練習程式為例）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./chall')
# add(idx, size, content) / edit(idx, content) / delete(idx) / show(idx)
# double free：delete(0); delete(0); add(size, p64(target_addr))
io.sendline(payload)
io.interactive()
```

實作時請依本課的漏洞類型替換：用 `heap chunks` 觀察配置、達成 double free 讓兩次 malloc 回傳相同位址，再寫入目標。務必先在本地驗證再送遠端。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[← 上一課：P105 GOT 覆寫](lesson5.html) | [→ 下一課：P107 use-after-free](lesson7.html) | 
### 8. 與前後課的聯繫與學習建議

本課是中階 Pwn 進入堆領域的起點，解決「不直接蓋回傳位址，而是操控 chunk metadata 與自由鏈」的問題。後續 P107 use-after-free 會在此基礎上討論釋放後重複利用，P112 綜合題中整數溢位（P108）常造成堆溢位，再串聯到堆利用。建議先在 GDB 下用 `heap chunks` 熟練觀察 chunk 配置與釋放行為，理解 fastbin/tcache/unsorted bin 的差別，再嘗試 double free 與 off-by-one。

[回中階目錄](../pwn-r1.html)
