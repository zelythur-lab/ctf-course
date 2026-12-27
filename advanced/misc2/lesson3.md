---
layout: page
title: M203
---

# M203 ICS 安全深入

## 1. 概念為什麼

工業控制系統（ICS / SCADA）掌管電力、水務、製造與交通等關鍵基礎設施，其安全與資安直接影響公共安全。傳統 IT 資安觀念不完全適用於工控環境：設備更新週期長、常無法安裝防毒軟體、且多使用專有通訊協議。理解工控架構、通訊協議與常見攻擊面，是進行工控防禦與滲透測試的基礎。

關鍵概念：

- 工控架構：現場層（感測器與執行器）、控制層（PLC 與 RTU）、監控層（SCADA / HMI）。
- 通訊協議：Modbus、DNP3、OPC UA、PROFINET、EtherNet/IP。
- PLC 程式：梯形圖、結構化文字（ST）、功能區塊圖（FBD）。
- 安全區隔：防火牆、單向閘道（Data Diode）與 DMZ 架構。
- 常見攻擊：Stuxnet、BlackEnergy、Triton 與對 PLC 邏輯的竄改。

## 2. 實作

進行工控安全評估：

1. 繪製網路拓撲，識別現場層、控制層與監控層的設備與通訊路徑。
2. 使用 Wireshark 擷取 Modbus、DNP3 與 OPC UA 流量，分析功能碼與資料欄位。
3. 使用 Conpot 或 PLC 模擬器建立測試環境，練習協議解析與回應。
4. 檢視 PLC 梯形圖邏輯，尋找安全 interlock 與 E-stop 邏輯。
5. 評估遠端存取介面：HMI 網頁、遠端桌面與 VPN 連線。
6. 使用 Nmap 與專用工具識別工控設備與服務版本。
7. 撰寫工控安全評估報告，列出風險與防護建議。

## 3. 作業

1. 給定 Modbus TCP 封包擷取檔，找出讀取與寫入操作對應的註冊位址。
2. 解析 PLC 梯形圖，列出所有安全 interlock 與緊急停止邏輯。
3. 繪製測試環境網路拓撲，標示各層設備與通訊協議。
4. 撰寫工控安全風險摘要，說明可能的攻擊路徑與防護措施。

## 4. 賽題方向附課後

常見賽題類型：

- 從工控網路封包中找出隱藏的 flag 或異常指令。
- 分析 PLC 邏輯程式，找出被竄改的安全邏輯。
- 從 HMI 網頁或設定檔中提取預設憑證與連線資訊。
- 根據工控協議格式，解碼隱藏在流量中的訊息。

課後練習：使用 Conpot 建立工控蜜罐，擷取並分析 Modbus 與 EtherNet/IP 流量。

## 5. 分級提示與答案

<details>
<summary>提示（初級）</summary>

使用 Wireshark 過濾 Modbus / DNP3 協議，觀察功能碼與資料欄位。flag 常以明文或十六進位形式儲存於資料欄位中。

</details>

<details>
<summary>提示（進階）</summary>

解析 PLC 梯形圖邏輯，比對正常與異常的安全 interlock。檢查 HMI 網頁原始碼與設定檔，尋找預設帳號密碼與遠端連線資訊。

</details>

<details>
<summary>提示（高級）</summary>

串聯網路封包與 PLC 記憶體，重建惡意指令對實體製程的影響。評估攻擊者可透過哪些遠端介面存取控制層，並提出區隔建議。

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
