---
layout: page
title: M206
---

# M206 硬體安全概念

## 1. 概念為什麼

硬體安全是資安的根基，晶片、韌體與實體裝置若被竄改，軟體層防護將失去意義。側channel攻擊（Side-Channel Analysis）可從耗電、電磁輻射與時間差中推論密鑰；韌體提取可發現預設憑證與後門；實體接點（JTAG、UART、SWD）則常提供未經驗證的系統存取。理解硬體攻擊面與防護機制，是進行嵌入式裝置安全評估的必要基礎。

關鍵概念：

- 實體介面：JTAG、UART、SWD、SPI 與 I2C 接點。
- 韌體提取：從記憶體晶片讀取韌體映像檔並解析。
- 側channel攻擊：耗電分析（DPA）、電磁分析與時間攻擊。
- 安全晶片：TPM、安全元件（SE）與硬體安全模組（HSM）。
- 供應鏈安全：韌體簽章驗證與安全啟動（Secure Boot）。

## 2. 實作

進行硬體安全評估：

1. 開啟裝置外殼，識別主機板上的實體介面與測試點。
2. 使用 USB-to-TTL 轉接器連接 UART，查看開機日誌與 shell 存取。
3. 使用 JTAGulator 或 OpenOCF 識別 JTAG 引腳，嘗試連線與記憶體讀取。
4. 從 flash 記憶體晶片擷取韌體映像檔，使用 binwalk 解析檔案系統。
5. 檢視韌體中的預設憑證、金鑰與後門程式碼。
6. 評估安全啟動與韌體簽章驗證是否正常啟用。
7. 撰寫硬體安全評估報告，列出實體存取風險與防護建議。

## 3. 作業

1. 給定嵌入式裝置照片，識別主機板上的 UART 與 JTAG 引腳位置。
2. 從韌體映像檔中提取預設憑證與隱藏的介面資訊。
3. 使用 binwalk 解析韌體檔案系統，列出可疑腳本與設定檔。
4. 撰寫硬體安全建議，說明如何啟用安全啟動與保護實體介面。

## 4. 賽題方向附課後

常見賽題類型：

- 從韌體映像檔中找出隱藏的 flag 或預設憑證。
- 透過 UART 介面取得 shell，讀取系統中的 flag 檔案。
- 分析韌體中的加密金鑰，解密附帶的通訊記錄。
- 識別實體介面並利用其存取受保護的系統區域。

課後練習：購買廉價嵌入式開發板，練習連接 UART 與擷取韌體。

## 5. 分級提示與答案

<details>
<summary>提示（初級）</summary>

使用 binwalk 掃描韌體映像檔，尋找壓縮檔案系統與可讀字串。flag 常儲存在設定檔、腳本或韌體中的明文資料區。

</details>

<details>
<summary>提示（進階）</summary>

使用 USB-to-TTL 轉接器連接 UART，設定正確鮑率，觀察開機日誌。若有 shell 提示字元，嘗試直接讀取 flag 檔案或執行指令。

</details>

<details>
<summary>提示（高級）</summary>

識別 JTAG 引腳並使用 OpenOCF 連線，讀取晶片記憶體與韌體。從擷取的韌體中提取加密金鑰，解密附帶的加密通訊記錄或檔案。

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
