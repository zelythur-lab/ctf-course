---
layout: page
title: "F101：記憶體鑑識"
---

# F101：記憶體鑑識

## 為什麼要學這一課

記憶體（RAM）是電腦運行時的即時工作區，揮發性極強，一旦重開機或斷電，內容就會消失。很多惡意程式只駐留在記憶體中，不寫入磁碟，傳統磁碟鑑識根本找不到痕跡。記憶體鑑識能擷取執行中的程序、開啟的網路連線、載入的 DLL/模組、甚至明碼密碼與金鑰，是中階取證的必修技能。

CTF 記憶體題通常給你一個 `.mem` 或 `.raw` 的記憶體鏡像，要求你找出隱藏的進程、可疑的命令列、網路外連，或是從記憶體中雕刻出旗標。本課使用 Volatility 3，業界開源記憶體取證工具的標準。

## 實作步驟

### 步驟 1：準備記憶體鏡像
如果你要自己練習擷取，Windows 可用 WinPmem / DumpIt，Linux 可用 LiME 或讀取 `/proc/kcore`（需 root）。CTF 題目通常直接提供鏡像檔，略過此步。

```bash
# 檢查檔案類型
file challenge.mem
# 期待輸出：Windows memory dump / Linux crash dump 或 data
```

### 步驟 2：安裝 Volatility 3
```bash
python3 -m pip install volatility3
vol.py -h
```

### 步驟 3：判斷作業系統與版本（imageinfo）
記憶體鑑識的第一步一定是確認鏡像來自哪種 OS，否則後續插件會失效。

```bash
vol.py -f challenge.mem windows.info
# Linux 用：
vol.py -f challenge.mem linux.info
```
輸出會顯示 OS 版本、建置編號、KDBG / 符號表位置，記下建議的 Symbol Table 名稱。

### 步驟 4：列出進程與關聯
```bash
# Windows
vol.py -f challenge.mem windows.pslist
vol.py -f challenge.mem windows.pstree
vol.py -f challenge.mem windows.cmdline
vol.py -f challenge.mem windows.envars

# Linux
vol.py -f challenge.mem linux.pslist
vol.py -f challenge.mem linux.pstree
vol.py -f challenge.mem linux.cmdline
```
注意進程名稱拼錯（如 `svchost.exe` 變成 `svch0st.exe`）、父子關係不合理（檔案總管被 cmd.exe 啟動）、沒有父進程的孤立進程。

### 步驟 5：檢視開啟的網路連線
```bash
vol.py -f challenge.mem windows.netscan
vol.py -f challenge.mem windows.connections
vol.py -f challenge.mem linux.netstat
```
關注外連至陌生 IP、非標準埠、長時間維持的連線（可能是 C2 通道）。

### 步驟 6：偵測隱藏 / 注入的程式碼
```bash
vol.py -f challenge.mem windows.malfind
vol.py -f challenge.mem windows.vadinfo
```
malfind 會標記記憶體區域中可執行但無對應檔案的區塊，常見於進程反填（Process Hollowing）與 DLL 注入。

### 步驟 7：從記憶體中提取可疑檔案
對可疑進程 dump 記憶體區塊，再用 strings / binwalk 找旗標：
```bash
vol.py -f challenge.mem windows.memmap --pid <PID> --dump
strings -n 8 dumpfile | grep -i flag
```

## 作業清單

- [ ] 安裝 Volatility 3 並跑通 `windows.info` / `linux.info`
- [ ] 從提供的記憶體鏡像列出所有進程，找出 3 個可疑進程
- [ ] 列出網路連線，找出 1 個外連 IP 與對應埠
- [ ] 用 malfind 找出 1 個可疑記憶體區塊並 dump 出來
- [ ] 用 strings 在 dump 出的記憶體中搜尋旗標字串
- [ ] 撰寫一頁取證筆記，記錄每個插件的輸出與你的判斷依據

## 分級提示與摺疊答案

<details>
<summary>初級：不知道從哪個插件開始</summary>
一定要先跑 `windows.info` / `linux.info` 確認作業系統，Volatility 會根據 OS 自動選用正確的符號表，後續插件才不會報錯。
</details>

<details>
<summary>中級：pslist 與 pstree 差別在哪，該怎麼找隱藏進程</summary>
pslist 從 EPROCESS 鏈結串列讀取，惡意程式可將自己從鏈結中 unlink 來隱藏；pstree 從父子關係重建。兩者結果不一致時，缺失的進程很可能是被隱藏的。可用 `windows.psscan` 掃描記憶體中殘留的 EPROCESS 物件，通常能找回被 unlink 的進程。
</details>

<details>
<summary>高級：malfind 發現可疑區塊後如何確認是否真惡意</summary>
不要只看標記，要結合：該區塊是否有對應檔案（vadinfo）、進程是否正常應該載入該區塊、區塊內是否有可執行指碼（MZ/PE 標頭）、與 netscan 中的外連 IP 是否有時間關聯。三者同時吻合才可定為高可信惡意程式碼。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `vol.py -f challenge.mem windows.info` 確認為 Windows 10 1909，Symbol Table 為 `Windows10x64`。
2. `windows.pslist` 發現 `notepad.exe` PID 1234 無父進程且啟動時間可疑。
3. `windows.netscan` 顯示 `192.168.1.50:4444` → `203.0.113.66:443` 維持長連線。
4. `windows.malfind` 在 PID 1234 中標記一個 RWX 區塊，無備援檔案。
5. `windows.memmap --pid 1234 --dump` 輸出 `1234.dmp`，`strings 1234.dmp | grep -i flag` 找到 `FLAG{mem0ry_d0mp_4n4lys1s}`。
</details>

---

## 相關工具速查

- Volatility 3：記憶體取證主力（pslist、pstree、cmdline、netscan、malfind、memmap）
- WinPmem / DumpIt：Windows 記憶體擷取
- LiME / /proc/kcore：Linux 記憶體擷取
- strings / binwalk：從記憶體 dump 中尋找字串與檔案

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)