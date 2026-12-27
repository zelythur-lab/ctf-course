---
layout: page
title: "F110：行動裝置鑑識概念"
---

# F110：行動裝置鑑識概念

## 為什麼要學這一課

行動裝置（智慧型手機、平板）已成為現代人最私密的數位空間，通訊錄、簡訊、通話紀錄、位置資訊、照片、App 資料與雲端同步紀錄，都是取證與 CTF Misc/Forensics 題中的重要證源。與桌上型電腦不同，行動裝置採用封閉作業系統、加密儲存與沙箱機制，取證方式與桌機有明顯差異。

中階不要求你進行晶片級取譈或越獄，但應該能從 ADB 備份、iTunes/iCloud 備份、App 資料庫與照片元資料中萃取證據，並理解取得證據的法律與完整性要求。

## 實作步驟

### 步驟 1：Android 透過 ADB 取得資料
```bash
# 開啟行動裝置開發人員選項與 USB 除錯，連線後：
adb devices

# 拉取常見資料夾（需 root 或可存取權限）
adb pull /data/data/com.example.app ./app_data/
adb pull /sdcard/Download ./download/
adb pull /sdcard/DCIM ./photos/

# 備份（非 root 也可嘗試，但 App 可關閉備份）
adb backup -apk -shared -all -f backup.ab
```
`backup.ab` 為 Android 備份格式，可用 `abe.jar` (Android Backup Extractor) 解包為 tar。

### 步驟 2：iOS 備份分析
透過 iTunes / Finder 備份，或使用 `libimobiledevice` 工具：
```bash
# idevicebackup2 建立備份（需信任電腦）
idevicebackup2 backup ./ios_backup/
```
備份中為 plist、SQLite 與二進位 plist 檔，檔名為 SHA-1 雜湊，需透過 `Manifest.db` 對照實際檔案名稱。

### 步驟 3：讀取 App 資料庫
Android App 資料常在 `/data/data/<package>/databases/`，為 SQLite：
```bash
sqlite3 sms.db "SELECT address, body, date FROM sms;"
sqlite3 contacts.db "SELECT display_name, data1 FROM raw_contacts, data;"
```
iOS 同樣用 SQLite 與 plist，通訊錄在 `AddressBook.sqlitedb`、簡訊在 `sms.db`、通話在 `call_history.db`。

### 步驟 4：位置與照片元資料
照片的 EXIF 常含 GPS 座標與拍攝時間：
```bash
exiftool IMG_0001.jpg
```
Google 位置紀錄（Location History）常儲存為 JSON，可用 `jq` 提取經緯度與時間戳，重建移動軌跡。

### 步驟 5：證據完整性與法律邊界
行動裝置取證前應計算鏡像/備份雜湊（SHA-256），並紀錄取得過程。越獄、解鎖或繞過螢幕鎖可能涉及法律風險，實務上應僅在有授權的設備上操作；CTF 題目僅提供已取得的備份檔案，不涉及實機越獄。

## 作業清單

- [ ] 用 `adb devices` 確認裝置連線並拉取 `/sdcard/Download` 與 App 資料夾
- [ ] 用 `abe.jar` 解包 `backup.ab` 並列出檔案結構
- [ ] 用 SQLite 讀取簡訊或通訊錄資料庫，找出 3 筆關鍵紀錄
- [ ] 用 `exiftool` 檢視照片 GPS 與拍攝時間
- [ ] 從位置紀錄 JSON 中提取一個經緯度點與時間
- [ ] 撰寫一頁行動裝置取證報告：裝置型號、取得方式、關鍵證據、時間線

## 分級提示與摺疊答案

<details>
<summary>初級：adb pull 回傳「Permission denied」</summary>
該資料夾需要 root 權限，或 App 沒有開啟備份。先嘗試 `adb pull /sdcard/`（公共儲存區通常可讀），或改用 `adb backup`；非 root 情況下無法讀取 `/data/data/` 的私有資料庫。
</details>

<details>
<summary>中級：備份檔案全是 SHA-1 名稱，如何找到對應檔案</summary>
iOS 備份的 `Manifest.db` 記錄檔案路徑與雜湊對應；Android `backup.ab` 解包後目錄結構即可直接對應 App 與檔案，不需額外對照表。
</details>

<details>
<summary>高級：SQLite 資料庫已刪除記錄，能否恢復</summary>
刪除後的記錄若未被 VACUUM 或覆寫，可能仍殘留在資料庫頁面中，可用 `undark` / `foremost` 對資料庫檔案雕刻，或用 SQLite 巡查 free page；這屬進階，CTF 題通常直接給可讀的現有記錄。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `adb devices` 顯示一個裝置序號，`adb pull /sdcard/Download ./download/` 成功取得 `note.txt`。
2. `abe.jar unpack backup.ab backup.tar` 解包後見 `apps/com.example.app/`。
3. `sqlite3 sms.db "SELECT body FROM sms WHERE address='123456789';"` 取得一筆可疑簡訊。
4. `exiftool IMG_0001.jpg` 顯示 GPS 緯度 `25.0330 N`、經度 `121.5654 E`（台北附近，範例座標）。
5. 位置 JSON 中 `timestampMs` 對應 `2024-06-01 08:12:00`，一個經緯度點。
6. 報告：透過 ADB 拉取簡訊與照片，EXIF 顯示於某時刻於特定座標拍照，簡訊內容與時間可互相印證。
</details>

---

## 相關工具速查

- adb：Android 裝置連線與資料拉取
- abe.jar：Android 備份 (.ab) 解包
- idevicebackup2 / libimobiledevice：iOS 備份
- sqlite3：簡訊、通訊錄、通話資料庫查詢
- exiftool：照片 GPS 與拍攝時間
- jq：位置紀錄 JSON 提取

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)