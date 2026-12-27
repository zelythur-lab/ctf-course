---
layout: page
title: "P208：沙箱逃逸深入"
---

### 1. 這課在做什麼

沙箱逃逸（Sandbox Escape）是指從受限制的執行環境中突破限制，存取作業系統或其他受保護資源的技術。沙箱廣泛應用於瀏覽器渲染程序、PDF 閱讀器、Office 宏、Java Applet、容器（Docker、containerd）與虛擬化環境，其目標是讓不可信程式碼在隔離環境中執行，即使被攻破也不會直接危及宿主系統。攻擊者通常先在沙箱內達成程式碼執行（RCE），再透過沙箱逃逸漏洞（如核心系統呼叫漏洞、IPC 弱點、檔案系統佈置錯誤或裝置節點存取）存取宿主。

這課講「為什麼」沙箱逃逸是進階 Pwn 的關鍵：現代瀏覽器與應用程式已採用多層沙箱（如 Chrome 的多處理架構、Site Isolation、Seccomp-BPF 過濾系統呼叫），單靠渲染程序 RCE 無法存取檔案或網路，攻擊者必須額外找到從沙箱內到宿主的提權路徑。沙箱逃逸的利用鏈較長，常需要結合記憶體漏洞（任意讀寫）、邏輯漏洞（路徑遍歷、符號鏈接竄改）與作業系統特定機制（如 Linux 的 /proc、/sys、裝置節點、seccomp 規則、容器逃逸的 cgroup/release_agent）。

實作環境建議：Linux 容器練習環境（Docker）、Seccomp-BPF 測試程式、核心模組漏洞練習題、工具用 strace、ltrace、GDB 與 pwntools。練習時可在權限較高的容器中進行，但不得攻擊真實生產環境。本課不放挑戰密碼，所有範例皆以練習環境為主。

### 2. 常見卡點

- Seccomp-BPF 會過濾系統呼叫，僅允許白名單中的呼叫（如 read、write、exit），攻擊者若想執行 execve 通常會被攔截，需尋找可繞過的系統呼叫（如 openat + readfile 讀取敏感檔案，或透過 ptrace 附加其他行程）。
- 容器逃逸常見路徑包括：掛載宿主 /proc 或 /sys（可透過 /proc/1/root 存取宿主根檔案系統）、可寫的 cgroup release_agent（可觸發宿主執行指令）、Docker 套接字（/var/run/docker.sock，可直接操控宿主 Docker daemon）、特權容器（--privileged 幾乎無隔離）。
- 瀏覽器沙箱透過 IPC 與瀏覽器主行程通訊，主行程有較高權限，若 IPC 介面有邏輯漏洞（如未驗證傳入的檔案描述符或記憶體位址），可從渲染程序影響主行程。
- ptrace 受 YAMA 限制（/proc/sys/kernel/yama/ptrace_scope），預設可能僅允許親子行程 ptrace，攻擊者需先取得同使用者行程或提權。
- file descriptor 傳遞（UNIX domain socket 的 SCM_RIGHTS）可讓沙箱內行程取得原本不該存取的檔案描述符，這是常見的沙箱配置錯誤利用點。

### 3. 實作步驟

1. 準備沙箱練習環境：Docker 容器、Seccomp-BPF 限制的行程，或練習用的核心模組漏洞。
2. 確認沙箱限制：`cat /proc/self/status` 看 Seccomp seccomp 欄位、`seccomp-tools` 分析 BPF 規則、`ls -l /var/run/docker.sock` 確認是否可存取 Docker 套接字、`cat /proc/sys/kernel/yama/ptrace_scope` 確認 ptrace 限制。
3. 在沙箱內達成程式碼執行（可搭配前面課程的 Pwn 漏洞），確認可執行任意指令但受限於沙箱（例如無法讀取 /etc/shadow，無法建立網路連線）。
4. 嘗試常見逃逸路徑：檢查 /proc 掛載情況（`mount | grep proc`）、檢查 cgroup 檔案寫入權限、檢查 /var/run/docker.sock、嘗試 ptrace 其他行程。
5. 根據環境選擇逃逸方式：若 /proc 掛載且可讀，透過 /proc/1/root/etc/shadow 讀取宿主敏感檔案；若 cgroup release_agent 可寫，寫入指令觸發宿主執行；若 docker.sock 可用，透過 Docker API 建立特權容器逃逸。
6. 驗證逃逸成功：在宿主系統上執行 `id`、`hostname` 或讀取宿主檔案，確認不再受沙箱限制。
7. 記錄完整攻擊鏈（RCE → 沙箱逃逸 → 存取宿主資源），並思考如何加強沙箱設定防止類似逃逸。

### 4. 作業清單

1. 建立一個 Docker 容器並啟用 Seccomp-BPF 限制，確認被阻擋的系統呼叫（如 execve）。
2. 在容器內撰寫簡單程式嘗試讀取宿主 /etc/shadow，記錄失敗原因。
3. 檢查容器內的 /proc 掛載情況，嘗試透過 /proc/1/root 存取宿主檔案系統。
4. 檢查 cgroup 檔案寫入權限，嘗試寫入 release_agent 觸發宿主指令執行（僅限練習環境）。
5. 若環境提供 Docker 套接字，練習透過 Docker API 建立容器並掛載宿主根目錄。
6. 撰寫短文（不超過 200 字）說明 Seccomp-BPF 如何限制系統呼叫，以及攻擊者可能的繞過思路。
7. 用 Python 或 Bash 整合逃逸步驟為自動化腳本，在練習容器中驗證。

### 5. 分級提示

提示一：Seccomp-BPF 會過濾系統呼叫，僅允許白名單中的呼叫，execve 常被攔截，可考慮用 openat/readfile 讀取敏感檔案代替直接執行。
提示二：容器若掛載宿主 /proc，可透過 /proc/1/root/... 存取宿主根檔案系統，這是常見的容器逃逸路徑。
提示三：可寫的 cgroup release_agent 會在 cgroup 任務結束時由宿主執行，寫入惡意指令可達成宿主程式碼執行。
提示四：Docker 套接字（/var/run/docker.soc）若在容器內可用，等同於給予容器對宿主 Docker daemon 的完整控制權。

<details><summary>參考作答（摺疊）</summary>

1. 用 `seccomp-tools` 或 `strace` 確認被阻擋的系統呼叫，execve 通常回傳 EPERM 或被殺死。
2. `mount | grep proc` 確認 /proc 是否掛載，若掛載宿主 /proc，`cat /proc/1/root/etc/shadow` 可讀取宿主密碼檔。
3. cgroup 路徑通常在 /sys/fs/cgroup/...，找到 release_agent 檔案後寫入 `/proc/self/exe` 或惡意腳本路徑，再觸發 cgroup 任務結束。
4. Docker 套接字可用 `docker` CLI 或直接透過 Unix socket 發送 HTTP API 請求，建立一個掛載宿主 `/` 的特權容器即可存取宿主檔案。
5. ptrace 受 YAMA 限制，檢查 /proc/sys/kernel/yama/ptrace_scope，值為 1 僅允許親子行程，值為 0 放寬限制。
6. file descriptor 傳遞可透過 UNIX domain socket 的 SCM_RIGHTS 將已開啟的檔案描述符從主行程傳給沙箱行程，若主行程未驗證即可濫用。
7. 腳本依序：檢查沙箱限制、嘗試 /proc/cgroup/docker.sock 等逃逸點、執行逃逸指令、在宿主驗證 `id` 與檔案存取。
</details>

### 完成前檢查清單

- 能說明 Seccomp-BPF 如何過濾系統呼叫
- 能找出常見的容器逃逸路徑（/proc、cgroup、Docker 套接字）
- 能在練習環境中達成沙箱逃逸並存取宿主資源
- 理解沙箱逃逸通常接在 RCE 之後，構成完整攻擊鏈

### 6. 補充概念與防禦思考

沙箱逃逸的防禦核心是「最小權限原則」與「深度防禦（Defense in Depth）”：沙箱應僅開啟必要的系統呼叫（Seccomp-BPF 白名單）、不應掛載不需要的宿主目錄（特別是 /proc、/sys、/dev）、Docker 套接字不應隨意掛載至容器、容器應以非 root 使用者執行、並啟用 User Namespace 將容器內 root 對應到宿主的非特權 UID。瀏覽器沙箱應將渲染程序與主行程嚴格隔離，IPC 介面需驗證所有傳入的檔案描述符與記憶體位址。

開發人員應避免在沙箱內執行不必要的特權操作，並定期審核沙箱設定（如 AppArmor、SELinux、seccomp 資訊檔案）。偵測工具如 Falco、Sysdig 與容器安全掃描可協助偵測異常的系統呼叫與逃逸行為，從偵測與回應層級降低沙箱逃逸的風險。

### 7. 實作範例框架

```bash
# 檢查 Seccomp 狀態（僅供練習環境）
cat /proc/self/status | grep Seccomp
# 檢查 Docker 套接字
ls -l /var/run/docker.sock
# 若 /proc 掛載宿主，嘗試讀取宿主檔案（僅供練習環境）
cat /proc/1/root/etc/hostname
# cgroup release_agent 逃逸範例（僅供練習環境，請勿用於生產環境）
echo "/tmp/payload" > /sys/fs/cgroup/memory/release_agent
```

此範例僁供架構參考，不包含任何挑戰密碼或 flag，實際逃逸路徑需依目標沙箱設定與環境重新確認。

---

[→ 下一課：P209 ROP鏈自動化](lesson9.html) | 
### 8. 與前後課的聯繫與學習建議

本課是沙箱逃逸的深入導論，介紹 Seccomp-BPF、容器逃逸路徑與沙箱設定錯誤利用。它通常作為 Pwn 攻擊鏈的最後一環：先在沙箱內達成 RCE（搭配前面課程的記憶體漏洞利用），再透過沙箱逃逸存取宿主。建議先掌握本課的 Seccomp 分析、cgroup 與 /proc 逃逸思路，再學習更複雜的瀏覽器沙箱逃逸或核心逃逸。實作時務必僅在授權的練習環境中進行，嚴禁對未授權的生產系統進行沙箱逃逸測試。

[回中階目錄](../pwn-r1.html)
