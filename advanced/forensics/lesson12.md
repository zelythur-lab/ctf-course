---
layout: page
title: "F112：Forensics賽題綜合"
---

# F112：Forensics賽題綜合

## 為什麼要學這一課

前面 11 課分別介紹記憶體、磁碟、流量、惡意程式、登錄檔、瀏覽器、檔案雕刻、隱寫、log、行動裝置與雲端取證。實際 CTF Forensics 題目很少只考單一技術，通常將多個證源串在一起：一張記憶體鏡像夾帶 pcap、一個磁碟鏡像裡藏著已刪除的瀏覽器資料庫、一組 log 需搭配雲端 CloudTrail 交叉驗證。

本課的目標是把所有技術串起來，進行完整的 CTF Forensics 解題流程：取得證據、建立時間線、萃取 IOC、交叉驗證、最後寫出清晰的 writeup，讓別人能重現你的推理過程。

## 實作步驟

### 步驟 1：盤點題目給的檔案
先列出所有檔案與類型：
```bash
file *
ls -lah
```
常見組合：`.mem` / `.raw`（記憶體）、`.pcap`（流量）、`.dd` / `.E01`（磁碟）、`.evtx`（登錄檔）、`.jpg` / `.png`（隱寫）、`.log`（日誌）、`.ab` / `.backup`（行動裝置備份）。

### 步驟 2：依證源類型分別分析
- 記憶體：F101 Volatility，找可疑進程與網路連線
- 磁碟：F102 Sleuth Kit，找已刪除檔案與時間線
- 流量：F103 tshark/Wireshark，追 TCP 流、找外連
- 登錄檔：F105 EVTX，重建登入與處理程序
- 瀏覽器：F106 SQLite，找造訪網頁與下載
- 隱寫：F108 zsteg/steghide，從圖片提取旗標
- log：F109 awk，找攻擊模式與來源 IP

每個證源獨立產出初步發現，再標記時間戳。

### 步驟 3：建立統一時間線
將所有證源的時間戳標準化（時區注意，UTC  vs  local），匯總到一個表格：
```
時間 (UTC)     證源        事件                          對應 IP/帳號
2024-07-01 02:10  auth.log   SSH 登入失敗 x50              203.0.113.10
2024-07-01 02:12  Security.evtx 4624 登入成功              administrator
2024-07-01 02:15  capture.pcap TLS 外連至 203.0.113.77:443  203.0.113.77
...
```
找出因果鏈：哪個事件導致下一個，哪個是跳板，哪個是旗標載體。

### 步驟 4：萃取 IOC 與旗標
整理 IOC 表：
- 檔案雜湊（MD5/SHA256）
- 網域 / IP
- 檔案路徑
- 註冊表機碼
- 帳號
將可疑檔案 dump 出來，用 `strings`、`binwalk`、`exiftool`、`zsteg` 找出隱藏的旗標。

### 步驟 5：撰寫 Writeup
好的 Forensics writeup 包含：
1. 題目概況與給的檔案清單
2. 每個證源的分析步驟與工具指令
3. 關鍵發現與時間線（可附圖）
4. 旗標從哪裡來、怎麼提取的
5. 結論與補強建議（可選）

避免只貼旗標，重點在「證據鏈完整，別人能重現」。

## 作業清單

- [ ] 盤點題目全部檔案，用 `file` 分類標記證源類型
- [ ] 對每個證源分別套用對應課程方法（F101~F111）
- [ ] 建立統一時間線，標註至少 5 個關鍵事件與時間戳
- [ ] 萃取 IOC 表（雜湊、IP、網域、檔案路徑、帳號）
- [ ] 從證據中提取旗標並說明提取途徑
- [ ] 撰寫完整 Forensics writeup（含步驟、截圖/指令、時間線、結論）

## 分級提示與摺疊答案

<details>
<summary>初級：檔案太多，不知道從哪個開始</summary>
先用 `file *` 快速盤點，優先分析能立即產出時間錨點的證源（如登錄檔、log、流量），再依時間線去驗證其他證源（記憶體、磁碟）。
</details>

<details>
<summary>中級：不同證源的時間戳對不上，怎麼處理</summary>
先確認時區（本地 vs UTC），記憶體與 EVTX 通常是本地時間，pcap 與 CloudTrail 常為 UTC；統一轉成 UTC 再合併，若仍有 5~10 分鐘誤差，視為同一事件鏈的不同觀察點。
</details>

<details>
<summary>高級：如何確認旗標不是誤導（紅旗）</summary>
旗標應該能從至少兩個獨立證源交叉印證（例如流量中外連的 IP 出現在登錄檔的登入來源，且記憶體中有對應進程）。單一證源的「flag」字串可能是誤導，需驗證其上下文。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `file *`：`mem.raw`（記憶體）、`traffic.pcap`（流量）、`disk.dd`（磁碟）、`Security.evtx`（登錄檔）、`photo.jpg`（隱寫）。
2. Volatility 找出 `powershell.exe` PID 4321 與外連 `203.0.113.99`。
3. tshark 追蹤 TLS 流，導出可疑檔案 `payload.bin`，`strings` 得到 `FLAG{f0r3ns1cs_1s_fun}`（範例格式）。
4. Evtx 顯示 02:15 `administrator` 從 `203.0.113.99` 遠端登入，與流量來源 IP 一致。
5. `photo.jpg` 用 `zsteg` 也得出同樣旗標格式，兩個獨立證源交叉印證。
6. Writeup 記錄：記憶體進程 → 流量外連 → 登錄檔登入 → 圖片隱寫旗標，時間線完整。
</details>

---

## 相關工具速查

- file / ls：題目檔案盤點與類型分類
- Volatility / Sleuth Kit / tshark / evtx_dump：依證源套用對應工具
- jq / awk：時間戳標準化與彙整
- strings / binwalk / zsteg / exiftool：旗標萃取
- Markdown：writeup 撰寫格式

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)