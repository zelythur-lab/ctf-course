---
layout: page
title: "F105：登錄檔鑑識"
---

# F105：登錄檔鑑識

## 為什麼要學這一課

Windows 事件記錄檔（Event Log）是入侵調查中最豐富的證據來源：登入登出、處理程序建立、服務安排、權限提昇、驅動程式載入、甚至記錄被清除的動作，都會留下事件 ID 與時間戳。中階取證必須能從 EVTX 檔案中重建攻擊敘事，找出「誰、何時、從哪裡、做了什麼」。

CTF 登錄檔題常給 `Security.evtx`、`System.evtx`、`Application.evtx` 與 Sysmon 記錄，要求從中找出登入失敗暴力破解、異常處理程序、惡意服務或記錄清除事件。

## 實作步驟

### 步驟 1：找出記錄檔位置
Windows 事件記錄通常在：
```
C:\Windows\System32\winevt\Logs\
Security.evtx
System.evtx
Application.evtx
Sysmon.evtx（若安裝 Sysmon）
```
Linux 則在 `/var/log/`（auth.log, syslog, kern.log, nginx/Apache access.log 等），本課以 Windows EVTX 為主，概念可對照。

### 步驟 2：用 evtxdump / 事件檢視器匯出
```bash
# 將 EVTX 轉為 JSON / XML 方便用 grep 處理
python3 -m evtx_dump Security.evtx > security.json

# 或用 wevtutil（Windows 端）
wevtutil epl Security C:\export\Security.evtx
```

### 步驟 3：關鍵事件 ID 與欄位
```bash
# 常見 Windows 安全事件
# 4624：成功登入      4625：登入失敗
# 4688：新處理程序建立 4672：特殊權限指派給新登入
# 1102：記錄檔被清除  7045：服務安裝
# 1100：記錄檔啟動     1101：記錄檔關閉

grep -E '"EventID": (4624|4625|4688|4672|1102|7045)' security.json
```
重點欄位：`TargetUserName`、`IpAddress`、`ProcessName`、`CommandLine`、`ServiceName`、`LogonType`（3=網路，10=遠端桌面）。

### 步驟 4：重建登入與提權時間線
```bash
# 找出所有登入失敗與其後的成功登入（暴力破解後突破）
grep -B2 -A2 '4625' security.json | grep -E '4625|4624|IpAddress|TargetUserName'

# 找出異常處理程序（cmd.exe、powershell、 rundll32）
grep -iE 'cmd|powershell|rundll32|mshta' security.json
```

### 步驟 5：偵測記錄操縱與空檔
1102 事件記錄「稽核記錄已被清除」，若接著空白區間過長，代表攻擊者可能清除證據。Sysmon 的 ProcessCreate 與 NetworkConnect 可補足傳統事件記錄的細節。

## 作業清單

- [ ] 匯出 Security.evtx 為 JSON，找出所有 4624 / 4625 登入事件
- [ ] 找出登入來源 IP 與對應 LogonType（區分本地與遠端）
- [ ] 找出 4688 中建立的可疑處理程序（cmd / powershell / rundll32）
- [ ] 找出 7045 安裝的服務與 1102 清除記錄事件
- [ ] 將 4624、4625、4688、7045、1102 依時間排序，畫出攻擊時間線
- [ ] 撰寫一頁登錄檔分析報告：攻擊路徑、涉及帳號、來源 IP、關鍵事件 ID

## 分級提示與摺疊答案

<details>
<summary>初級：JSON 欄位太巢狀，怎麼快速找 EventID</summary>
用 `grep -E '"EventID": [0-9]+'` 先篩事件 ID，再用 `jq '.EventID'` 或 Python `json` 模組將巢狀欄位（如 `TargetUserName`）平鋪出來。
</details>

<details>
<summary>中級：LogonType 3 與 10 有什麼差別，哪個較可疑</summary>
3 = 網路登入（共用資料夾、IIS），10 = 遠端桌面（RDP）。遠端桌面登入若來自非管理網段 IP，且無對應的 4624 成功登入紀錄，常是跳板或異常存取。
</details>

<details>
<summary>高級：攻擊者清除了記錄，如何還找到證據</summary>
檢查 1102 清除事件本身（記錄誰在何時清除）、Sysmon 記錄、應用程式記錄、系統記錄，以及檔案系統 MFT 與日誌（$UsnJrnl）中 EVTX 檔案的存取時間；跨記錄交叉驗證可彌補單一記錄的空檔。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `grep '"EventID": 4625'`：2024-04-01 02:15~02:20 對 `administrator` 有 87 次登入失敗，來源 `198.51.100.23`。
2. 02:20:03 出現 4624，LogonType 10，帳戶 `administrator`，來源同 IP，推斷暴力破解成功。
3. `grep '"EventID": 4688'`：02:21:00 建立 `C:\Windows\Temp\svchost.exe`，父處理程序 `powershell.exe`。
4. `grep '"EventID": 7045'`：安裝服務 `SysMain`，二進位路徑指向 `C:\Windows\Temp\svchost.exe`。
5. `grep '"EventID": 1102'`：02:30:00 Security 記錄被帳戶 `administrator` 清除。
6. 時間線：暴力破解 → 遠端桌面登入 → 下載惡意程式 → 安裝服務持久化 → 清除記錄。
</details>

---

## 相關工具速查

- evtx_dump / python-evtx：EVTX 轉 JSON/XML
- wevtutil：Windows 事件記錄匯出
- 事件檢視器：圖形化事件瀏覽
- Sysmon：程序與網路連線詳細記錄
- jq：JSON 欄位篩選與平鋪

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)