---
layout: page
title: "F109：log分析"
---

# F109：log分析

## 為什麼要學這一課

日誌是系統與應用程式的「黑盒紀錄器」，幾乎所有動作都會留痕：誰登入了、哪個 IP 掃描了哪個網頁、哪個腳本被執行、什麼時候資料被外洩。log 分析是 SOC 分析師與 CTF Forensics 解題者的基本功，也是從零散紀錄重建完整攻擊時間線的關鍵。

中階 log 分析不只是 `grep`，而是要用 `awk`、`sed`、`cut`、`sort`、`uniq` 快速彙整大量日誌、辨識異常模式（暴力破解、掃描、SQL 注入、異常使用者代理），並與其他證源交叉驗證。

## 實作步驟

### 步驟 1：識別常見日誌類型與位置
```
/var/log/auth.log          # Debian/Ubuntu 登入與認證
/var/log/syslog            # 系統一般訊息
/var/log/nginx/access.log  # Nginx HTTP 存取
/var/log/apache2/access.log # Apache 存取
/var/log/httpd/            # RHEL/CentOS Apache
C:\inetpub\logs\LogFiles\  # IIS
```
Windows 對應 F105 的 EVTX，本課以 Linux 文字日誌為主，概念可通用。

### 步驟 2：快速彙整與排序
```bash
# 找出請求次數最多的 IP
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -20

# 找出 404 錯誤最多的路徑
awk '$9 == 404 {print $7}' access.log | sort | uniq -c | sort -rn | head -20

# 找出異常使用者代理
awk -F'"' '{print $6}' access.log | sort | uniq -c | sort -rn
```
欄位索引依日誌格式（Combined / Common）調整，先用 `head` 確認欄位順序。

### 步驟 3：偵測攻擊模式
```bash
# 暴力破解：同一 IP 短時間內大量 POST 登入
grep "POST /login" access.log | awk '{print $1}' | sort | uniq -c | sort -rn

# 掃描：同一 IP 訪問大量不同路徑且多為 404
awk '$9 == 404 {print $1, $7}' access.log | sort | uniq -c | sort -rn | head -30

# SQL 注入 / XSS 嘗試
grep -iE "union|select|<script|alert|\.\./" access.log
```

### 步驟 4：建立時間線
```bash
# 依時間排序可疑事件
grep -iE "404|POST|union|script|\.\./" access.log | sort -k1,2
```
將時間戳、來源 IP、請求路徑、狀態碼、使用者代理匯出，與登錄檔（F105）或網路流量（F103）交叉對照。

### 步驟 5：交叉驗證與報告
日誌單獨看可能只是雜訊，與檔案系統變更、登入記錄、外連流量結合，才能確認是否真正發生入侵。撰寫報告時記錄：時間範圍、來源 IP、攻擊類型、目標資源、證據日誌行號。

## 作業清單

- [ ] 用 `awk` / `sort` / `uniq` 找出請求次數最多的前 5 個來源 IP
- [ ] 找出所有 404 回應，列出訪問次數最多的路徑
- [ ] 偵測至少 1 組疑似暴力破解來源 IP（同一 IP 大量登入失敗）
- [ ] 用 `grep` 找出可能的 SQL 注入 / XSS / 路徑遍歷嘗試
- [ ] 依時間排序可疑事件，建立 1 小時內的攻擊時間線
- [ ] 撰寫一頁 log 分析報告：攻擊時間、來源 IP、攻擊手法、目標、證據行號

## 分級提示與摺疊答案

<details>
<summary>初級：awk 欄位印錯，如何確認日誌欄位順序</summary>
先執行 `head -1 access.log` 查看第一行，數出來源 IP、時間、請求、狀態碼、使用者代理分別在第幾個欄位，再對應 `awk '{print $N}'`。
</details>

<details>
<summary>中級：如何區分一般掃描器與真正攻擊</summary>
一般掃描器（如 nikto、nmap）常從多個路徑取得 404，且使用者代理包含掃描器名稱；真正攻擊會有成功的 200 回應、特定的惡意載荷（如 `/wp-admin/admin-ajax.php?action=...`），以及後續的上傳或外連行為。
</details>

<details>
<summary>高級：日誌可能被攻擊者修改，如何確保可信度</summary>
檢查日誌檔案的修改時間與輪替日誌（access.log.1、.gz），將中央日誌伺服器或 SIEM 的副本與本地日誌比對；若本地日誌有空檔或時間戳跳躍，視為可能被竄改，需以其他證源補強。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5`：`203.0.113.10` 有 3,412 次請求，遠高於其他 IP。
2. 404 路徑中 `/phpmyadmin/`, `/wp-login.php`, `/admin/` 出現頻繁，符合掃描特徵。
3. `203.0.113.10` 在 03:15~03:20 對 `/login` 發出 120 次 POST，推斷暴力破解。
4. `grep -iE "union|select"` 找到 `GET /search?q=1' UNION SELECT 1,2,3--`，疑似 SQL 注入嘗試。
5. 時間線：03:10 掃描 → 03:15 暴力破解 → 03:18 SQL 注入 → 03:22 成功存取 `/admin/upload.php`。
6. 報告記錄來源 `203.0.113.10`，行號 4520~4890，建議封鎖該 IP 並檢查上傳目錄。
</details>

---

## 相關工具速查

- awk / sed / cut / sort / uniq：日誌彙整與統計
- grep：關鍵字與模式搜尋
- head：欄位順序確認
- jq：結構化日誌 JSON 處理
- fail2ban：暴力破解防禦參考

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)