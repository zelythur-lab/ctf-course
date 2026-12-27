---
layout: page
title: F206
---

# F206 工控鑑識

## 1. 概念為什麼

工業控制系統（ICS / SCADA）掌管電力、水務、製造與交通等關鍵基礎設施，其停機或操控可能造成實體損害與公共安全風險。工控鑑識不同於一般 IT 鑑識：設備多使用專有協議（Modbus、DNP3、OPC UA、PROFINET），更新週期長，且常無法安裝防毒軟體。鑑識人員需從 PLC 記憶體、RTU 日誌、網路封包與歷史資料庫中還原攻擊行為，並評估對實體製程的影響。

關鍵概念：

- 工控協議：Modbus TCP、DNP3、OPC UA、PROFINET、EtherNet/IP。
- PLC 與 RTU：可程式邏輯控制器與遠端終端機的記憶體結構。
- 歷史資料庫（Historian）：儢製程感測器數值與事件的時序資料庫。
- 安全 PLC 與標準 PLC 的區隔，以及緊急停止（E-stop）邏輯。
- 工控惡意程式：Stuxnet、BlackEnergy、Triton 等針對工控的攻擊樣本。

## 2. 實作

進行工控鑑識調查：

1. 擷取 PLC / RTU 記憶體映像檔與設定檔，使用廠商提供工具或現場匯出。
2. 擷取網路封包：使用 Wireshark 擷取 Modbus、DNP3 與 OPC UA 流量。
3. 解析歷史資料庫，找出異常感測器數值與製程參數變更。
4. 檢視 PLC 邏輯程式（梯形圖、結構化文字），尋找被修改的 interlock 與安全邏輯。
5. 對比正常基準與當前設定，找出未授權的程式碼變更。
6. 繪製製程控制時間軸，將網路封包與 PLC 記憶體變更對齊。
7. 撰寫工控鑑識報告，評估對實體製程的潛在影響。

## 3. 作業

1. 給定 Modbus TCP 封包擷取檔，找出異常的寫入操作與對應的註冊位址。
2. 解析 PLC 設定檔，比對正常基準，列出被修改的參數與邏輯區塊。
3. 從歷史資料庫中找出感測器數值的異常尖峰，並標示發生時間。
4. 撰寫工控事件調查摘要，說明可能的攻擊路徑與對製程的影響。

## 4. 賽題方向附課後

常見賽題類型：

- 從工控網路封包中找出惡意的 Modbus 寫入指令與隱藏資料。
- 分析 PLC 邏輯程式，找出被竄改的安全 interlock。
- 從歷史資料庫中還原製程狀態，找出異常感測器讀數。
- 結合網路封包與 PLC 記憶體，重建工控攻擊時間軸。

課後練習：使用模擬工控環境（如 Conpot 或 PLC 模擬器）產生封包，練習解析 Modbus 與 DNP3 協議。

## 5. 分級提示與答案

<details>
<summary>提示（初級）</summary>

使用 Wireshark 過濾 Modbus / DNP3 協議，尋找功能碼為「寫入多重暫存器」的封包。注意註冊位址與數值是否與正常製程參數相符。

</details>

<details>
<summary>提示（進階）</summary>

解析 PLC 梯形圖邏輯，尋找被停用或修改的安全 interlock 與 E-stop 邏輯。比較當前設定與廠商預設基準，找出未授權變更。

</details>

<details>
<summary>提示（高級）</summary>

將網路封包時間戳與歷史資料庫感測器讀數對齊，找出惡意寫入指令與實際製程異常之間的因果關係。評估對實體設備的潛在損害風險。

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
