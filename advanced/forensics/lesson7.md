---
layout: page
title: "F107：檔案雕刻"
---

# F107：檔案雕刻

## 為什麼要學這一課

當檔案系統損毀、分割表被刪除、或檔案已被刪除且目錄槽位已覆寫時，傳統以 inode / 目錄索引方式找檔案就失效了。檔案雕刻（File Carving）不依賴檔案系統，而是掃描原始位元流，依檔案標頭（magic bytes）、結尾標誌與內部結構，從磁碟鏡像、記憶體 dump 或網路載荷中「雕刻」出檔案。

CTF 檔案雕刻題常給一個原始 `.dd`、記憶體片段或被損毀的檔案系統，要求找出隱藏的圖片、壓縮檔、PDF 或旗標檔案。

## 實作步驟

### 步驟 1：了解常見檔案標頭（Magic Bytes）
```bash
# 檢查原始檔案的開頭位元組
xxd -l 64 challenge.dd
```
常見標頭：
- JPEG：`FF D8 FF`，結尾 `FF D9`
- PNG：`89 50 4E 47 0D 0A 1A 0A`
- PDF：`%PDF`
- ZIP：`PK 03 04`
- GIF：`GIF87a` / `GIF89a`

### 步驟 2：用 foremost 批次雕刻
```bash
# 預設類型全部
foremost -i challenge.dd -o carved/

# 只雕刻特定類型
foremost -i challenge.dd -t jpg,png,pdf,zip -o carved/
```
foremost 會依標頭與結尾切出檔案，輸出至 `carved/` 資料夾，並產生 `audit.txt` 記錄每個檔案的 offset 與大小。

### 步驟 3：用 scalpel 設定自訂規則
```bash
# 編輯 /etc/scalpel/scalpel.conf 開啟想雕刻的類型
# 然後執行
scalpel -c /etc/scalpel/scalpel.conf -o carved/ challenge.dd
```
scalpel 允許自訂標頭、結尾與最大檔案大小，適合雕刻非標準或 CTF 自訂格式。

### 步驟 4：用 photorec 雕刻（強大但較慢）
```bash
photorec /log challenge.dd
photorec 會互動式選擇分割區與檔案系統類型，最後將雕刻結果放至 `recup_dir.1/`。
```
photorec 不依賴副檔名，對嚴重損毀的檔案系統效果較佳。

### 步驟 5：用 binwalk 分析與提取
```bash
# 掃描嵌入檔案與檔案系統
binwalk challenge.dd

# 提取偵測到的檔案
binwalk -e challenge.dd -M
```
binwalk 適合找出壓縮檔內嵌的其他檔案、固體韌體或多層封裝（zip 內 zip）。

### 步驟 6：驗證雕刻結果
```bash
file carved/*
# 若圖片無法開啟，可能是結尾被截斷，可嘗試補上 FF D9（JPEG）或調整大小
exiftool carved/*.jpg
```
驗證用 `file`、`exiftool`、`strings`，確認雕刻出的檔案可開啟並包含預期內容。

## 作業清單

- [ ] 用 `xxd` 檢視鏡像開頭，辨認 3 種以上檔案標頭
- [ ] 用 `foremost` 雕刻出所有可辨識類型的檔案
- [ ] 用 `scalpel` 僅針對特定類型（如 png、zip）雕刻
- [ ] 用 `binwalk -e` 提取嵌入檔案，確認是否有多層壓縮
- [ ] 用 `file` 與 `exiftool` 驗證雕刻出的圖片 / 文件完整性
- [ ] 從雕刻出的檔案中找出旗標或關鍵證據

## 分級提示與摺疊答案

<details>
<summary>初級：foremost 沒雕刻出任何檔案，可能是什麼原因</summary>
確認輸入檔不是空的，且 `-o` 輸出資料夾已存在；若是特殊格式，foremost 預設可能未開啟該類型，需加 `-t` 指定，或改用 scalpel / photorec。
</details>

<details>
<summary>中級：雕刻出的圖片顯示損毀，如何修復</summary>
檢查 `audit.txt` 記錄的大小是否與實際相符；JPEG 常缺結尾 `FF D9`，可用十六進位編輯器補上；PNG 缺 IEND 區塊則較難修復，可嘗試從其他來源補區塊或用 `zsteg` 直接讀取。
</details>

<details>
<summary>高級：檔案被分段儲存（fragmented），雕刻會失敗怎麼辦</summary>
傳統標頭-結尾雕刻無法處理碎片檔案，需檢查檔案系統中繼資料（MFT / inode）找出區塊鏈，或用「郊區雕刻（fragment carving）」概念，將疑似相同檔案的區塊依內容特徵重新拼合，較為進階，CTF 題通常不考此項。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `xxd -l 64 challenge.dd` 開頭見 `FF D8 FF E0`，判定為 JPEG。
2. `foremost -i challenge.dd -t jpg,png,pdf,zip -o carved/` 產出 `00000123.jpg` 等。
3. `carved/audit.txt` 顯示 `00000123.jpg` 起始 offset `0x1A3F00`，大小 45,210 位元組。
4. `file carved/00000123.jpg` 確認為 JPEG 圖片，`exiftool` 顯示無 GPS 但有註解。
5. `binwalk -e challenge.dd` 發現 zip 內嵌另一個 `flag.txt`。
6. 解壓縮後 `flag.txt` 內容為 `FLAG{f1l3_c4rv1ng_r3c0v3r3d}`（範例格式，非實際題目密碼）。
</details>

---

## 相關工具速查

- xxd：檔案標頭（magic bytes）檢視
- foremost：依標頭與結尾批次雕刻
- scalpel：自訂規則雕刻
- photorec：無檔案系統依賴的強力雕刻
- binwalk：嵌入檔案與多層壓縮掃描
- exiftool：雕刻結果完整性驗證

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)