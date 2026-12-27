---
layout: page
title: "P111：核心漏洞概念"
---

### 1. 這課在做什麼

核心漏洞（kernel vulnerability）是發生在作業系統核心（kernel）而非使用者程式的漏洞，利用後通常能取得最高權限（root / SYSTEM），繞過使用者層沙箱。中階 Pwn 不要求實戰核心漏洞利用（那屬進階 R2xx 範圍），但必須理解概念：使用者程式與核心如何透過系統呼叫、ioctl、/proc、/sys 互動；核心記憶體與使用者記憶體的分離（使用者空間 vs 核心空間）；以及常見核心漏洞類型（緩衝區溢位、整數溢位導致的異常配置、use-after-free、競爭條件、資訊洩漏）。

這課講為什麼核心漏洞比使用者層 Pwn 更難：沒有標準 libc 可供 ret2libc、有 KASLR（核心位址隨機化）、SMEP/SMAP（阻止核心執行/存取使用者頁面）、KPTI（核心頁表隔離）、核心 Canary 與 `CONFIG_DEBUG_KERNEL` 等保護；且崩潰通常導致整機重開（kernel panic），除錯成本高。實作入門通常用 QEMU 模擬核心、gdbstub 除錯，或針對有已知漏洞的駐留模組（kernel module）練習。

不放挑戰密碼，實作以概念與模擬環境為主，不針對特定比賽題目，不提供可直接用的攻擊腳本。

### 2. 常見卡點

- 核心與使用者記憶體空間分離，使用者不能直接讀寫核心記憶體，必須透過系統呼叫或裝置介面，且核心複製使用者資料時應用 `copy_from_user`。
- KASLR 讓核心基址每次開機隨機，SMEP 阻止核心執行使用者頁面、SMAP 阻止核心存取使用者頁面，KPTI 則隔離核心與使用者頁表，三者共同提升核心漏洞利用難度。
- Kernel panic 是核心偵測到無法恢復的錯誤時整機停止，與使用者程式 segfault 只終止該程式不同，除錯需重開模擬器並重現。
- 中階課程只需理解概念與偵察方法，實際核心漏洞利用（如提權 shellcode、ROP 繞過 SMEP）屬進階課程範圍，不在本課實作要求。

### 3. 實作步驟

1. 偵察：確認核心版本、`uname -a`、`cat /proc/version`；檢查開啟的保護（`/proc/sys/kernel/kptr_restrict`、`dmesg_restrict`、KASLR、SMEP/SMAP）。
2. 找出使用者與核心的介面：系統呼叫（syscall）、ioctl、字元裝置（/dev/xxx）、/proc 與 /sys 檔案、netlink socket；這些是核心漏洞的進入點。
3. 理解記憶體分離：使用者空間指標傳給核心時，核心若未經 `copy_from_user`/`copy_to_user` 直接解引用，可能發生核心空間的非法存取或被使用者控制的頁面影響。
4. 常見漏洞類型練習（概念層）：緩衝區溢位（核心函式使用固定大小緩衝區卻複製使用者控制長度）、整數溢位（`kmalloc(user_size)` 後實際配置太小，寫入溢出）、Use-after-free（核心物件釋放後指標未置 NULL，後續仍被存取）、資訊洩漏（核心未初始化的結構體拷貝回使用者，洩漏核心堆棧位址，對抗 KASLR）。
5. 在 QEMU 中啟動可除錯的核心（`-s -S`），用 GDB 連線，觀察 `print_symbol`、`/proc/kallsyms`（若可讀）與核心基址。
6. 針對易受攻擊的核心模組（ko）練習：編譯與 `insmod` 載入、用 `ioctl` 觸發、在 GDB 下觀察崩潰點。
7. 撰寫短文說明 KASLR、SMEP/SMAP、KPTI 各自阻擋什麼，以及為什麼核心漏洞利用通常需要先洩漏核心位址。

### 4. 作業清單

1. 查詢本機或 QEMU 核心版本，列出開啟的核心保護機制（KASLR、SMEP、SMAP、KPTI）。
2. 用 `man 2 ioctl` 與 `cat /proc/devices` 找出系統上可存取的字元裝置與主要次要設備編號。
3. 撰寫一個使用者程式，透過 ioctl 或 /proc 與一個（練習用）核心模組互動，觀察傳入的指標如何被核心處理。
4. 在 QEMU 啟動一支開啟 gdbstub 的核心，用 GDB 連線並列出幾個核心符號位址。
5. 閱讀一份公開的核心漏洞 CVE 摘要（不含 exploit 腳本），標記漏洞類型（UAF/溢位/整數溢位/競爭）與受影響介面。
6. 撰寫短文說明為什麼核心漏洞崩潰會導致 kernel panic，以及除錯核心漏洞與使用者層 Pwn 的差別。

### 5. 分級提示

提示一：核心與使用者記憶體空間分離，使用者不能直接讀寫核心記憶體，必須透過系統呼叫或裝置介面，且核心複製使用者資料時應用 `copy_from_user`。
提示二：KASLR 讓核心基址每次開機隨機，SMEP 阻止核心執行使用者頁面、SMAP 阻止核心存取使用者頁面，KPTI 則隔離核心與使用者頁表，三者共同提升核心漏洞利用難度。
提示三：中階課程只需理解概念與偵察方法，實際核心漏洞利用（如提權 shellcode、ROP 繞過 SMEP）屬進階課程範圍，不在本課實作要求。

<details><summary>參考作答（摺疊）</summary>

1. 保護檢查：`cat /proc/sys/kernel/kptr_restrict`（1 隱藏核心符號）、`/proc/sys/kernel/dmesg_restrict`、開機參數是否有 `kaslr`、`smep`、`smap`、`kpti`。
2. 字元裝置：`/proc/devices` 列出主設備號與裝置名稱，對應 `/dev` 下的節點，ioctl 即是與這些裝置通訊的介面。
3. 使用者程式透過 `ioctl(fd, req, arg)` 把 `arg` 指標傳給核心，核心驅動程式處理；若驅動未檢查 `arg` 大小或未 `copy_from_user`，即可能有漏洞。
4. QEMU 啟動加 `-s -S` 會在埠 1234 等待 GDB 連線且暫停執行，GDB 用 `target remote :1234` 連入。
5. CVE 摘要應標記：漏洞發生在哪個子系統（網路、檔案系統、顯示驅動等）、漏洞類型、可觸發的使用者層介面。
6. Kernel panic 是核心偵測到無法恢復的錯誤時整機停止，與使用者程式 segfault 只終止該程式不同，除錯需重開模擬器並重現。
</details>

### 完成前檢查清單

- 能列出 KASLR、SMEP/SMAP、KPTI 各自阻擋的內容
- 理解使用者與核心記憶體分離及 `copy_from_user` 的角色
- 能說明常見核心漏洞類型與其觸發介面
- 在 QEMU/GDB 下能連線並列出核心符號（概念驗證）

### 6. 補充概念與防禦思考

核心漏洞防禦側重於「使用者與核心記憶體嚴格分離」與「縮小核心攻擊面」。`copy_from_user`/`copy_to_user` 防止核心直接解引用使用者指標、KASLR 隨機化核心基址、SMEP/SMAP 阻止核心執行或存取使用者頁面、KPTI 隔離頁表，皆是縱深防禦。開發時應盡量減少向使用者開放的 ioctl 與 /proc 介面，並對所有輸入做大小與範圍檢查。

中階課程只要求理解概念與偵察方法，不要求實戰提權。實際核心漏洞利用（如提權 shellcode、繞過 SMEP 的 ROP）屬進階 R2xx 範圍，並需在隔離的 QEMU 環境中練習，切勿在實體主機上嘗試未知的核心模組。

本課不放挑戰密碼，不提供可直接用的攻擊腳本。

### 7. pwntools 實作範例框架

以下是以 pwntools 與 QEMU 核心除錯的骨架（概念驗證，請在隔離環境執行）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
# GDB 連線：target remote :1234（QEMU 啟動加 -s -S）
# io = gdb.debug('./chall', gdbscript='target remote :1234\n')
io.interactive()
```

實作時請依本課的漏洞類型替換：確認核心版本與保護（KASLR/SMEP/SMAP/KPTI）、找出 ioctl /proc 介面、在 QEMU/GDB 下觀察符號。務必在隔離的 QEMU 環境中練習，切勿在實體主機上嘗試未知的核心模組。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[← 上一課：P110 沙箱逃逸入門](lesson10.html) | [→ 下一課：P112 Pwn 賽題綜合](lesson12.html) | [回中階目錄](../pwn-r1.html)
