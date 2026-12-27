---
layout: page
title: "P204：核心pwn入門"
---

### 1. 這課在做什麼

核心 Pwn（Kernel Pwn）是針對作業系統核心（Kernel）漏洞的利用技術，與用戶態 Pwn 最大差異在於攻擊發生在核心模式（Ring 0），擁有完整的硬體存取權與記憶體管理權限。核心漏洞常見於系統呼叫處理常式、裝置驅動程式、檔案系統與網路協定棧，攻擊者透過系統呼叫將惡意輸入送入核心，若核心沒有正確驗證使用者提供的指標、長度或欄位，就可能發生緩衝區溢位、使用後釋放或邏輯錯誤，進而提升權限或竊取核心資料。

這課講「為什麼」核心 Pwn 需要獨立思考：用戶態程式的記憶體由處理記憶體管理單元（MMU）隔離，核心與用戶態各有獨立的位址空間（如 Linux 的內核空間與使用者空間），核心直接存取使用者態指標會觸發頁面錯誤，因此核心程式碼需使用 copy_from_user / copy_to_user 等安全存取函式。若驅動程式繞過這些檢查直接解引用使用者指標，攻擊者就能讓核心讀寫任意使用者態記憶體，甚至透過這個原始碼達到核心程式碼執行。

實作環境建議：Linux 核心模組（LKM）練習題、QEMU 模擬、KASLR 與 SMEP/SMAP 可先關閉以降低難度、工具用 gdb 與 QEMU 的 gdbstub、pwntools 搭配本地模組。本課不放挑戰密碼，所有範例皆以練習核心模組為主。

### 2. 常見卡點

- 核心與用戶態位址空間分離，直接傳遞使用者指標給核心函式會導致頁面錯誤，必須用 copy_from_user / copy_to_user 或 access_ok 檢查。
- SMEP（Supervisor Mode Execution Protection）阻止核心執行使用者態頁面的程式碼，SMAP（Supervisor Mode Access Protection）阻止核心直接存取使用者態記憶體，兩者皆可先關閉練習。
- KASLR（Kernel Address Space Layout Randomization）會隨機化核心基址，需先透過資訊洩漏（如 /proc/kallsyms、側信道或核心漏洞本身）計算基址。
- 核心堆疊較小（通常 8KB–16KB），溢位容易覆寫關鍵資料（如 thread_info、task_struct），導致立即崩潰而非可控利用。
- cred 結構記錄行程的 UID/GID 與權限，修改 cred 為 0 是常見的提權目標，但需精確找到當前 task_struct 的 cred 欄位。

### 3. 實作步驟

1. 準備練習核心模組與 QEMU 啟動腳本，確認可透過 gdb 連線除錯（`qemu-system-x86_64 -s -S` 搭配 `gdb`）。
2. 檢查核心保護機制：`cat /proc/sys/kernel/kptr_restrict`、`dmesg | grep -i kaslr`、確認 SMEP/SMAP 是否開啟，練習時可關閉。
3. 閱讀模組原始碼，找出系統呼叫或 ioctl 處理常式中沒有驗證使用者輸入長度/指標的地方，確認漏洞類型（溢位、UAF、邏輯錯誤）。
4. 編寫使用者態 exploit，透過系統呼叫將惡意資料送入核心，先在 QEMU 中觀察核心是否崩潰（kernel panic 或 oops）。
5. 使用 gdb 連線 QEMU，下斷點於漏洞處理常式，觀察核心堆疊、task_struct 與 cred 結構配置。
6. 構造 exploit：溢位覆寫回傳位址或函式指標，或修改 cred 結構的 uid/gid 為 0，再執行 `/bin/sh` 取得 root shell。
7. 在 QEMU 中驗證提權成功（`id` 顯示 uid=0），確認無誤後可嘗試開啟 SMEP/SMAP/KASLR 的較困難環境。

### 4. 作業清單

1. 撰寫一個簡單的 Linux 核心模組，含故意不檢查使用者輸入長度的 ioctl，練習從使用者態觸發。
2. 在 QEMU 中啟動模組並用 gdb 連線，觀察核心堆疊與 task_struct 配置。
3. 找出漏洞處理常式中可被溢位覆寫的核心堆疊資料或函式指標。
4. 撰寫使用者態 exploit，透過 ioctl 將溢位資料送入核心並觸發崩潰。
5. 將 exploit 改為修改 cred 結構的 uid/gid 為 0，再執行 system("/bin/sh")。
6. 嘗試開啟 SMEP 與 SMAP 後重複步驟 5，記錄需要額外繞過的技術（如 ROP 或 ret2usr）。
7. 撰寫短文（不超過 200 字）說明核心與用戶態記憶體隔離的差異及其對 exploit 的影響。

### 5. 分級提示

提示一：核心不能直接執行使用者態頁面的程式碼（SMEP），也不能直接存取使用者態記憶體（SMAP），練習時先關閉這兩項。
提示二：KASLR 會隨機化核心基址，需先洩漏核心位址（例如透過 /proc/kallsyms 或漏洞本身）才能組裝精確的 ROP 鏈。
提示三：cred 結構記錄行程權限，將當前 task_struct 的 cred 欄位 uid/gid 改為 0 是常見的核心提權目標。
提示四：核心堆疊較小，溢位過大會立即導致 kernel panic，payload 長度須精確控制。

<details><summary>參考作答（摺疊）</summary>

1. 模組中的 ioctl 處理常式若直接 `memcpy` 使用者傳入的緩衝區而不檢查長度，即可溢位核心堆疊。
2. 用 gdb 連線 QEMU：`target remote :1234`，下斷點於模組的 ioctl 函式，觀察 `rsp` 與核心堆疊內容。
3. 溢位可覆寫保存的 rip 與函式指標，或覆寫 thread_info 中的 flags 與 addr_limit（將 addr_limit 設為 ULONG_MAX 可讓核心直接存取使用者態記憶體）。
4. exploit 構造：`padding + canary（若有）+ saved_rip`，saved_rip 指向 ROP gadget 或 commit_creds(prepare_kernel_cred(0))。
5. task_struct 的 cred 欄位偏移需依核心版本確認，找到後將 uid/gid/suid/sgid/euid/egid/fsuid/fsgid 皆設為 0。
6. SMEP/SMAP 開啟後，不能跳到使用者態 shellcode，需用核心 ROP 或 ret2usr（將 addr_limit 改大後從核心複製 shellcode 到核心可執行頁面）。
7. addr_limit 是 thread_info 中的欄位，控制 `access_ok` 與 `copy_from_user` 的上限，改為 ULONG_MAX 可繞過使用者態指標檢查。
</details>

### 完成前檢查清單

- 能在 QEMU 中啟動練習模組並用 gdb 連線除錯
- 能說明 SMEP、SMAP 與 KASLR 對核心 exploit 的影響
- 能找到 task_struct 與 cred 結構的相關偏移
- 能構造 exploit 達成核心提權（uid=0）

### 6. 補充概念與防禦思考

核心 Pwn 的防禦層級遠高於用戶態：KASLR 隨機化核心位址、SMEP 阻止執行使用者態程式碼、SMAP 阻止直接存取使用者態記憶體、KPTI（Kernel Page-Table Isolation）隔離核心與使用者頁表以減緩 Meltdown 類側信道、Stack Canary 與 CFI（控制流完整性）保護核心函式返回與間接呼叫。現代核心也加入了 slab 染色（slab coloring）與 use-after-free 偵測（如 KASAN），使堆類漏洞較難利用。

開發人員應嚴格驗證所有從使用者態傳入的指標與長度，使用 copy_from_user / copy_to_user 而非直接解引用，並在 ioctl 與系統呼叫中對參數做範圍檢查。偵測工具如 KASAN（Kernel Address Sanitizer）與 Syzkaller（核心模糊測試）可協助在開發階段找出核心漏洞，從根源上降低核心 Pwn 的攻擊面。

### 7. pwntools / QEMU 實作範例框架

```python
from pwn import *
context(log_level='debug', arch='amd64')
# 使用者態與 QEMU 模擬核心互動範例
io = remote("localhost", 1234)  # 或透過 QEMU 序列埠 / 系統呼叫介面
# 第一階段：發送觸發核心漏洞的 ioctl 資料
payload = b"A"*offset + p64(kernel_rop_gadget)  # 偏移與 gadget 依模組而定
io.send(payload)
# 第二階段：若修改 cred 成功，取得 root shell
io.sendline(b"id")
io.interactive()
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際偏移、gadget 與 cred 欄位需依目標核心版本與練習模組重新確認。

---

[→ 下一課：P205 瀏覽器pwn概念](lesson5.html) | 
### 8. 與前後課的聯繫與學習建議

本課是核心 Pwn 的起點，介紹核心與用戶態記憶體隔離、SMEP/SMAP/KASLR 等保護機制，以及 cred 結構提權的基本思路。後續課程會延伸到更進階的核心利用技術（如 ret2usr、KASLR 繞過、SLUB 堆利用）。建議先徹底掌握本課的 QEMU 除錯、task_struct 與 cred 結構，再進入後續課程，否則核心環境的除錯成本會很高。實作時務必先在關閉保護的 QEMU 中驗證，確認 exploit 邏輯正確後再嘗試開啟 SMEP/SMAP/KASLR 的環境。

[回中階目錄](../pwn-r1.html)
