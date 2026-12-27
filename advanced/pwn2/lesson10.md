---
layout: page
title: "P210：符號執行angr"
---

### 1. 這課在做什麼

符號執行（Symbolic Execution）是一種程式分析技術，不使用具體輸入值執行程式，而是將輸入視為「符號變數」，讓程式沿著所有可能的控制流路徑前進，並用約束求解器（SMT Solver，如 Z3）計算出能到達特定目標（例如呼叫 system、繞過登入檢查）的具體輸入值。angr 是 Python 撰寫的二進制分析框架，整合了符號執行、控制流圖（CFG）、資料流分析與 exploit 生成，廣泛用於 CTF Pwn 與漏洞自動化分析。

這課講「為什麼」符號執行對 Pwn 有價值：傳統動態分析只能探索一條執行路徑，符號執行則能一次探索數千條路徑，自動找到觸發漏洞所需的輸入（例如溢位長度、格式化字串 payload、越界索引），或直接產生達到目標函式的輸入。在 CTF 中，符號執行可用於自動化尋找 win 函式的輸入、尋找溢位偏移、產生格式化字串漏洞 payload，甚至協助構造 ROP 鏈的參數。但符號執行也有路徑爆炸（Path Explosion）問題，分支過多時狀態數會急劇成長，需搭配探索策略（如探索目標地址、避免崩潰地址）與狀態合併（Merging）來控制。

實作環境建議：Linux ELF（32/64 位元）、Python 3 與 angr、補充工具 claripy（約束求解）與 cle（載入器），關閉 ASLR 先練手。angr 安裝相對複雜，建議使用官方 Docker 鏡像（angr/angr）或虛擬環境。本課不放挑戰密碼，所有範例皆以練習二進制為主。

### 2. 常見卡點

- 路徑爆炸：程式分支越多，符號狀態數越快成長，可能導致記憶體耗盡或無法在合理時間內完成，需設定探索目標（find）與避免地址（avoid）來剪枝。
- 未解析的系統呼叫與函式：angr 預設對未知函式建立 Stub（Stub 會回傳符號值），但若程式依賴具體系統呼叫行為（如 read、write、mmap），符號執行可能無法正確模擬，需使用 SimProcedure 或 Hook 處理。
- 基址與 PIE/ASLR：PIE 二進制的程式碼位址隨機化，符號執行產生的輸入若含絕對位址（如 ROP 鏈地址）在遠端會失敗，需先處理位址洩漏或針對非 PIE 區塊操作。
- 複雜迴圈與遞迴：符號執行進入未界線的迴圈時可能無限展開，需設定最大探索深度或使用迴圈展開上限（unrolling limit）。
- 約束求解效能：Z3 求解器對複雜約束（如大量位向量運算、非線性關係）可能很慢，需簡化約束或手動指定關鍵變數。

### 3. 實作步驟

1. 安裝 angr：建議使用 `angr/angr` Docker 鏡像，或在 Python 虛擬環境安裝 `angr` 與 `angr-rop`，確認可匯入 `angr`。
2. 載入二進制：`proj = angr.Project('./chall', load_options={'auto_load_libs': False})`，若需 libc 符號可開啟 auto_load_libs 或手動載入 libc。
3. 建立入口狀態：`state = proj.factory.entry_state()`，對需要特定輸入長度的程式可用 `proj.factory.full_init_state(args=['./chall', sym_arg])` 將參數設為符號。
4. 建立模擬管理器：`simgr = proj.factory.simulation_manager(state)`，設定探索目標與避免地址：`simgr.explore(find=0x401234, avoid=0x401567)`。
5. 檢視找到的狀態：`simgr.found[0]`，用 `state.posix.dumps(0)` 或 `state.solver.eval(sym_arg, cast_to=bytes)` 取得具體輸入值。
6. 若目標是溢位漏洞，符號執行可自動找出導致 EIP/RIP 被控制的輸入長度與內容；若目標是格式化字串，可找出讓程式印出記憶體內容的 payload。
7. 在本地驗證輸入：將符號執行產生的輸入送入 `process('./chall')`，確認程式如預期進入目標分支或觸發漏洞。

### 4. 作業清單

1. 撰寫一個含簡單密碼檢查的 C 程式，用 angr 自動找出能讓程式印出「成功」的輸入。
2. 設定 find 地址為 win 函式、avoid 地址為 exit 或錯誤處理，讓 angr 自動產生達到 win 的輸入。
3. 用 angr 找出堆疊溢位導致返回位址被控制的輸入長度（觀察 crash 狀態的堆疊）。
4. 搭配 claripy 撰寫自定義約束，例如限制輸入長度不超過 64 位元組、不含特定字元。
5. 用 SimProcedure Hook 掉 read/write，讓符號執行能正確處理輸入輸出。
6. 撰寫短文（不超過 200 字）說明路徑爆炸問題與兩種削減方法。
7. 用 angr 產生 exploit 輸入後，用 pwntools 在本地二進制上驗證。

### 5. 分級提示

提示一：符號執行將輸入視為符號變數，沿著所有控制流路徑展開，並用 Z3 求解器找出能到達目標地址的具體輸入。
提示二：路徑爆炸是符號執行最大難題，可透過設定 find（目標地址）與 avoid（避免地址）來剪枝，只探索相關路徑。
提示三：angr 對未知函式預設建立 Stub，若程式依賴 read/write 等系統呼叫，需用 SimProcedure 或 Hook 補足模擬行為。
提示四：PIE/ASLR 讓絕對位址隨機化，符號執行產生的含位址輸入（如 ROP 鏈）在遠端可能失敗，需先處理位址洩漏或針對非 PIE 區塊操作。

<details><summary>參考作答（摺疊）</summary>

1. 建立符號參數：`sym_arg = claripy.BVS('sym_arg', 8*64)`，`state = proj.factory.full_init_state(args=['./chall', sym_arg])`，設定 find=win_addr，避免=err_addr。
2. `simgr.explore(find=0x4011b6, avoid=0x4011c0)`，找到後用 `simgr.found[0].posix.dumps(1)` 取得輸出，`simgr.found[0].solver.eval(sym_arg, cast_to=bytes)` 取得輸入。
3. 觀察 crash 狀態的堆疊（`state.regs.rsp` 與 `state.memory.load`），確認返回位址被符號值覆寫的位移，即為溢位偏移。
4. 加入約束：`state.solver.add(sym_arg.length <= 64)` 或排除特定位元組：`state.solver.add(sym_arg.chop(8)[i] != 0x00)`。
5. Hook 範例：`proj.hook_symbol('read', my_read_proc)`，`my_read_proc` 為 SimProcedure 子類別，模擬 read 將符號資料寫入緩衝區。
6. 路徑爆炸削減：設定 find/avoid 縮小探索範圍；使用 `simgr.merge()` 合併相似狀態；限制 `maxstep` 與迴圈展開上限。
7. 驗證：`io = process('./chall')`, `io.sendline(angr_input)`, `io.interactive()`，確認進入目標分支。
</details>

### 完成前檢查清單

- 能安裝並載入 angr 專案，建立符號入口狀態
- 能設定 find/avoid 地址並使用 simulation_manager 探索路徑
- 能從 found 狀態取得具體輸入值並用 pwntools 驗證
- 理解路徑爆炸與 SimProcedure Hook 的基本概念

### 6. 補充概念與防禦思考

符號執行雖強大，但並非萬能：路徑爆炸讓大型程式難以完全探索、未解析的系統呼叫與原生函式會減少模擬準確性、PIE/ASLR 讓產生的絕對位址輸入難以直接用於遠端 exploit、且 Z3 對複雜約束的求解可能很慢。在實戰中，符號執行常與模糊測試（Fuzzing）結合（如 AFL 與 angr 的接口），用模糊測試快速覆蓋常見路徑，用符號執行攻破特定分支或產生 exploit 輸入。

防禦方面，開發人員難以直接防禦符號執行本身（它是分析工具而非攻擊載體），但可透過程式碼混淆、控制流展平（Control Flow Flattening）與反符號執行技術增加分析難度。更重要的是採用安全編碼：嚴格驗證所有使用者輸入、避免危險函式（gets、strcpy、sprintf）、開啟編譯器保護（Stack Canary、NX、ASLR、RELRO、CFI），從根源上減少符號執行能找到的可利用漏洞。

### 7. angr 實作範例框架

```python
import angr, claripy
from pwn import *
context(log_level='debug', arch='amd64')
proj = angr.Project('./chall', load_options={'auto_load_libs': False})
sym_arg = claripy.BVS('sym_arg', 8 * 64)
state = proj.factory.full_init_state(args=['./chall', sym_arg])
simgr = proj.factory.simulation_manager(state)
simgr.explore(find=0x4011b6, avoid=0x4011c0)
if simgr.found:
    found = simgr.found[0]
    payload = found.solver.eval(sym_arg, cast_to=bytes)
    print('Payload:', payload)
    io = process('./chall')
    io.sendline(payload)
    io.interactive()
else:
    print('No path found')
```

此範例僅供架構參考，不包含任何挑戰密碼或 flag，實際 find/avoid 地址與符號變數長度需依目標二進制重新確認。

---

[→ 下一課：P211 模糊測試AFL](lesson11.html) | 
### 8. 與前後課的聯繫與學習建議

本課是符號執行的導論，介紹 angr 框架、Z3 約束求解與 simulation_manager 探索路徑。它與 P209 ROP 鏈自動化相輔相成：符號執行可自動找到觸發漏洞的輸入，ROP 自動化則負責將漏洞轉為 exploit。後續 P211 模糊測試（AFL）則是另一種自動化尋漏方式，與符號執行可結合使用（先 AFL 快速覆蓋路徑，再 angr 攻破困難分支）。建議先徹底掌握本課的 find/avoid 探索與輸出擷取，再嘗試更複雜的符號 exploit 生成。

[回中階目錄](../pwn-r1.html)
