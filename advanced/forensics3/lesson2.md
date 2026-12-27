---
layout: page
title: "F302：記憶體深入"
---

# F302：記憶體深入

## 1 為什麼要研究記憶體鑑識

記憶體保存系統執行時的真實狀態，是磁碟無法提供的證據。進階惡意軟體常僅駐留記憶體而不落地，傳統檔案鑑識難以發現。實際上：

- 記憶體保存執行中的進程、模組、網路連線與鑰。
- 注入代碼與 hollowed 進程僅存在於記憶體中。
- 加密金鑰與雜湊常在記憶體中殘留，可用於解密其他證據。
- Windows 與 Linux 內核物件可揭露 rootkit 與鑰攔截。

## 2 研究方向

- 記憶體擷取：LiME、WinPmem、DumpIt 與快照機制。
- Volatility 3 框架：插件、符號表與內核對應。
- 進程 / 線程 / 模組重建：pslist、pstree、dlllist。
- 代碼注入偵測：DLL hollowing、reflective DLL 與 process hollowing。
- 加密金鑰與雜湊殘留：從記憶體中提取可用於證據解密的資料。
- Windows / Linux 內核記憶體分析：物件與回調鑰攔截。

## 3 閱讀步驟

1. 理解記憶體分頁與虛擬位址轉換基礎。
2. 學習 Volatility 3 框架與符號表（Windows PDB / Linux System.map）。
3. 閱讀進程注入技術：DLL hollowing、reflective DLL 與 process hollowing。
4. 研究內核物件與回調鑰攔截（SSDT、IDC、注冊表回調）。
5. 練習從真實記憶體 dump 中分析惡意程式。
6. 撰寫記憶體鑑識標準作業程序（SOP）。

## 4 作業清單

1. 使用 Volatility3 pslist 與 pstree 排查可疑進程與親子關係。
2. 提取可疑進程記憶區，並用 YARA 規則掃描惡意特徵。
3. 從 dump 中重建命令列參數與網路連線（netscan）。
4. 偵測代碼注入（malfind、hollowfind、vadtree）。
5. 尋找殘留在記憶體中的加密金鑰或訊息雜湊。
6. 撰寫記憶體鑑識報告，包含擷取方法、發現與應變建議。

## 5 賽題方向

Forensics 記憶體題目常見型態：

- 記憶體惡意程式偵測：找出只在記憶體中運行的後門。
- 進程注入鑑識：識別 hollowed 或注入的進程。
- 金鑰 / 密碼從記憶體提取：解密磁碟檔案或通訊內容。
- 隱藏進程揭露：找出未列於 pslist 但存在於內核物件中的進程。

拆解步驟：

1. 確認記憶體 dump 的作業系統版本與符號表。
2. 執行 pslist / pstree，找出異常父子進程關係。
3. 用 malfind / hollowfind 掃描可疑記憶區域。
4. 將可疑記憶區塊 dumpl 至檔案，做靜態與動態分析。
5. 尋找殘留的明文密碼、金鑰或 C2 位址。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 先不要找檔案。用 Volatility 列出所有進程，找出名稱奇怪或沒有父進程的可疑項目。

### 提示 B（中等）

> 使用 malfind 掃描進程記憶，找出權限設定為 RWX 且內容非標準的區塊，這常是 shellcode 或注入模組所在。

### 提示 C（直接）

> 若進程在 pslist 中看不見，但可在內核 EPROCESS 鏈結中找到，則可能是被 unlink 隱藏的進程；用 psscan 而非 pslist 可揭露它。

<details>
<summary>練習 1 方向（Volatility 排程）</summary>

執行 python3 vol.py -f mem.raw windows.pslist，觀察 Parent PID 與起始時間。異常的 explorer.exe 子進程或系統程序啟動可疑子進程，值得深入。

</details>

<details>
<summary>練習 2 方向（代碼注入）</summary>

使用 malfind 插件列出每個進程的私人記憶區。若某區塊有執行權限且內容以 0x4D5A (MZ) 或 shellcode 開頭，很可能是注入模組。

</details>

<details>
<summary>練習 3 方向（記憶體金鑰提取）</summary>

用 strings 或自製腳本從 dump 中搜尋 AES / RSA 金鑰格式，或尋找已知明文對應的加密鑰殘留，再用此鑰解密磁碟上的密文檔案。

</details>

## 7 小結

記憶體鑑識揭露執行時的真實系統狀態，是對抗僅駐留記憶體惡意軟體的關鍵。掌握 Volatility 3 與進程注入偵測，能有效分析記憶體類賽題與進行進階事件回應。下一課將轉向反反鑑識。
