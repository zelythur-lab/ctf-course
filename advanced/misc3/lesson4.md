---
layout: page
title: "M304：無線研究"
---

# M304：無線研究

## 1 為什麼要研究無線安全

無線通訊無邊界，訊號可被竊聽與重放，是物聯網與行動裝置的重要攻擊面。研究無線安全能幫你理解射頻協議與實體層漏洞。實際上：

- WPA2 / WPA3 握手可被擷取並離線破解（KRACK 與密碼字典攻擊）。
- 藍牙與 BLE 常有未受保護的配對與服務存取。
- Zigbee 與 LoRa 用於物聯網，鍵管理與加密常較弱。
- SDR（GNU Radio）可解調與重放未知無線協議。
- RFID / NFC 卡片 UID 可被克隆與重放。

## 2 研究方向

- Wi-Fi 安全：WPA2 / WPA3 握手、KRACK 與 PMKID 攻擊。
- 藍牙與 BLE：掃描、配對與 GATT 服務存取。
- Zigbee / LoRa 與 Sub-GHz：物聯網協議與鍵管理。
- SDR 與無線電協議逆向：GNU Radio 與 RTL-SDR 擷取與解調。
- RFID / NFC：UID 克隆、重放攻擊與模擬卡片。
- 無線側信道與干擾：訊號強度分析與阻斷服務。

## 3 閱讀步驟

1. 學習 Wi-Fi 四次握手與 RSN IE 結構，理解 PMK  derivation。
2. 研究 WPA3 SAE 與 KRACK 重安裝攻擊機制。
3. 學習 BLE 廣播與連線，理解 GATT 服務與特徵值。
4. 用 GNU Radio 擷取與解調簡單無線協議（ASK / FSK）。
5. 研究 RFID / NFC UID 讀取與重放工具（Proxmark3 概念）。
6. 撰寫無線攻擊防禦建議與頻譜監控清單。

## 4 作業清單

1. 用 aircrack-ng 擷取 WPA 握手，並以字典進行離線破解。
2. 用 Ubertooth / bleah 掃描 BLE 設備，列出服務與特徵值。
3. 用 GNU Radio 接收並解調 433 MHz 簡單遙控訊號。
4. 讀取 RFID 卡片 UID，嘗試重放至門禁讀卡機。
5. 分析 WPA3 SAE 握手與 WPA2 的差異與防護重點。
6. 撰寫無線網路安全評估報告，涵蓋 Wi-Fi、藍牙與物聯網協議。

## 5 賽題方向

Misc 無線研究題目常見型態：

- WPA 握手破解：從 pcap 提取握手並離線猜測預共享金鑰。
- BLE 設備存取：連線並讀取未受保護的 GATT 特徵值。
- SDR 協議逆向：從射頻擷取檔案還原控制指令。
- RFID 重放：擷取卡片 UID 並模擬存取。

拆解步驟：

1. 識別無線頻段與協議（Wi-Fi 2.4/5 GHz、BLE 2.4 GHz、Sub-GHz）。
2. 擷取空中介面封包或射頻訊號（pcap 或 I/Q 樣本）。
3. 對 Wi-Fi，提取四次握手與 PMKID，準備字典攻擊。
4. 對 BLE，掃描廣播並連線，讀取可讀寫的 GATT 特徵值。
5. 對 SDR，解調訊號並比對已知協議碭碼，還原控制指令。
6. 驗證攻擊可行性，並記錄所需設備與時間。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 不要只看上層協議。無線訊號在空中傳輸，先確認頻段與調變方式，再決定用什麼工具擷取。

### 提示 B（中等）

> WPA2 四次握手的 EAPOL 封包中包含 nonce 與 MIC，可用 aircrack-ng 與字典離線破解預共享金鑰。

### 提示 C（直接）

> RFID 低頻卡片常只傳送固定 UID。用 Proxmark3 或類似工具讀取 UID 後，以 T5577 卡片模擬即可重放進入門禁系統。

<details>
<summary>練習 1 方向（WPA 握手）</summary>

用 airodump-ng 擷取目標 AP 的 EAPOL 四次握手至 pcap，再用 aircrack-ng -w wordlist.txt pcap 進行離線字典攻擊，找出預共享金鑰。

</details>

<details>
<summary>練習 2 方向（BLE 掃描）</summary>

用 hcitool lescan 或 bleah 掃描附近 BLE 設備，取得 MAC 與 UUID。連線後用 gatttool 列出服務，讀取未授權保護的特徵值（如裝置名稱與感測器資料）。

</details>

<details>
<summary>練習 3 方向（SDR 解調）</summary>

用 RTL-SDR 與 GNU Radio 接收 433 MHz 訊號，經過低通濾波與解調（ASK/FSK），觀察位元序列，與按鈕按下/放開的訊號比對，還原遙控碼。

</details>

## 7 小結

無線安全將攻擊面延伸到射頻與物理空間，是物聯網與行動安全的重要一環。掌握 Wi-Fi、藍牙、SDR 與 RFID 的分析方法，能有效分析無線類賽題並評估無線通訊風險。下一課將轉向區塊鏈研究。
