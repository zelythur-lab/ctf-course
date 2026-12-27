---
layout: page
title: "F104：惡意程式行為分析"
---

# F104：惡意程式行為分析

## 為什麼要學這一課

找到惡意檔案只是第一步，了解它執行後做了什麼才是取證核心：它開了什麼連線、寫了什麼註冊表、排程了什麼工作、竊取了哪些檔案。這些行為直接對應 IOC（入侵指標），也是 CTF 惡意程式題與實-world 事件應變的共同基礎。

中階行為分析結合靜態（PE 結構、字串、匯入表）與動態（監控檔案、註冊表、網路、行程）兩個層面，不要求你逆向整個惡意程式，但要能在受控環境中快速萃取出可動用的取證線索。

## 實作步驟

### 步驟 1：建立安全分析環境
永遠不要在實體主機執行未知樣本。使用隔離的虛擬機，網路採 NAT 與流量攔截（如 Wireshark / INetSim），快照備份以便隨時還原。

```bash
# 確認樣本雜湊，避免誤傳
sha256sum sample.exe
```

### 步驟 2：靜態初探（不執行樣本）
```bash
# 檔案類型與雜湊
file sample.exe

# 可讀字串（網域、IP、URL、註冊表路徑）
strings -n 6 sample.exe | grep -iE "http|exe|dll|reg|cmd|ftp|powershell"

# PE 結構與匯入函式
pefile -i sample.exe   # 或用 PE-bear / PE Studio / Detect It Easy
```
關注 `CreateRemoteThread`, `VirtualAllocEx`, `WriteProcessMemory`, `InternetOpen`, `RegSetValueEx` 等可疑匯入，以及字串中的 C2 網域與可執行檔名稱。

### 步驟 3：動態監控行程與檔案
Windows 端用 Process Monitor (Procmon) 過濾樣本 PID，記錄檔案、註冊表、行程、網路事件；Linux 端用 `strace` 與 `inotifywait`。

```bash
# Linux 範例：追蹤系統呼叫
strace -f -e trace=openat,connect,execve -o trace.log ./sample

# 監控指定目錄變動
inotifywait -m -r /tmp /home/user
```

### 步驟 4：觀察網路行為
將樣本放在受控網路，用 Wireshark 擷取封包，觀察它是否發出 DNS 查詢、HTTP 請求、或建立不尋常的 TCP 連線。與上一課的流量分析方法對照。

### 步驟 5：萃取 IOC 與撰寫報告
整理以下項目：
- 檔案雜湊（MD5/SHA1/SHA256）
- 可疑字串（網域、IP、URL）
- 修改或建立的檔案路徑
- 寫入的註冊表機碼（如 Run 鍵持久化）
- 建立的行程與父子關係
- 網路連線目的 IP 與埠

## 作業清單

- [ ] 計算樣本 SHA256 雜湊並以 `file` 辨認類型
- [ ] 用 `strings` 找出至少 3 個可疑網域 / IP / URL
- [ ] 用 PE 檢視工具列出 3 個可疑匯入函式並說明用途
- [ ] 用 `strace` / Procmon 記錄樣本執行時的檔案與網路事件
- [ ] 整理一份 IOC 清單（雜湊、網域、IP、檔案路徑、註冊表機碼）
- [ ] 撰寫一頁行為分析報告：惡意程式做了什麼、如何持久化、如何外連

## 分級提示與摺疊答案

<details>
<summary>初級：strings 找出太多雜訊，該怎麼篩</summary>
以 `grep -iE "http|https|ftp|\.exe|\.dll|reg|cmd|powershell|\\.\\"` 縮網址、可執行檔、註冊表與命令列關鍵字；再排除明顯的編譯器常數與版本字串。
</details>

<details>
<summary>中級：如何判斷樣本是否有持久化機制</summary>
檢查是否寫入 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`、`HKLM\...\Run`、排程工作（SchTasks）、啟動資料夾，或建立 Windows 服務；Linux 則查 crontab、systemd unit、`/etc/rc.local`、bashrc。
</details>

<details>
<summary>高級：樣本偵測到虛擬機就不執行，該怎麼辦</summary>
查看是否檢查 VBox/VMware 驅動、MAC 位元組前綴、螢幕解析度、處理器數目、用戶名稱（sandbox、user、 malware）；可修改 VM 設定或用反反偵測外掛，但實戰中更常改用沙箱（如 Cuckoo、Any.Run）紀錄行為。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. SHA256：`a1b2c3...`，`file` 顯示 PE32+ GUI Windows 應用程式。
2. `strings` 找到 `http://203.0.113.99/upd.exe`、`HKLM\...\Run\WinUpdate`、`powershell -enc`。
3. PE 匯入：`InternetOpenA`, `WriteProcessMemory`, `RegSetValueExA`, `CreateRemoteThread`。
4. Procmon 顯示樣本將自身複製到 `%AppData%\svchost.exe` 並寫入 Run 鍵。
5. Wireshark 顯示樣本 DNS 查詢 `203.0.113.99` 並 POST 系統資訊至 `/upd.exe`。
6. IOC 清單：雜湊、網域 `203.0.113.99`、檔案 `%AppData%\svchost.exe`、註冊表 Run 機碼。
</details>

---

## 相關工具速查

- PE-bear / PE Studio / Detect It Easy：PE 結構與匯入函式檢視
- pefile：Python PE 解析
- Process Monitor：檔案、註冊表、行程、網路事件監控
- strace / inotifywait：Linux 系統呼叫與檔案變動追蹤
- Wireshark / INetSim：樣本網路行為觀察

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)