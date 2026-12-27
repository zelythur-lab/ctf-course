---
layout: page
title: "M108：ICS 工控概念"
---

# M108 ICS 工控概念

## 一、為什麼要學這一課

ICS（工業控制系統）與 SCADA 廣泛用於電廠、水廠、製造線，CTF 題目偶爾會出現 PLC 邏輯、Modbus 通訊或 HMI 介面。flag 常藏在 PLC 程式、組態檔或通訊封包中。理解工控協議與常見弱點（無認證、明文通訊、硬式編碼密碼），能讓你從工控題目中找到 flag。本課僅介紹概念，不鼓勵對真實工控設備進行測試，也不鼓勵干擾關鍵基礎設施。

## 二、概念重點

1. ICS 架構：感測器/執行器 → PLC/RTU → SCADA/HMI → 上層 MES/ERP，各層之間常用專用協議。
2. 常見協議：Modbus TCP（工業最常見）、PROFINET、EtherNet/IP、OPC UA、MQTT。
3. Modbus TCP：無內建認證與加密，功能碼 0x03 讀保持暫存器、0x06 單一暫存器寫入、0x01 讀線圈狀態、0x05 寫單一線圈。
4. PLC 程式：梯邏輯圖（Ladder Logic）編寫控制邏輯，flag 可能藏在註解或資料區塊。
5. HMI 組態：監控畫面與 tags，常有硬式編碼的管理員密碼或預設帳號。
6. 安全弱點：無認證、明文、預設密碼、未封閉的 502/tcp（Modbus）連接埠、缺乏網路分段。

## 三、實作步驟

### 步驟 1：偵測工控服務

用 nmap 掃描常見工控連接埠：

```bash
nmap -p 502,44818,102,20000 <目標>
```

發現 502/tcp 開啟通常表示有 Modbus TCP 服務，44818/tcp 則多為 EtherNet/IP。

### 步驟 2：Modbus 讀取暫存器

用 `modcli` 或 Python `pymodbus` 讀取保持暫存器：

```python
from pymodbus.client import ModbusTcpClient
client = ModbusTcpClient('<目標>', port=502)
result = client.read_holding_registers(address=0, count=10)
print(result.registers)
client.close()
```

旗標可能以 ASCII 編碼儲存在連續暫存器中，將數值轉回字元。

### 步驟 3：讀取線圈與離散輸入

```python
client.read_coils(address=0, count=8)
client.read_discrete_inputs(address=0, count=8)
```

線圈狀態可能代表某種開關條件，組合後對應 flag 字元。

### 步驟 4：檢查 PLC 檔案與 HMI 組態

若題目給 PLC 工程檔（如 `.zpz`、`.smart`、`.s7p`），用對應軟體或 `strings` 搜尋 flag 字串。HMI 組態檔常含 `admin/admin` 或 `operator/1234` 等預設憑證。

### 步驟 5：彙整發現

把讀取的暫存器數值、線圈狀態、組態中的密碼串聯，組成最終 flag。記錄每個讀取的位址與數值，方便回溯。

## 四、作業清單

1. 用 nmap 掃描目標，找出開啟的工控連接埠（特別 502/tcp）。
2. 用 pymodbus 讀取 Modbus 保持暫存器，將數值轉為 ASCII 字串。
3. 讀取線圈與離散輸入，紀錄其開閉狀態。
4. 若題目給 PLC/HMI 檔案，用 strings 搜尋含 flag 的字串。
5. 撰寫工控偵察報告，說明發現的服務、讀取的數值與最終 flag。

## 五、分級提示與答案

<details>
<summary>提示 1（溫和：方向指引）</summary>
工控題目常用 Modbus 協議，502/tcp 是常見連接埠。flag 可能存在 PLC 的暫存器或 HMI 組態檔裡，以數值或字串形式儲存。
</details>

<details>
<summary>提示 2（中等：具體工具）</summary>
nmap 掃描 502/tcp。pymodbus 的 `read_holding_registers` 讀暫存器，`read_coils` 讀線圈。數值可用 `chr()` 或 `bytes.fromhex()` 轉為字元。PLC 檔案用 `strings` 搜尋。
</details>

<details>
<summary>提示 3（直接：關鍵操作）</summary>
1) `nmap -p 502 <目標>` 確認 Modbus。2) Python 用 pymodbus `read_holding_registers(0, N)` 讀取，將每個暫存器值轉 ASCII。3) `read_coils` 讀線圈狀態。4) PLC/HMI 檔案 `strings` 搜尋 `flag{`。5) 組合所有數值與字串得出 flag。
</details>
