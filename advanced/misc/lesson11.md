---
layout: page
title: "M111：無線安全概念"
---

# M111 無線安全概念

## 一、為什麼要學這一課

無線安全涉及 Wi-Fi、藍牙、Zigbee 等無線通訊的攔截與分析。CTF Misc 題目常提供 pcap 無線封包，目標是從中重建通訊內容、找出 WPA 握手或藍牙配對資訊，進而取得 flag。理解 802.11 幀結構與常見無線弱點，能讓你從無線封包檔中抽出有用資訊。本課僅介紹分析概念，不鼓勵對未授權網路進行抓包或破解，也不鼓勵干擾他人無線通訊。

## 二、概念重點

1. 802.11 幀類型：Management（管理）、Control（控制）、Data（資料），Beacon 幀 broadcast SSID，Probe Request 揭露裝置曾連線過的網路。
2. WPA/WPA2 握手：四步握手（4-way handshake）可攔截後離線破解預共享金鑰（PSK）。
3. 無線加密弱點：WEP 弱且易破解、WPS PIN 暴力、WPA2-PSK 若密碼弱可字典攻擊。
4. 藍牙：配對過程可攔截、Just Works 配對易受 MITM、BLE 廣播包可能含裝置資訊。
5. 檢查工具：Wireshark、aircrack-ng 套件（airmon-ng、airodump-ng、aireplay-ng、aircrack-ng）、Kismet。
6. 法律邊界：只分析題目給的 pcap 檔，不對實體無線網路進行抓包或破解。

## 三、實作步驟

### 步驟 1：開啟無線 pcap

用 Wireshark 開啟 `capture.pcap`，過濾 802.11 封包：

```
wlan
wlan.fc.type_subtype == 0x08   # Beacon
wlan.fc.type_subtype == 0x04   # Probe Request
```

### 步驟 2：找出 SSID 與連線歷史

Beacon 幀廣播 SSID，Probe Request 顯示裝置尋找哪些網路。這些網路名稱本身可能就是 flag 片段或提示。

### 步驟 3：擷取 WPA 握手與破解

找 EAPOL 封包（四步握手），用 `aircrack-ng` 搭配字典破解 PSK：

```bash
aircrack-ng -w rockyou.txt -b <BSSID> capture.pcap
```

取得密碼後，可解密後續資料封包，查看應用層內容（如 HTTP、DNS）。

### 步驟 4：應用層內容分析

解密後，過濾 HTTP 請求與 DNS 查詢：

```
http.request
dns.qry.name
```

flag 常藏在 HTTP GET 參數、Cookie 或 DNS 查詢域名中。

### 步驟 5：彙整發現

把 SSID、握手密碼、應用層內容串聯，組成最終 flag。記錄每個過濾器與發現，作為解題證據。

## 四、作業清單

1. 用 Wireshark 開啟 `challenge/wifi.pcap`，列出所有出現過的 SSID。
2. 找出 EAPOL 四步握手封包，記錄 BSSID 與客戶端 MAC。
3. 用 `aircrack-ng` 搭配字典嘗試破解 WPA-PSK。
4. 解密後過濾 HTTP 與 DNS，找出含 flag 的封包內容。
5. 撰寫無線封包分析報告，說明 SSID、密碼破解過程與最終 flag。

## 五、分級提示與答案

<details>
<summary>提示 1（溫和：方向指引）</summary>
無線題目通常給 pcap，用 Wireshark 開啟。先找 Beacon 幀看 SSID，再找 EAPOL 握手，密碼可用字典破解，解密後看 HTTP/DNS 內容找 flag。
</details>

<details>
<summary>提示 2（中等：具體過濾）</summary>
Wireshark 過濾器：`wlan.fc.type_subtype == 0x08` 是 Beacon，`wlan.eapol` 是握手封包。`http.request` 與 `dns.qry.name` 找應用層內容。`aircrack-ng -w 字典 -b BSSID pcap` 破解 WPA。
</details>

<details>
<summary>提示 3（直接：關鍵步驟）</summary>
1) Wireshark 開 pcap，`wlan.fc.type_subtype==0x08` 找 SSID。2) `wlan.eapol` 找四步握手，記 BSSID。3) `aircrack-ng -w rockyou.txt -b <BSSID> capture.pcap` 破 PSK。4) 解密後 `http.request` 與 `dns.qry.name` 找含 flag 的封包。5) 組合出 flag。
</details>
