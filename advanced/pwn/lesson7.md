---
layout: page
title: "P107：use-after-free"
---

### 1. 這課在做什麼

Use-After-Free（UAF，使用後釋放）是指程式釋放了一塊記憶體（free），但之後仍透過舊指標讀寫該記憶體。由於 free 後通常不會立即清除或覆寫記憶體內容，舊指標還能存取；若此時另一塊相同大小的記憶體被 malloc 回收了同一位址，舊指標就會指向全新的、受攻擊者控制的內容。這使得攻擊者能透過「舊指標」間接讀寫本不該存取的記憶體，甚至達到任意代碼執行。

這課講為什麼 UAF 危險：它把「釋放後不該再用的指標」變成攻擊者可操控的竅門。利用模式通常是：(1) 配置物件 A 與 B；(2) free(A)；(3) 用較小或不同內容的物件 C malloc，搶佔 A 原本的位址（heap feng shui）；(4) 透過 A 的舊指標讀取或修改 C 的內容，達成資訊洩漏或任意寫入。與 P106 的直接堆溢位不同，UAF 不需要寫超過邊界，而是利用「正確的釋放後重複利用」。

UAF 常見於 C++ 虛函式表（vtable）與函式指標物件，透過覆寫 vptr 可劫持控制流。不放挑戰密碼，實作以練習二進制為主，工具用 pwntools 與 GDB。

### 2. 常見卡點

- UAF 的關鍵不是「寫超過邊界」，而是「釋放後指標仍有效，且該記憶體被重新分配給另一個受你控制的物件」。
- 要讓 C 搶到 A 的位址，C 的 malloc 大小應與 A 相同（落入同一 tcache/fastbin 桶），否則 glibc 不會回收同一塊記憶體。
- 若物件內有函式指標，透過 UAF 覆寫它後，必須讓程式後續真的呼叫該指標（例如選單呼叫、析構函式、虛函式），控制流才會劫持。
- 刪除後若將指標置 NULL，UAF 就會因存取 NULL 而立即崩潰，不會 silently 存取已釋放記憶體，這是最簡單預防法。

### 3. 實作步驟

1. 偵察：找出程式提供的操作（新增物件、編輯、刪除、顯示）、每個物件的大小是否固定，以及刪除後是否有將指標置 NULL（未置 NULL 才易產生 UAF）。
2. 配置兩個相同大小的物件 A 與 B，確認它們在堆上的位址相鄰或落入同一 tcache/fastbin 鏈。
3. 釋放 A：`free(A)`，此時 A 的指標仍指向已釋放記憶體，且該位址可能進入 tcache 單向鏈。
4. 堆佈局控制（heap feng shui）：malloc 一個大小相同的物件 C，glibc 會從 tcache 取出剛剛釋放的 A 位址回傳，因此 C 與 A 共用同一記憶體位址。
5. 透過 A 的舊指標寫入內容，實際上是在修改 C；透過 A 讀取，則可讀到 C 的內容（若 C 是函式指標或關鍵資料，即可洩漏）。
6. 若 C 內含函式指標或虛函式表指標（vptr，C++），透過 UAF 修改它，後續程式呼叫該指標時會跳到攻擊者控制的位址（如 system 或 one-gadget）。
7. 在 GDB 下用 `heap chunks` 與 `x/gx <addr>` 觀察 A 釋放後、C 分配後兩者位址是否重疊，並確認透過 A 讀寫確實影響 C。
8. 組裝完整利用：洩漏 libc 位址（如透過 UAF 讀入 unsorted bin 的指標）、計算 system 位址、再透過 UAF 覆寫函式指標並觸發呼叫，取得 shell。

### 4. 作業清單

1. 撰寫一個有 UAF 的練習程式（新增/編輯/刪除/顯示，刪除不置 NULL），找出可觸發 UAF 的操作順序。
2. 在 GDB 下驗證 free(A) 後 malloc(C) 回傳與 A 相同位址，兩個指標指向同一記憶體。
3. 透過 A 的舊指標修改 C 的內容，並透過 C 的正常指標讀回確認修改成功。
4. 透過 UAF 讀取一個含函式指標的物件，洩漏其二進制或 libc 位址。
5. 覆寫該函式指標為後門或 system 位址，觸發程式呼叫，達成控制流劫持。
6. 撰寫短文說明為什麼「刪除後將指標置 NULL」是預防 UAF 最有效的簡單做法，以及它的局限。

### 5. 分級提示

提示一：UAF 的關鍵不是「寫超過邊界」，而是「釋放後指標仍有效，且該記憶體被重新分配給另一個受你控制的物件」。
提示二：要讓 C 搶到 A 的位址，C 的 malloc 大小應與 A 相同（落入同一 tcache/fastbin 桶），否則 glibc 不會回收同一塊記憶體。
提示三：若物件內有函式指標，透過 UAF 覆寫它後，必須讓程式後續真的呼叫該指標（例如選單呼叫、析構函式、虛函式），控制流才會劫持。

<details><summary>參考作答（摺疊）</summary>

1. 練習程式範例：`add(idx, size, content)`、`edit(idx, content)`、`delete(idx)`、`show(idx)`，delete 只 `free(ptr[idx])` 不 `ptr[idx]=NULL`。
2. 位址重疊驗證：`printf("%p\n", A); free(A); C = malloc(size); printf("%p\n", C);` 兩個位址應相同。
3. 透過 A 修改 C：`edit(A_idx, new_content)` 實際寫入 C 記憶體，接著 `show(C_idx)` 可讀回新內容。
4. 洩漏位址：若 C 為包含函式指標的結構體，透過 `show(A_idx)` 可印出該指標值，算出 libc 基址。
5. 劫持控制流：`edit(A_idx, p64(system_addr))` 覆寫函式指標，程式後續呼叫該指標時跳到 system。
6. 置 NULL 預防：`free(p); p = NULL;` 後即使程式誤用 p，也會因存取 NULL 而立即崩潰，不會 silently 存取已釋放記憶體；但若程式有多重別名指向同一記憶體，置 NULL 不足以完全防禦。
</details>

### 完成前檢查清單

- 能說明 UAF 與直接堆溢位的差別
- 成功讓 malloc 回傳與已 free 物件相同的位址
- 透過舊指標讀寫新物件並驗證生效
- 理解覆寫函式指標後需觸發呼叫才能劫持控制流

### 6. 補充概念與防禦思考

UAF 的防禦最簡單且最有效的做法是「釋放後立即將指標置 NULL」（`free(p); p = NULL;`），這樣即使程式誤用舊指標，也會因存取 NULL 而立即崩潰，不會 silently 存取已釋放記憶體。編譯時開啟 AddressSanitizer 可偵測許多 UAF 與 double free，執行期可用 seccomp 縮小可利用的系統呼叫界面。

不過置 NULL 無法防禦所有情況：若同一塊記憶體有多個別名指標，置一個 NULL 不足以阻止透過另一個別名存取。中階課程著重在「理解釋放後重複利用的機制與 heap feng shui」，進階課程才會深入 tcache poison、house of 等堆利用技術。

本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 7. pwntools 實作範例框架

以下是以 pwntools 撰寫 UAF exploit 的骨架（以本地練習程式為例）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./chall')
# add(idx, size, content) / edit(idx, content) / delete(idx) / show(idx)
# free(A) 後 malloc(C) 搶相同位址，再用 A 的舊指標讀寫 C
io.sendline(payload)
io.interactive()
```

實作時請依本課的漏洞類型替換：確認 delete 後未置 NULL、用相同大小的物件搶位址、透過舊指標覆寫函式指標並觸發呼叫。務必先在本地驗證再送遠端。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[← 上一課：P106 堆漏洞入門](lesson6.html) | [→ 下一課：P108 整數溢位](lesson8.html) | 
### 8. 與前後課的聯繫與學習建議

本課討論「釋放後指標仍被存取」的問題，與 P106 堆漏洞入門緊密相關：UAF 不需寫超過邊界，而是利用釋放後記憶體被重新分配。後續 P108 整數溢位造成的堆溢位、P112 綜合題中常以 UAF 洩漏 libc 位址，再搭配 P103 ret2libc 取得 shell。建議先在 GDB 下驗證 free 後 malloc 回傳相同位址，再嘗試透過舊指標覆寫函式指標。

[回中階目錄](../pwn-r1.html)
