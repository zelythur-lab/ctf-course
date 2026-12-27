---
layout: page
title: F201
---

# F201 記憶體深入

## 1. 概念為什麼

記憶體鑑識（Memory Forensics）是從揮發性 RAM 與交換空間擷取、解析並還原執行中系統狀態的技術。磁碟鑑識只能看到「已寫入」的痕跡，記憶體卻能看到「正在發生」的事：隱藏程序、已卸載核心模組、網路連線、加密金鑰、殘留密碼，以及反鑑識手段留下的殘影。了解記憶體結構，才能在揮發性證據消失前完成保全。

關鍵概念：

- 揮發性資料：電斷即消，必須立即保全並計算雜湊值。
- 虛擬記憶地址轉換與分頁表：虛擬位址到實體位址的對應。
- 進程、執行緒、DLL 與記憶體區段（VAD）的關聯。
- 符號表（Symbols）：Volatility / Rekall 解析核心結構的依賴。
- 休眪檔（hibernation）、頁面檔（pagefile）與崩潰傾檔的變體。

## 2. 實作

使用 Volatility 3 分析 Windows 記憶體映像檔的基本流程：

1. 取得記憶體映像檔：LiME（Linux）、DumpIt（Windows）、虛擬化平台快照。
2. 計算原始檔 SHA-256，建立證據鏈起點。
3. 確認作業系統與配置檔：`python3 vol.py -f mem.raw windows.info`。
4. 列出進程：`python3 vol.py -f mem.raw windows.pslist`。
5. 掃描未連結或隱藏進程：`windows.psscan`、`windows.malfind`。
6. 檢視網路連線：`windows.netscan`。
7. 擷取可疑進程記憶區段：`windows.memdump -p <PID> --dump-dir ./out`。
8. 對擷取區段掃描字串與 YARA 規則。

注意：僅以讀取方式掛載映像檔，避免在實機上反覆寫入，保留原始雜湊值。

## 3. 作業

1. 撰寫 Python 腳本，解析給定記憶體映像檔，列出所有進程名稱、PID 與父進程 PID，並標記名稱異常項目。
2. 對練習映像檔執行 `windows.malfind`，找出可疑註入區段並計算其 SHA-256。
3. 建立時間軸，將記憶體中的網路連線與進程啟動時間對齊。
4. 撰寫記憶體保全 SOP，說明如何從涉案主機安全擷取 RAM 並建立證據鏈。

## 4. 賽題方向附課後

常見賽題類型：

- 從記憶體映像檔中找出隱藏的 flag 字串。
- 還原遭惡意程式注入的進程，找出 C2 IP 與端口。
- 分析加密金鑰殘留，解密附帶檔案。
- 鑑別被 rootkit 隱藏的進程與核心模組。

課後練習：下載公開記憶體映像檔練習集，嘗試找出可疑進程並解釋其行為，將發現記錄於筆記。

## 5. 分級提示與答案

<details>
<summary>提示（初級）</summary>

先確認映像檔格式與作業系統版本，再用 `windows.info` 找出正確符號與配置檔。flag 常以明文字串殘留於進程記憶區段，可用 `strings` 初步掃描，再用 `grep` 過濾常見前綴。

</details>

<details>
<summary>提示（進階）</summary>

用 `windows.malfind` 找出具有執行權限且無對應映像檔的記憶體區段，這通常是 shellcode 或 DLL 注入痕跡。將區段 dump 出來後，用 YARA 與 pecheck 輔助判斷，並比對可疑 API 呼叫。

</details>

<details>
<summary>提示（高級）</summary>

對 dump 出的區段進行反組譯，尋找 API 解析與網路連線邏輯；若遇到加密記憶體，先從記憶體中找出金鑰殘留位置，再嘗試解密後再掃描 flag。務必保留所有中間檔案的雜湊值。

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
