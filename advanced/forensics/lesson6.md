---
layout: page
title: "F106：瀏覽器鑑識"
---

# F106：瀏覽器鑑識

## 為什麼要學這一課

瀏覽器是使用者與網路的介面，也是最能還原使用者行為的證據來源：造訪過的網頁、搜尋關鍵字、下載的檔案、儲存的 Cookie 與登入狀態、甚至自動填入的表單資料。攻擊者入侵後常瀏覽特定網站、下載工具或查看電子郵件，這些痕跡都留在瀏覽器設定檔中。

中階瀏覽器鑑識不只是開瀏覽器看紀錄，而是直接解析設定檔中的 SQLite 資料庫（Chrome/Edge 的 History、Cookies、Login Data；Firefox 的 places.sqlite、cookies.sqlite、logins.json）與快取檔案，從中萃取時間戳與證據。

## 實作步驟

### 步驟 1：找出瀏覽器設定檔路徑
| 瀏覽器 | Windows | macOS | Linux |
|--------|---------|-------|-------|
| Chrome / Edge | `%LOCALAPPDATA%\Google\Chrome\User Data\Default` | `~/Library/Application Support/Google/Chrome/Default` | `~/.config/google-chrome/Default` |
| Firefox | `%APPDATA%\Mozilla\Firefox\Profiles\*.default-release` | `~/Library/Application Support/Firefox/Profiles/*.default-release` | `~/.mozilla/firefox/*.default-release` |

重點檔案：`History`、`Cookies`、`Login Data`（Chromium）；`places.sqlite`、`cookies.sqlite`、`logins.json`（Firefox）。

### 步驟 2：複製檔案而非直接開啟
瀏覽器執行中會鎖定資料庫，直接讀取可能失敗。先複製到工作目錄再分析：
```bash
cp "~/.config/google-chrome/Default/History" ./History.bak
cp "~/.config/google-chrome/Default/Cookies" ./Cookies.bak
```

### 步驟 3：用 SQLite 查詢瀏覽紀錄
```bash
# Chromium History：url 與最後造訪時間（Chrome 時間為自 1601-01-01 起的微秒）
sqlite3 History.bak "SELECT url, title, visit_count, last_visit_time FROM urls ORDER BY last_visit_time DESC LIMIT 20;"

# 轉換 Chrome 時間為可讀格式
sqlite3 History.bak "SELECT url, datetime(last_visit_time/1000000 + (strftime('%s','1601-01-01')),'unixepoch') FROM urls;"
```

### 步驟 4：分析 Cookie 與登入狀態
```bash
# Cookies：網域、名稱、建立與過期時間、是否僅 HTTPS
sqlite3 Cookies.bak "SELECT host_key, name, path, creation_utc, expires_utc FROM cookies WHERE host_key LIKE '%evil%';"

# Firefox logins.json：儲存的網站登入（經過加密，通常需主密碼）
cat logins.json | python3 -m json.tool
```

### 步驟 5：檢視下載紀錄與快取
```bash
# 下載紀錄
sqlite3 History.bak "SELECT target_path, start_time, end_time, state FROM downloads;"

# 快取目錄（視版本而定，如 Cache / Cache_CodeCache / GPUCache）
ls -la Cache/
file Cache/*
```
快取中的圖片、JavaScript、CSS 可用來重建使用者曾瀏覽的網頁內容。

### 步驟 6：匯出與關聯證據
將造訪網頁、下載檔案、Cookie 網域與時間戳匯出，與登錄檔（F105）或網路流量（F103）交叉驗證，確認使用者是否造訪過惡意網域或下載過惡意檔案。

## 作業清單

- [ ] 找出瀏覽器設定檔資料夾並複製 History / Cookies / Login Data
- [ ] 用 SQLite 查詢最近 20 筆造訪網址與時間戳
- [ ] 將 Chrome 時間戳轉換為人類可讀時間
- [ ] 找出 Cookies 中來自可疑網域的記錄
- [ ] 查詢下載紀錄，找出下載路徑與下載時間
- [ ] 撰寫一頁瀏覽器取證報告：使用者造訪了哪些可疑網站、下載了什麼、登入狀態如何

## 分級提示與摺疊答案

<details>
<summary>初級：資料庫被鎖定，sqlite3 回傳「database is locked」</summary>
瀏覽器執行中會持有鎖，先關閉瀏覽器或複製資料庫副本後再查詢；副本也可用 `sqlite3 file.bak ".tables"` 確認可開啟。
</details>

<details>
<summary>中級：Chrome last_visit_time 怎麼換算</summary>
Chromium 時間是自西元 1601-01-01 00:00:00 UTC 起的微秒（100-納秒間隔）。公式：`datetime(last_visit_time/1000000 + (strftime('%s','1601-01-01')),'unixepoch')`。
</details>

<details>
<summary>高級：Firefox logins.json 是加密的，如何取得實際密碼</summary>
`logins.json` 中的密碼欄位以 Firefox 主密碼加密，沒有主密碼幾乎無法直接解密；取證上通常只記錄「有哪些網站曾儲存登入」，實際明碼需用 Firefox 解密模組或取得主密碼，不在本課範圍。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. 複製 `~/.config/google-chrome/Default/History` 至工作目錄。
2. `sqlite3 History.bak "SELECT url,last_visit_time FROM urls ORDER BY last_visit_time DESC LIMIT 20"` 列出最近造訪。
3. 時間轉換後顯示 2024-05-10 14:22:15 造訪 `http://203.0.113.88/panel.php`。
4. `Cookies.bak` 中 `host_key=.203.0.113.88` 有一筆 session cookie，建立於同一時間。
5. `downloads` 表顯示 `target_path=/home/user/Downloads/tool.zip`，`state` 為完成。
6. 報告：使用者於 14:22 造訪惡意控制台，下載 tool.zip，並保留 session cookie，疑似攻擊者已取得該網站登入狀態。
</details>

---

## 相關工具速查

- sqlite3：Chromium / Firefox 資料庫查詢
- exiftool：照片與文件元資料檢視
- strings：明文字串搜尋
- Audacity / Sonic Visualiser：音訊頻譜圖
- logins.json 解析模組：Firefox 儲存登入（需主密碼）

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)