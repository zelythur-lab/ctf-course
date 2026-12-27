---
layout: page
title: F202
---

# F202 惡意程式分析深入

## 1. 概念為什麼

惡意程式分析是鑑識與偵錯的核心技術，目的是了解惡意軟體的行為、傳播方式、持久化機制與命令控制（C2）通訊。靜態分析不執行程式，僅檢視檔案結構、字串與組譯碼；動態分析則在隔離環境執行，觀察檔案系統、登錄檔、網路與記憶體變化。兩者結合才能還原完整攻擊鏈。

關鍵概念：

- 靜態分析：PE/ELF 結構、區段權限、匯入表、字串、組譯碼反組譯。
- 動態分析：沙箱、監控工具（Procmon、Wireshark、API 監控）。
- 行為指標（IOC）：檔案雜湊、IP、網域、登錄機碼、排程工作。
- 持久化機制：啟動資料夾、服務、排程工作、登錄 Run 鍵。
- 混淆與封殼：UPX、自定義加密、反偵錯與反虛擬機技巧。

## 2. 實作

在隔離虛擬機中進行惡意程式分析：

1. 計算樣本 SHA-256，上傳 VirusTotal 與 Hybrid Analysis 取得社群資訊。
2. 靜態檢視：`file`、`strings`、`pecheck`、`radare2` 或 Ghidra 反組譯。
3. 檢視匯入函式與匯出函式，判斷可能功能（網路、檔案、加密）。
4. 啟動監控工具：Process Monitor 與 Wireshark 擷取檔案系統與網路活動。
5. 執行樣本於沙箱，觀察進程建立、檔案寫入、登錄修改與 DNS 請求。
6. 擷取記憶體區段，使用 Volatility `malfind` 偵測註入程式碼。
7. 整理 IOC 與行為時間軸，撰寫分析報告。

## 3. 作業

1. 對指定樣本執行靜態分析，列出匯入函式、可疑字串與區段權限。
2. 在沙箱執行樣本，記錄建立的檔案、修改的登錄機碼與對外連線的 IP。
3. 使用 `strings` 與 YARA 規則從樣本中提取疑似 C2 網域與金鑰。
4. 撰寫簡短 IOC 報告，包含檔案雜湊、行為描述與偵測規則。

## 4. 賽題方向附課後

常見賽題類型：

- 分析惡意程式樣本，找出內嵌的 flag 或解密金鑰。
- 還原 C2 通訊協議，從網路封包擷取機密資料。
- 繞過封殼或混淆，還原原始程式碼邏輯。
- 從記憶體 dump 中找出惡意程式殘留與隱藏資料。

課後練習：選取公開惡意程式樣本庫（如 theZoo）中的無害範例，進行完整靜態與動態分析，並撰寫分析筆記。

## 5. 分級提示與答案

<details>
<summary>提示（初級）</summary>

先用 `file` 與 `strings` 檢視樣本類型與可讀字串，尋找可疑 URL、IP 與 flag 格式。查看 PE 匯入表，判斷程式是否具有網路或檔案操作功能。

</details>

<details>
<summary>提示（進階）</summary>

使用 Ghidra 或 radare2 反組譯主要進入點，尋找加密與解密函式。在沙箱中執行並以 Process Monitor 觀察檔案系統與登錄變更，對照動態行為與靜態邏輯。

</details>

<details>
<summary>提示（高級）</summary>

若樣本經過封殼，先在記憶體中找到解封後的原始程式碼區段，再 dump 出來進行反組譯。分析 C2 通訊協議，嘗試 replay 或解密封包內容，找出隱藏的 flag。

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
