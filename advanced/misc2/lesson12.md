---
layout: page
title: M212
---

# M212 Misc 賽題流程

## 1. 概念為什麼

Misc（雜項）是 CTF 中涵蓋最廣的類別，包含編碼、壓縮、隱寫、協議分析與各式雜湊題目。由於題型不固定，沒有單一工具能解決所有題目，掌握標準化的解題流程與常見工具組合，能快速定位題目類型並找出 flag。Misc 考驗廣闊的知識面與靈活運用工具的能力，流程的熟練度決定能否在有限時間內穩定得分。

關鍵概念：

- 初步評估：識別檔案類型、編碼格式與可能的隱藏資訊。
- 常見工具：strings、binwalk、steghide、zsteg、exiftool 與 CyberChef。
- 編碼與壓縮：Base64、Hex、URL 編碼、ZIP 與 gzip。
- 隱寫術：圖片隱寀、LSB、音訊隱寀與零寬度字元。
- flag 格式：常見為 `CTF{...}`、`flag{...}` 或主辦單位指定格式。

## 2. 實作

處理 Misc 題目的標準流程：

1. 檢查題目說明與附件，確認題目類型與預期的 flag 格式。
2. 使用 `file` 識別檔案類型，用 `strings` 搜尋明文字串與 flag 格式。
3. 用 `binwalk` 掃描隱藏檔案系統與壓縮資料，用 `exiftool` 檢視中繼資料。
4. 將可疑資料貼入 CyberChef，嘗試不同編碼與壓縮解碼組合。
5. 若為圖片或音訊，使用 steghide 或 zsteg 提取隱藏資料。
6. 驗證找到的 flag 是否符合題目格式，並確認出處。
7. 簡單記錄解題步驟，方便賽後複盤。

## 3. 作業

1. 給定 Misc 附件，執行初步評估並列出可能的隱藏資訊來源。
2. 使用 `strings` 與 `grep` 搜尋 flag 格式，記錄所有候選字串。
3. 選擇適當工具進行深入分析，找出隱藏的 flag。
4. 撰寫簡短解題筆記，說明分析步驟與驗證方式。

## 4. 賽題方向附課後

常見賽題類型：

- 編碼題：多層 Base64、Hex 與 URL 編碼疊加。
- 壓縮題：巢狀 ZIP 與加密壓縮檔，需破解密碼或找出線索。
- 隱寀題：圖片 LSB 隱寀、音訊頻譜圖與零寬度字元。
- 協議題：網路封包中的隱藏訊息與非標準欄位。

課後練習：使用 CyberChef 練習多層編碼解碼，搭配 binwalk 處理巢狀壓縮檔。

## 5. 分級提示與答案

<details>
<summary>提示（初級）</summary>

先用 `file` 與 `strings` 檢視附件類型與可讀字串，直接搜尋 flag 格式。很多 Misc 題目 flag 就以明文儲存在檔案中，不需要複雜工具就能找到。

</details>

<details>
<summary>提示（進階）</summary>

用 `binwalk` 掃描隱藏檔案系統，用 `exiftool` 檢視中繼資料。將可疑資料貼入 CyberChef，嘗試不同編碼與壓縮解碼組合，直到出現可讀內容。

</details>

<details>
<summary>提示（高級）</summary>

若檔案為圖片或音訊，使用 steghide 或 zsteg 提取隱藏資料；若為網路封包，用 Wireshark 分析非標準欄位。確認找到的 flag 符合題目格式，並記錄完整解題步驟。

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
