---
layout: page
title: "F103：網路流量分析"
---

# F103：網路流量分析

## 為什麼要學這一課

網路流量是入侵過程中最難偽造的證據之一。攻擊者可以刪除本地日誌、修改檔案時間戳，但中間設備與對端主機留下的封包較難全部抹除。PCAP 檔案記錄了完整的連線、協議與載荷，是 Forensics 賽題中最常見的題型之一。

中階流量分析不只是「開 Wireshark 看」，而是要用過濾器快速縮小範圍、還原 TCP 流、提取傳輸物件、分析 DNS 與 HTTP 模式，並辨認資料外洩與 C2 通訊特徵。

## 實作步驟

### 步驟 1：快速掌握封包概況
```bash
# 檢查檔案與封包數量
file capture.pcap
capinfos capture.pcap

# 統計協議分佈
tshark -r capture.pcap -q -z io,phs
```
`capinfos` 給出開始/結束時間、來源目的 IP 數、封包總數，先建立整體印象。

### 步驟 2：用過濾器鎖定可疑流量
```bash
# 只看 HTTP
tshark -r capture.pcap -Y "http"

# 只看 DNS
tshark -r capture.pcap -Y "dns"

# 外連至非內網 IP
tshark -r capture.pcap -Y "ip.src != 192.168.0.0/16 && ip.dst != 192.168.0.0/16"

# 可疑長連線（TCP 重傳多或長時間流）
tshark -r capture.pcap -Y "tcp.analysis.flags"
```
Wireshark 圖形介面同樣適用這些 Display Filter，建議先用 tshark 篩出少數幾個流，再切圖形介面細看。

### 步驟 3：還原 TCP 流與提取檔案
```bash
# tshark 依 conversation 導出 HTTP 物件
tshark -r capture.pcap --export-objects http,./http_objects/

# Wireshark：檔案 -> 封包列表 -> 以太網 -> 追蹤 TCP 流
```
關注上傳檔案（POST /multipart-form-data）、可疑可執行檔、base64 載荷與加密連線後的異常流量量。

### 步驟 4：分析 DNS 與 C2 特徵
```bash
tshark -r capture.pcap -Y "dns.qry.name" -T fields -e dns.qry.name | sort | uniq -c
```
惡意程式常用 DGA 產生大量隨機子網域、或以 DNS 隧道外洩資料；單一主機短時間內查詢數百個不存在網域是強烈異常。

### 步驟 5：尋找旗標與外洩證據
```bash
# 在載荷中搜尋 flag / 關鍵字
tshark -r capture.pcap -Y "frame contains \"flag\"" -T fields -e frame.number

# 找出傳輸量最大的流（可能是外洩）
tshark -r capture.pcap -q -z conv,ip
```
將可疑檔案導出後，用 `file`、`strings`、`binwalk` 確認是否藏有旗標。

## 作業清單

- [ ] 用 `capinfos` / `tshark -z io,phs` 概括 pcap 時間範圍與協議分佈
- [ ] 用過濾器找出所有 HTTP 請求，列出 3 個可疑 URI
- [ ] 追蹤一個可疑 TCP 流並導出其中傳輸的檔案
- [ ] 分析 DNS 查詢，找出查詢次數最多的網域與可能的 DGA 特徵
- [ ] 從流量中找出 1 個可能的外洩連線並說明依據
- [ ] 撰寫流量分析報告：攻擊時間點、來源 IP、目的 IP、協議、證據檔案

## 分級提示與摺疊答案

<details>
<summary>初級：tshark 與 Wireshark 過濾語法差別</summary>
Capture Filter（如 `tcp port 80`）在擷取時決定留下什麼；Display Filter（如 `http`）在已有檔案時決定顯示什麼。tshark `-r` 搭配 `-Y` 是 Display Filter。
</details>

<details>
<summary>中級：如何找出資料外洩連線</summary>
以 `tshark -z conv,ip` 看雙向位元組量，單方向大量上傳且對端為陌生 IP 即為外洩疑慮；再搭配時間戳與應用層載荷內容確認。
</details>

<details>
<summary>高級：加密流量（TLS）還能分析什麼</summary>
無法解密載荷，但可分析 SNI（Client Hello）、憑證發佈者、JA3 指紋、連線頻率與上下行流量大小；這些中繼資料常足以辨認 C2 或惡意網域。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `capinfos capture.pcap`：2024-03-10 09:00~09:30，共 12,403 封包，以 TCP 與 DNS 為主。
2. `tshark -Y "http"`：發現 `POST /upload.php` 至 `203.0.113.77` 傳輸一個可疑 `.exe`。
3. 追蹤 TCP 流後導出 `shell.exe`，`file` 顯示 PE32 可執行檔，`strings` 找到 `FLAG{pcaP_tr4ff1c_4n4lyt1c5}`。
4. DNS 查詢中 `a1b2c3d4.evil[.]com` 出現 342 次，疑似 DGA。
5. 外洩連線：`192.168.1.22:49152 -> 203.0.113.77:443` 上行 8.3 MB，無對應下行。
</details>

---

## 相關工具速查

- tshark / tcpdump：命令列封包擷取與分析
- Wireshark：圖形化流量分析與 TCP 流追蹤
- capinfos：pcap 檔案概略統計
- --export-objects：HTTP 物件導出
- strings / file / binwalk：導出檔案內容檢查

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)