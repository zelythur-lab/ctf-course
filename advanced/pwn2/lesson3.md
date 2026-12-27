---
layout: page
title: "P203：FSOP概念"
---

### 1. 這課在做什麼

FSOP（FILE Stream Oriented Programming）是一種利用 C 語言標準 I/O 的 FILE 結構進行控制流劫持的技術。當程式呼叫 printf、puts、fgets、exit 等函式時，glibc 會操作與該流關聯的 FILE 物件（_IO_FILE_plus 結構），其中包含 vtable 指標（_IO_jump_t）與各種緩衝區、狀態旗標。攻擊者若能透過堆利用（如 tcache 攻擊、off-by-one）任意寫入，修改某個 FILE 結構的 vtable 指標或虛擬函式，就能在程式呼叫相關 I/O 操作時跳轉到攻擊者選定的位址。

這課講「為什麼」FSOP 有效：glibc 的 _IO_FILE 結構裡藏有大量函式指標（如 _IO_write_xsputn、_IO_flush_all_locked、_IO_exit），當程式正常結束或刷新緩衝區時，glibc 會遍歷所有開啟的流並呼叫這些虛擬函式。若 vtable 被攻擊者替換為偽造的 _IO_jump_t，其中的函式指標可指向 system、one_gadget 或任意 ROP gadget。FSOP 不需要 win 函式，也不依賴傳統的 ROP 鏈疊佈局，僅需任意寫能力與對 FILE 結構配置的了解。

實作環境建議：64 位元 ELF、glibc 2.23–2.27（較容易找到 _IO_list_all 與 vtable 符號）、開啟 NX、關閉 ASLR 先練手。工具用 pwntools 與 GDB/GEF，搭配 `pwndbg` 的 `iot` 命令觀察 FILE 結構。本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- _IO_FILE_plus 結構欄位眾多（_IO_read_ptr、_IO_read_end、_IO_write_base、_IO_write_ptr、_IO_buf_base、_IO_buf_end、_IO_save_base、_IO_backup_base、_IO_markers、_IO_chain、_IO_vtable 等），偏移需依 glibc 版本精確對齊。
- _IO_list_all 是一個全域鏈結串列，串聯所有開啟的 _IO_FILE，程式結束時會遍歷呼叫 _IO_flush_all_locked，這是常見的 FSOP 入口點。
- vtable 指標 (_IO_vtable) 指向 _IO_jump_t 結構，其中包含許多函式指標，僅替換一個不常被呼叫的欄位可能不會觸發，需選擇程式會實際呼叫的路徑（例如 _IO_overflow、_IO_flush_all_locked）。
- 第二階段 vtable（_IO_jump_t 後方的額外函式指標）在較新 glibc 中較常被利用，需識別正確的偏移（例如 _IO_puts 對應偏移）。
- 緩衝區旗標（_IO_IS_APPENDING、_IO_IS_READING、_IO_WRITING 等）若設定不當，glibc 可能在呼叫虛擬函式前就因狀態檢查失敗而中止。

### 3. 實作步驟

1. 編譯練習程式：`gcc -no-pie -o fsop_fsop fsop_fsop.c`，程式含可透過堆利用達成任意寫的漏洞（如 tcache 攻擊或 off-by-one）。
2. 偵察 glibc 版本與保護機制：`checksec` 確認 NX、RELRO，洩漏 libc 位址確認 _IO_list_all 與 _IO_jump_t 符號位置。
3. 在 GDB 下下斷點於 exit 或 _IO_flush_all_locked，用 `iot` 命令觀察 stdin/stdout/stderr 的 _IO_FILE_plus 結構與 vtable 內容。
4. 確認程式會實際呼叫哪個 I/O 路徑（例如 main 返回後呼叫 exit，或程式中有 fflush/printf），決定 FSOP 的觸發時機。
5. 構造偽造 FILE 結構：將 _IO_vtable 指向偽造的 _IO_jump_t，將對應虛擬函式（如 _IO_overflow 或 _IO_puts）設為 system 或 one_gadget 地址。
6. 將偽造 FILE 結構串入 _IO_list_all，或透過任意寫將現有 stdout/stderr 的 vtable 替換為偽造 vtable。
7. 觸發程式結束或主動刷新緩衝區，確認控制流跳轉到攻擊者選定的位址，在本地驗證後再送至遠端。

### 4. 作業清單

1. 撰寫一個含堆任意寫漏洞的 C 程式，並用 tcache 攻擊達成向任意位址寫入 8 位元組。
2. 在 GDB 中觀察 stdout 的 _IO_FILE_plus 結構，記錄 _IO_vtable 的偏移與指向的 _IO_jump_t 位址。
3. 列出 _IO_jump_t 中 _IO_overflow、_IO_puts、_IO_flush_all_locked 的偏移，確認哪些會在程式正常結束時被呼叫。
4. 構造偽造 _IO_FILE_plus 結構，將 vtable 替換為指向 system 的偽造 vtable。
5. 將偽造 FILE 串入 _IO_list_all，觸發 exit 後觀察程式是否呼叫 system。
6. 改用 stdout 的 vtable 直接替換方式，避免修改 _IO_list_all，比較兩種方法的穩定性。
7. 用 pwntools 將 FSOP 攻擊整合為自動化腳本，在本地練習程式上驗證。

### 5. 分級提示

提示一：FSOP 的核心是偽造 FILE 結構與 vtable，讓 glibc 在刷新緩衝區或結束時呼叫攻擊者控制的函式指標。
提示二：_IO_list_all 串聯所有開啟的流，程式結束時會遍歷呼叫 _IO_flush_all_locked，可作為觸發入口。
提示三：_IO_vtable 指向 _IO_jump_t，其中 _IO_overflow 與 _IO_puts 等偏移需依 glibc 版本確認。
提示四：緩衝區狀態旗標設定不當會導致 glibc 在呼叫虛擬函式前中止，需配合正確的 _IO_write_ptr 與 _IO_write_end 等欄位。

<details><summary>參考作答（摺疊）</summary>

1. 使用 tcache 攻擊向任意位址寫入 8 位元組，可先練習覆寫 __free_hook 為 system，再擴展到 FILE 結構。
2. stdout 的 _IO_FILE_plus 位於 .data 或 .bss，_IO_vtable 偏移約 0xd8（64 位元，依版本而異），指向 libc 中的 _IO_jump_t。
3. _IO_overflow 約偏移 0x18，_IO_puts 約偏移 0x60，_IO_flush_all_locked 約偏移 0xa8（64 位元 glibc-2.27 為例，實際需確認）。
4. 偽造 FILE：_IO_write_ptr - _IO_write_base > 0 模擬有緩衝區待刷新，_IO_vtable 指向偽造 _IO_jump_t，其中 _IO_overflow 設為 system，參數指向 "/bin/sh"。
5. 將偽造 FILE 地址寫入 _IO_list_all 鏈表，或直接覆寫 stdout 的 _IO_vtable，觸發 exit 或 fflush 後呼叫 system("/bin/sh")。
6. 直接替換 stdout vtable 較不依賴全域鏈表遍歷，但需確認程式確實會呼叫 stdout 相關的刷新函式。
7. pwntools 腳本依序：洩漏 libc、計算 _IO_list_all 與 vtable 偏移、組裝偽造 FILE、任意寫植入、觸發 exit、interactive。
</details>

### 完成前檢查清單

- 能在 GDB 中觀察並說明 _IO_FILE_plus 與 _IO_jump_t 結構
- 能找出程式正常結束時會呼叫的 I/O 路徑
- 能構造偽造 FILE 與 vtable 達成控制流劫持
- 理解 _IO_list_all 與直接替換 vtable 兩種 FSOP 入口的差異

### 6. 補充概念與防禦思考

FSOP 在較新 glibc 中難度顯著上升：glibc 2.24 後 _IO_list_all 被加強保護，2.29 後 _IO_FILE 的 vtable 指標與相關函式指標會經過 safe-linking 與 Pointer Authentication 檢查，偽造 vtable 更難成功。此外，Full RELRO 會將 GOT 設為唯讀，雖不直接影響 FILE 結構，但限制了傳統 GOT 覆寫作為後援手段。

防禦方面，開發人員應盡量減少對使用者可控制資料進行的格式化輸出與檔案操作，並在處理 FILE 結構時避免暴露任意寫能力。編譯時開啟 Full RELRO、PIE 與 Stack Canary，執行期用 seccomp 限制 system、execve 等危險系統呼叫。偵測工具如 AddressSanitizer 可協助找出導致 FILE 結構被污染的堆溢位或 UAF，從根源上移除 FSOP 的前置條件（任意寫）。

### 7. pwntools 實作範例框架

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./fsop_fsop')
# io = remote(host, port)
# 第一階段：透過堆利用（如 tcache）達成任意寫
# write_what_where(addr, value) 為前置步驟所需原語
# 第二階段：構造偽造 FILE 與 vtable
fake_vtable = p64(0) * 10 + p64(system_addr)  # _IO_overflow 對應偏移放 system
fake_file = flat({
    0xd8: fake_vtable_addr,   # _IO_vtable
    # 其他欄位依 glibc 版本填寫：_IO_write_ptr > _IO_write_base
})
io.send(write_primitive(fake_file_addr, fake_file))
# 第三階段：觸發程式結束或刷新緩衝區
io.sendline(b"exit_trigger")
io.interactive()
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際偏移與結構欄位需依目標 glibc 版本重新確認。

---

[→ 下一課：P204 核心pwn入門](lesson4.html) | 
### 8. 與前後課的聯繫與學習建議

本課是進階控制流劫持的另一條路徑，建立在 P201–P202 堆利用（特別是任意寫能力）之上。後續 P204 核心 pwn 會轉向核心模式漏洞利用（如 stack 飆升、cred 結構修改），與用戶態 FSOP 的思考方式相通但環境差異較大。建議先掌握 FSOP 的 _IO_FILE 結構與 vtable 偽造，再學習核心 pwn，因為兩者都需要對記憶體配置與函式指標有深入理解。實作時務必先確認目標 glibc 版本，2.29+ 的 vtable 保護會顯著改變 FSOP 寫法。

[回中階目錄](../pwn-r1.html)
