---
layout: page
title: "P110：沙箱逃逸入門"
---

### 1. 這課在做什麼

沙箱（sandbox）是為了限制程式能做什麼，常見於比賽 pwn 題與瀏覽器、PDF 閱讀器等軟體：即使你取得了控制流（例如彈出 shell），沙箱也可能阻止你執行 `system`、`execve`、`open("/flag")` 或建立網路連線。沙箱逃逸（sandbox escape）是指在受限環境中，找到繞過這些限制、執行禁止操作的方法。

這課講為什麼沙箱逃逸不再是單純「蓋回傳位址」，而是需要理解限制機制與攻擊面：seccomp-BPF 過濾系統呼叫（只允許特定 syscall）、AppArmor/SELinux 限制檔案系統存取、chroot/containers 限制可見路徑、ptrace 被停用阻止除錯。常見逃逸思路包括：利用被允許的 syscall 組合達成目標（如只允許 `read`/`write`/`openat` 時，用 `openat` 讀取 flag 並 `write` 輸出）、透過 `/proc/self/fd` 或已開啟的檔案描述符繞過路徑限制、利用 setuid 二進制或核心漏洞提權（與 P111 相關）。

這課只做入門，重點在於辨識「什麼被擋」與「什麼還開著」，不放挑戰密碼，也不提供具體比賽逃逸方式。

### 2. 常見卡點

- seccomp 攔截的是系統呼叫，不是一般函式；`system()` 內部會呼叫 `execve`，若 `execve` 被擋，`system` 同樣失敗。
- 若 `open` 被擋但 `openat` 允許，可用 `openat(AT_FDCWD, 路徑, 旗標)` 達成相同效果；若路徑本身被限制，找程式已開啟的 fd。
- 沙箱逃逸的第一步不是找漏洞，而是搞清楚「什麼被允許」，以允許的 syscall 組合達成目標，常比尋找核心漏洞更直接。
- 取得 shell 需 `execve`；若沙箱擋 `execve`，即使控制流被劫持也只能執行現有程式碼或允許的 syscall，無法彈出互動式 shell。

### 3. 實作步驟

1. 偵察：確認程式是否在沙箱內執行，常見線索有 `seccomp` 規則、`prctl(PR_SET_SECCOMP)`、AppArmor 設定、Docker/container 環境、`/proc/self/status` 的 Seccomp 欄位。
2. 找出被限制的系統呼叫：若能讀取二進制，找 `seccomp` 初始化碼或 `BPF` 規則；若只能黑盒測試，嘗試常見 syscall（`execve`、`system`、`open`、`socket`）看哪些會被殺掉（通常回 `SIGSYS`）。
3. 確認仍被允許的 syscall：許多沙箱允許 `read`、`write`、`openat`、`fstat`、`mmap`、`exit` 等；以這些為基礎規劃後續操作。
4. 尋找可用的檔案描述符（fd）：程式可能已開啟 flag 檔案、socket 或目錄 fd，透過 `/proc/self/fd/<n>` 或直接操作該 fd 即可讀取，不需再 `open` 受限路徑。
5. 構造允許的 syscall 序列：例如 `openat(AT_FDCWD, "/flag", O_RDONLY)` → `read(fd, buf, size)` → `write(1, buf, size)`，全部都在允許清單內即可繞過。
6. 若目標是執行命令而非讀檔，檢查是否允許 `execve` 或 `execveat`；若都不允許，逃逸到「執行任意命令」可能不可行，需轉而讀取敏感資料或利用其他通路。
7. 在受限環境下測試：用 `strace`（若允許）或觀察程式退出訊號確認哪個 syscall 被攔截，再調整 payload。

### 4. 作業清單

1. 撰寫一個以 seccomp 限制只允許 `read`、`write`、`exit` 的練習程式，嘗試呼叫 `execve` 觀察被 `SIGSYS` 終止。
2. 修改練習程式，加入允許 `openat`，練習用 `openat` + `read` + `write` 讀取一個測試檔案並輸出。
3. 在 container 或受限環境下，列出 `/proc/self/fd` 並嘗試透過已開啟 fd 讀取內容。
4. 撰寫一份沙箱限制檢查清單：哪些 syscall 被擋、哪些允許、檔案系統可見路徑、網路是否可用。
5. 嘗試用僅允許的 syscall 組合達成「讀取 /etc/hostname 並輸出」等非 flag 目標，驗證逃邏輯。
6. 撰寫短文說明 seccomp-BPF 與 AppArmor/SELinux 的差別，以及為什麼「取得 shell」不等於「沙箱逃逸成功」。

### 5. 分級提示

提示一：seccomp 攔截的是系統呼叫，不是一般函式；`system()` 內部會呼叫 `execve`，若 `execve` 被擋，`system` 同樣失敗。
提示二：若 `open` 被擋但 `openat` 允許，可用 `openat(AT_FDCWD, 路徑, 旗標)` 達成相同效果；若路徑本身被限制，找程式已開啟的 fd。
提示三：沙箱逃逸的第一步不是找漏洞，而是搞清楚「什麼被允許」，以允許的 syscall 組合達成目標，常比尋找核心漏洞更直接。

<details><summary>參考作答（摺疊）</summary>

1. `strace` 或 Seccomp 工具可顯示被攔截的 syscall 回 `SIGSYS`，程式通常會以該訊號終止。
2. 允許的讀檔序列：`fd = openat(AT_FDCWD, "/flag", O_RDONLY, 0); read(fd, buf, 0x100); write(1, buf, 0x100);`，三個 syscall 若都在白名單即可成功。
3. `/proc/self/fd` 下是程式已開啟檔案的符號連結，讀取對應 fd 可繞過再次 `open` 路徑的限制。
4. 檢查清單應包含：seccomp 允許清單、AppArmor/SELinux 模式、可見檔案系統根、網路 socket 限制、ptrace 是否可用。
5. 取得 shell 需 `execve`；若沙箱擋 `execve`，即使控制流被劫持也只能執行現有程式碼或允許的 syscall，無法彈出互動式 shell。
6. seccomp-BPF 在核心層過濾 syscall，AppArmor/SELinux 則在路徑、能力、行為層施加強制存取控制，兩者可並用。
</details>

### 完成前檢查清單

- 能辨識程式是否在 seccomp 或其他沙箱限制下執行
- 列出目標環境允許與禁止的主要系統呼叫
- 成功用僅允許的 syscall 組合讀取並輸出一個測試檔案
- 理解「取得控制流」與「沙箱逃逸」是兩個不同目標

### 6. 補充概念與防禦思考

沙箱防禦的設計原則是「最小權限」：只開啟程式確實需要的系統呼叫與檔案路徑，其餘全部封鎖。seccomp-BPF 在核心層過濾 syscall、AppArmor/SELinux 在路徑與能力層施加強制存取控制、chroot/container 限制可見檔案系統，三者可並用形成縱深防禦。

從攻擊者角度，沙箱逃逸的第一步永遠是搞清楚「什麼被允許」，以允許的 syscall 組合達成目標，常比尋找核心漏洞更直接。中階課程著重在「辨識限制與找出允許的 syscall 序列」，深入的核心逃逸與瀏覽器沙箱繞過留到進階課程。

本課不放挑戰密碼，也不提供具體比賽逃逸方式。

### 7. pwntools 實作範例框架

以下是以 pwntools 撰寫沙箱內受限 syscall 序列的骨架（以本地練習程式為例）：

```python
from pwn import *
context(log_level='debug', arch='amd64')
io = process('./chall')
# 僅使用允許的 syscall 組合：openat -> read -> write
# io.sendline(...) 傳入對應的 shellcode 或參數
io.interactive()
```

實作時請依本課的漏洞類型替換：先偵察允許與禁止的 syscall、找出已開啟的 fd、構造 openat/read/write 序列讀取測試檔案。務必先在本地驗證再送遠端。此範例僅供架構參考，不包含任何挑戰密碼或 flag。

---

[← 上一課：P109 shellcode 撰寫](lesson9.html) | [→ 下一課：P111 核心漏洞概念](lesson11.html) | 
### 8. 與前後課的聯繫與學習建議

本課討論「取得控制流後仍受限於沙箱」的問題，與 P109 shellcode / P103 ret2libc 形成對比：即使劫持控制流，若 seccomp 擋了 `execve`，也無法彈出互動式 shell，只能用允許的 syscall 讀取資料。後續 P112 綜合題中常出現開啟 seccomp 的題目，需先辨識允許與禁止的 syscall，再構造 openat/read/write 序列。建議先在受限環境下用 `strace` 確認哪些 syscall 被攔截，再規劃逃邏輯。

[回中階目錄](../pwn-r1.html)
