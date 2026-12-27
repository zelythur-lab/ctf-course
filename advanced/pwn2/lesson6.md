---
layout: page
title: "P206：ARM pwn"
---

### 1. 這課在做什麼

ARM Pwn 是針對 ARM 架構（常見於嵌入式裝置、行動電話、物聯網與伺服器處理器）二進制程式的漏洞利用技術。與 x86-64 不同，ARM 採用載入/存取（Load/Store）架構，只有 load/store 指令能存取記憶體，運算指令皆在暫存器間進行；ARM 使用固定長度指令（ARM32 為 4 位元組、Thumb2 為 2 或 4 位元組），並採用條件執行（Condition Codes）與連結暫存器（LR）管理函式呼叫。嵌入式裝置常開啟較少保護（NX、ASLR、Stack Canary 可能皆未開啟），但也有 TrustZone、MMU 權限與指令集切換（ARM/Thumb）等額外考量。

這課講「為什麼」ARM Pwn 需要獨立學習：ARM 的呼叫約定（Calling Convention）與 x86-64 顯著不同，前四個參數透過 r0–r3 傳遞，其餘經堆疊；函式返回位址存於 LR（r14），進入子函式時需將 LR 推入堆疊，返回時從 PC 恢復。ARM 的系統呼叫透過 svc 指令觸發（r0 為系統呼叫號），與 Linux x86-64 的 syscall 指令不同。ROP 鏈在 ARM 上也不同，因為指令長度固定且不存在 x86 的變長指令對齊問題，但 Thumb 模式下位址最低位元需設為 1 表示為 Thumb 指令。

實作環境建議：ARM32 或 AArch64 ELF、QEMU 模擬（qemu-arm / qemu-aarch64）、關閉 ASLR 與 NX 先練手、工具用 pwntools、GDB/GEF 與 qemu-arm 的 gdbstub。本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- ARM 函式呼叫約定：前四個參數經 r0–r3，返回值在 r0，函式返回位址在 LR，需將 LR 儲存到堆疊以支援巢狀呼叫，溢位時若未正確覆寫 LR 與 PC 會導致無法控制流。
- ARM 與 Thumb 指令集切換：BX/BLX 指令根據目標位址最低位元決定切換模式（Thumb 為 1），ROP gadget 的位址在 Thumb 模式下需 +1，否則會因模式不符導致未定義指令錯誤。
- AArch64 與 ARM32 註冊集與呼叫約定不同（AArch64 使用 x0–x7 傳參，sp 必須 16 位元組對齊），不能直接套用 ARM32 的 exploit。
- 嵌入式裝置常沒有標準 libc 或使用 uClibc / musl，ret2libc 需先確認目標 libc 版本與符號。
- 部分 ARM 處理器啟用 XN（Execute Never）與 PXN（Privileged Execute Never）權限，阻止執行資料頁面，需用 ROP 繞過。

### 3. 實作步驟

1. 準備 ARM32 或 AArch64 練習二進制，確認可透過 QEMU 執行（`qemu-arm ./chall` 或 `qemu-aarch64 ./chall`）。
2. 偵察保護機制：`checksec --file=chall` 確認 NX、PIE、Stack Canary、RELRO，`file chall` 確認架構（ARM/AArch64）與位元。
3. 在 QEMU 下用 GDB 連線（`qemu-arm -g 1234 ./chall`），下斷點於 main 與易受攻擊函式，觀察 r0–r3、sp、lr、pc 暫存器。
4. 找出溢位偏移：用 cyclic 產生模式輸入，崩潰時查看 pc 與 lr 的值，確認需要多少位元組才能覆寫返回位址。
5. 構造 ARM ROP 鏈：尋找可用的 gadget（如 `pop {r0, r1, r2, r3, pc}`），將參數載入暫存器並跳轉到 system 或一連串 gadget。
6. 若目標為 Thumb 模式，記得將 gadget 位址最低位元設為 1（例如 0x12345679 表示 Thumb 模式的 0x12345678）。
7. 在 QEMU 中驗證控制流如預期跳轉，確認無誤後可嘗試開啟 NX/ASLR 的較困難環境。

### 4. 作業清單

1. 撰寫一個 ARM32 易受攻擊的 C 程式，編譯為 ARM ELF，找出堆疊溢位與返回位址的偏移。
2. 在 QEMU + GDB 中觀察函式呼叫時 r0–r3、lr、pc 的變化，確認 ARM 呼叫約定。
3. 用 `objdump -d` 尋找可用的 ARM ROP gadget（如 pop {pc}、pop {r0, pc}、blx 指令）。
4. 撰寫 ARM ROP 腳本，將 r0 設為 "/bin/sh" 字串位址並呼叫 system。
5. 若開啟 NX，改用 ret2libc：洩漏 libc 位址後計算 system 與 "/bin/sh" 在 libc 中的偏移。
6. 練習 Thumb 模式下的 ROP，確認 gadget 位址最低位元需設為 1。
7. 用 pwntools 將上述步驟整合為自動化腳本，在 QEMU 中驗證。

### 5. 分級提示

提示一：ARM 前四個參數經 r0–r3 傳遞，返回值在 r0，函式返回位址在 LR（r14），溢位需同時控制 LR 與 PC。
提示二：Thumb 模式下，gadget 位址最低位元必須為 1，BX/BLX 會根據此位元切換 ARM/Thumb 模式。
提示三：ARM ROP 常見 gadget 為 `pop {r0, r1, r2, r3, pc}`，可一次載入四個參數與返回位址。
提示四：AArch64 與 ARM32 註冊與呼叫約定不同，AArch64 使用 x0–x7 傳參，sp 需 16 位元組對齊。

<details><summary>參考作答（摺疊）</summary>

1. 編譯命令：`arm-linux-gnueabi-gcc -static -o vuln vuln.c`，用 cyclic 找到覆寫 lr 與 pc 所需的位元組數。
2. ARM 函式進入時常見 `push {r4, lr}`，返回時 `pop {r4, pc}`，溢位時覆寫 pc 即可控制下一個執行位址。
3. 常見 gadget：`pop {r0, r1, r2, r3, pc}`（r0–r3 為參數，pc 為下一個 gaget），或 `mov r0, sp; blx r3` 等。
4. 找到 libc 中 "/bin/sh" 字串與 system 地址，構造 `pop {r0, pc} + binsh_addr + system_addr` 即可。
5. Thumb 模式位址 +1：若 gadget 在 0x08001234，ROP 鏈中應寫入 0x08001235。
6. AArch64 使用 `stp x29, x30, [sp, #-16]!` 儲存 frame pointer 與 link register，返回時 `ldp x29, x30, [sp], #16; ret`。
7. pwntools 腳本：`context(arch='arm', os='linux')`，`io = process(['qemu-arm', './chall'])`, payload 組裝後 `io.sendline(payload); io.interactive()`。
</details>

### 完成前檢查清單

- 能在 QEMU + GDB 中觀察 ARM 暫存器（r0–r3、lr、pc、sp）
- 能找出 ARM 堆疊溢位的返回位址偏移
- 能構造包含 pop {r0, pc} 的 ARM ROP 鏈
- 理解 Thumb 模式下 gadget 位址需 +1 的原因

### 6. 補充概念與防禦思考

ARM 嵌入式裝置常直接執行原始二進制而無作業系統保護（Bare Metal），或使用較舊的 Linux 核心，NX、ASLR、Stack Canary 可能皆未開啟，這使得 ARM Pwn 在 CTF 與實際裝置安全評估中都很常見。但現代行動電話與伺服器處理器（如 Apple M 系列、Qualcomm、AWS Graviton）已啟用 PAN（Privileged Access Never）、BTI（Branch Target Identification）、PAC（Pointer Authentication Code）與 MTE（Memory Tagging Extension），顯著提高 ARM exploit 的難度。

防禦方面，開發人員應啟用 NX（XN/PXN）、ASLR、Stack Canary 與 Full RELRO，並在編譯時啟用 CFI 與 _FORTIFY_SOURCE。對於嵌入式裝置，應關閉不需要的除錯介面（JTAG/UART）、對韌體進行簽名驗證，並定期更新核心與函式庫。偵測工具如 QEMU 的使用者模式模擬與 AddressSanitizer 可協助在開發階段找出 ARM 二進制的記憶體漏洞。

### 7. pwntools 實作範例框架

```python
from pwn import *
context(log_level='debug', arch='arm', os='linux')
# ARM32 QEMU 範例
io = process(['qemu-arm', './chall'])
# io = remote(host, port)
# 第一階段：找出溢位偏移，覆寫 lr 與 pc
offset = 44  # 依實際二進制調整
payload = b"A"*offset
# pop {r0, pc} gadget，r0 = "/bin/sh" 位址，pc = system 位址
gadget = p32(0x00010234 | 1)  # Thumb 模式需 | 1
binsh = p32(0x00020000)
system = p32(0x00010000)
payload += gadget + binsh + system
io.sendline(payload)
io.interactive()
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際偏移、gadget 與 libc 位址需依目標 ARM 二進制重新確認。

---

[→ 下一課：P207 Windows pwn概念](lesson7.html) | 
### 8. 與前後課的聯繫與學習建議

本課是 ARM 架構 Pwn 的入門，介紹 ARM/Thumb 指令集、呼叫約定與 ROP 鏈構造。後續課程可延伸到 AArch64（64 位元 ARM）、TrustZone 與行動電話韌體安全。建議先徹底掌握本課的 ARM 暫存器使用、pop {pc} ROP 與 Thumb 位址規則，再進入較複雜的 ARM exploit，因為指令集差異會導致 x86-64 的經驗無法直接套用。實作時務必先在 QEMU 中驗證，確認 gadget 與偏移正確後再嘗試實體裝置。

[回中階目錄](../pwn-r1.html)
