---
layout: page
title: "P202：tcache攻擊"
---

### 1. 這課在做什麼

tcache（thread-local cache）是 glibc 2.26 引入的每執行緒快取，用來加速小塊記憶體的 malloc/free。當程式釋放小於 1032 位元組（64 位元）的 chunk 時，glibc 優先將其放入對應大小的 tcache bin（單向鏈結串列，以 fd 串聯），之後相同大小的 malloc 會直接從 tcache 取出，不會進入主 arena 的 bins。這使得 tcache 成為現代堆 Pwn 最常見的攻擊面。

這課講「為什麼」tcache 可被攻擊：tcache chunk 的 fd 指標是單向鏈結，且 glibc 2.26–2.28 幾乎不做完整性檢查。若攻擊者能透過溢位或 UAF 修改某個 tcache chunk 的 fd，下一次相同大小的 malloc 就會回傳偽造的位址，達成任意位址分配（Arbitrary Address Allocate），進而實現任意寫。glibc 2.29 後引入了 tcache key 與 safe-linking（fd 經過位移與堆基址 XOR 混淆），提高攻擊難度，但概念上仍是偽造 fd 串聯。

實作環境建議：glibc 2.26–2.28 較易示範（不需處理 safe-linking）、64 位元 ELF、關閉 ASLR 先練手。工具用 pwntools 與 GDB/GEF，搭配 `tcachebins` 命令觀察。本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- tcache 每個大小 bin 最多儲存 7 個 chunk（tcache_max = 7），第 8 個相同大小的 free 會進入 fastbin 或 unsorted bin，此行為常被忽略導致預測失誤。
- tcache chunk 的 fd 在 2.29+ 經過 safe-linking 混淆，直接寫入目標位址無效，必須先洩漏一個 heap 位址來計算 key 並構造正確的 fd。
- double free 進入同一個 tcache bin 會被 glibc 2.26+ 偵測並中止（double free or corruption），2.26 以前較寬鬆。
- tcache dup 攻擊需兩次 malloc 取得相同位址，第二次寫入會污染第一次使用的 chunk，須小心避免程式在中間崩潰。
- House of Spirit 與 tcache 組合：偽造 tcache chunk 並 free，之後 malloc 會回傳偽造位址，但偽造 chunk 的大小必須符合 tcache 管理範圍。

### 3. 實作步驟

1. 編譯練習程式：`gcc -no-pie -o tcache_attack tcache_attack.c`，程式含可透過輸入溢位或 UAF 修改 chunk fd 的邏輯。
2. 偵察 glibc 版本：執行程式後洩漏 libc 位址，或直接檢查伺服器安裝的 libc 版本，確認是否有 safe-linking（2.29+）。
3. 在 GDB 下觀察 tcachebins，釋放相同大小的 chunk 並記錄它們在 tcache 鏈結中的順序與 fd 值。
4. 製造溢位或 UAF：讓某個已 free 的 tcache chunk 內容可被寫入，修改其 fd 為攻擊者選定的目標位址（或經 safe-linking 混淆後的值）。
5. 觸發 malloc：請求相同大小的記憶體，glibc 會從 tcache 取出被修改 fd 的 chunk，下一次再次 malloc 相同大小則回傳偽造位址。
6. 利用回傳的偽造位址寫入內容：例如將指標寫入 GOT、__free_hook、__malloc_hook 或任意可寫位址。
7. 確認控制流或記憶體已如預期被修改，在本地驗證後再送至遠端。

### 4. 作業清單

1. 撰寫含 UAF 的 C 程式，釋放一個 chunk 後仍透過舊指標寫入，修改其 tcache fd。
2. 在 GDB 中觀察 tcachebins，釋放 7 個相同大小 chunk 後觀察第 8 個去向。
3. 進行 tcache dup：兩次 malloc 取得相同位址，分別寫入不同內容並觀察彼此影響。
4. 構造 tcache 攻擊，使 malloc 回傳一個偽造位址（例如 stack 上或 .bss 段的目標位址）。
5. 將 __free_hook 覆寫為 system，再 free 一個內容為 "/bin/sh" 的 chunk，觸發 system("/bin/sh")。
6. 若目標 glibc 為 2.29+，練習洩漏 heap 位址並計算 safe-linking key 後構造正確的 fd。
7. 用 pwntools 將上述步驟整合成自動化腳本，在本地練習程式上驗證。

### 5. 分級提示

提示一：tcache 是單向鏈結串列，僅靠 fd 串聯，修改一個 chunk 的 fd 就能控制下次 malloc 的回傳位址。
提示二：tcache 每個大小 bin 最多 7 個 chunk，超過會進入其他 bin，這可用來調整堆佈局。
提示三：tcache dup 是將同一個 chunk 兩次放入 tcache，連續兩次 malloc 取得相同位址，可用於任意寫。
提示四：glibc 2.29+ 的 safe-linking 會將 fd 與 heap 基址位移後 XOR，攻擊前需先洩漏 heap 位址。

<details><summary>參考作答（摺疊）</summary>

1. 使用-after-free 指標寫入後，該 chunk 的 fd 欄位會被攻擊者控制的值覆寫，下次 malloc 同樣大小會沿 fd 走到偽造位址。
2. 前 7 個 chunk 會串在 tcache 鏈上，第 8 個會移入 fastbin 或 unsorted bin，不再影響 tcache 順序。
3. 兩次 malloc 回傳相同位址後，透過其中一個指標寫入會同時改寫另一個指標所見內容，即實現任意寫。
4. 偽造 fd 為目標位址（需符合 tcache 大小限制），第一次 malloc 取得正常 chunk，第二次 malloc 回傳偽造位址。
5. 將 __free_hook fd 偽造指向 system 地址所在的 tcache 位置，malloc 取得 __free_hook 後寫入 system，再 free "/bin/sh" 觸發。
6. 洩漏一個 heap chunk 位址，計算 heap 基址，fd = (target >> 12) ^ heap_base 後放入 chunk，glibc 取出時會還原為 target。
7. pwntools 腳本依序：啟動程式、觸發 UAF/溢位修改 fd、發送 malloc 觸發、讀取寫回結果、interactive。
</details>

### 完成前檢查清單

- 能說明 tcache 與 fastbin 的結構差異（單向 vs 雙向）
- 能進行 tcache dup 取得相同位址的兩個指標
- 能構造 tcache 攻擊使 malloc 回傳偽造位址
- 理解 safe-linking 對 2.29+ glibc 的影響

### 6. 補充概念與防禦思考

tcache 是每執行緒私有的，沒有鎖定開銷，因此在多執行緒程式中不同執行緒的 tcache 不互相影響，這也使得 race condition 與 tcache 攻擊的組合更為複雜。glibc 2.29 的 safe-linking 將 fd 儲存為 `(fd >> 12) ^ heap_base`，取出時反向運算，攻擊者若不知 heap 基址便無法偽造正確 fd。glibc 2.30 後又加入了 tcache key（每次初始化隨機），進一步提高破解難度。

防禦方面，編譯時可啟用 `_FORTIFY_SOURCE` 與 AddressSanitizer（可偵測 UAF 與 double free），執行期可用 seccomp 限制系統呼叫、開啟 ASLR 與 PIE 降低預測能力。開發人員應避免 free 後仍使用指標（dangling pointer），並在 free 後將指標設為 NULL；對使用者可控制的長度與索引務必嚴格檢查，防止堆溢位污染鄰近 chunk 的 fd。

### 7. pwntools 實作範例框架

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./tcache_attack')
# io = remote(host, port)
# 第一階段：觸發 UAF，透過舊指標修改已 free chunk 的 fd
io.sendline(b"A"*24)          # 分配 chunk
io.sendline(b"free_trigger")   # 釋放 chunk
io.sendline(p64(target_addr))  # 透過 UAF 寫入偽造 fd
# 第二階段：兩次 malloc 相同大小，第二次回傳偽造位址
io.sendline(b"malloc_trigger1")
io.sendline(b"malloc_trigger2")  # 此時取得 target_addr
# 第三階段：向 target_addr 寫入 system 地址或 shellcode
io.sendline(p64(system_addr))
io.interactive()
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際偏移與觸發方式需依練習二進制重新確認。

---

[→ 下一課：P203 FSOP概念](lesson3.html) | 
### 8. 與前後課的聯繫與學習建議

本課建立在 P201 堆利用深入的基礎上，將焦點從一般 bin 轉到 glibc 2.26+ 的 tcache。後續 P203 FSOP 會介紹另一種完全不同的利用路徑：透過 stdin/stdout 的 FILE 結構劫持控制流，不依賴堆 chunk 的 fd/bk。建議先徹底掌握 tcache dup 與任意位址分配，再學 FSOP，因為兩者常可組合（例如先用 tcache 寫任意位址，再改 FILE 結構）。實作時務必先確認目標 glibc 版本，2.29+ 的 safe-linking 會顯著改變 exploit 寫法。

[回中階目錄](../pwn-r1.html)
