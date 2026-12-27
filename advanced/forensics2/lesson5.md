---
layout: page
title: F205
---

# F205 行動鑑識深入

## 1. 概念為什麼

行動裝置（智慧型手機與平板）儲存大量個人與企業資料，包括通話記錄、簡訊、定位歷史、應用程式資料與雲端同步紀錄。行動鑑識的挑戰在於裝置多樣性（iOS、Android）、加密預設開啟、鎖碼保護與遠端抹除功能。鑑識人員需從實體擷取、邏輯擷取與檔案系統擷取中選擇適當方法，並保全證據而不觸發鎖定或抹除。

關鍵概念：

- 擷取方式：實體擷取（完整映像檔）、邏輯擷取（資料庫與檔案）、檔案系統擷取。
- 加密：iOS Data Protection、Android File-Based Encryption 與鎖碼綁定。
- 儲存格式：SQLite 資料庫、plist 檔案、protobuf 與加密備份。
- 定位資料：GPS、Wi-Fi 定位、基地台記錄與應用程式定位快取。
- 雲端同步：iCloud、Google 帳戶備份與行動裝置管理（MDM）。

## 2. 實作

進行 Android 與 iOS 鑑識擷取：

1. 將裝置置於飛行模式，避免遠端指令與資料變更。
2. 計算儲存媒體雜湊值，建立證據鏈起點。
3. 使用 ADB（Android）或 idevice（iOS）進行邏輯擷取，匯出通話記錄、簡訊與瀏覽器歷史。
4. 若具備 root / 越獄權限，進行實體擷取，取得完整記憶體映像檔。
5. 解析 SQLite 資料庫：`contacts.db`、`sms.db`、`chrome_history` 與應用程式資料夾。
6. 檢視 plist 與偏好設定檔，尋找裝置識別碼與應用程式安裝紀錄。
7. 對擷取資料計算雜湊並記錄保全程序。

## 3. 作業

1. 給定 Android 備份檔，解壓縮並解析其中的 SQLite 資料庫，列出通話記錄。
2. 從 iOS plist 檔案中擷取裝置名稱、序號與安裝的應用程式清單。
3. 建立行動裝置定位時間軸，結合 GPS 與 Wi-Fi 定位資料。
4. 撰寫行動裝置證據保全 SOP，說明如何避免遠端抹除與鎖定。

## 4. 賽題方向附課後

常見賽題類型：

- 從行動裝置備份中找出隱藏的 flag 或訊息。
- 分析 SQLite 資料庫，還原已刪除的簡訊或通話記錄。
- 從定位資料中推論裝置曾出現的地點與時間。
- 從應用程式資料夾中找出加密金鑰或認證憑證。

課後練習：使用公開行動裝置鑑識練習資料集，練習解析 SQLite 與 plist 檔案。

## 5. 分級提示與答案

<details>
<summary>提示（初級）</summary>

使用 `sqlite3` 指令開啟資料庫，列出所有資料表與欄位。flag 常儲存在訊息資料庫或應用程式偏好設定中，可用 `strings` 初步掃描備份檔。

</details>

<details>
<summary>提示（進階）</summary>

對已刪除的 SQLite 記錄，使用 `undark` 或 `foremost` 等工具嘗試復原。比對多個資料表的時間戳，重建通訊與定位時間軸。

</details>

<details>
<summary>提示（高級）</summary>

若備份經過加密，從行動裝置記憶體或關聯電腦中尋找備份金鑰。將復原的定位資料與通話記錄串聯，推論裝置擁有者的行動模式與關鍵地點。

</details>

## 6. 常見工具與資源

本課常用分析工具與公開資源，供實作與作業參考：

- 檔案分析：file、strings、binwalk、exiftool、CyberChef。
- 記憶體鑑識：Volatility 3、Rekall、LiME、DumpIt。
- 網路封包：Wireshark、tshark、NetworkMiner。
- 行動裝置：ADB、idevice、sqlite3、undark。
- 雲端調查：AWS CLI、Azure CLI、gcloud、CloudTrail。
- 編碼與隱寀：steghide、zsteg、線上解碼平台。

## 7. 實作範例指令

常用指令範例，請依實際環境調整路徑與參數：

- 計算雜湊：`sha256sum 證據.dd`
- 檢視檔案類型：`file 證據.dd`
- 搜尋字串：`strings 證據.dd | grep -i flag`
- 掃描隱藏檔案系統：`binwalk -e 證據.dd`
- Volatility 進程列表：`python3 vol.py -f mem.raw windows.pslist`

## 8. 注意事項與倫理

所有分析請在隔離環境與複本上進行，絕不直接寫入原始證據媒體。涉及個人資料與機密資訊時，遵守相關法規與資料保護原則，避免外洩與濫用。賽題僅供學習與練習使用，請勿對未授權系統進行攻擊或存取。

## 9. 參考閱讀與延伸練習

- 官方文件與工具手冊：Volatility、Wireshark、Autopsy 等工具的官方說明。
- 公開練習資料集：鑑識映像檔、惡意程式樣本庫與 CTF 題庫。
- 社群與論壇：資安社群、CTF 戰隊分享與開源情報資源。
- 延伸練習：嘗試不同類型的證據來源，並撰寫完整的鑑識報告與解題筆記。
