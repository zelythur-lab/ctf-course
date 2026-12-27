---
layout: page
title: "F102：磁碟鑑識"
---

# F102：磁碟鑑識

## 為什麼要學這一課

記憶體是瞬間的，磁碟才是持久的證據。幾乎所有 CTF 取證題與實-world 入侵調查，最終都落回到磁碟鏡像：被刪除的檔案、瀏覽紀錄、惡意腳本、系統時間戳、使用者活動。磁碟鑑識教你如何從原始鏡像、分割表與檔案系統中還原事件時間線，並找回「已經刪除」的關鍵證據。

中階重點不在於點圖形介面，而在於理解 Sleuth Kit 原理：分割表（MBR/GPT）、檔案系統（NTFS/FAT/exFAT/ext4）、inode、目錄槽、日誌與未配置空間。掌握這些，你才能看懂工具背後在做什麼，不會在比賽中被假陽性帶跑偏。

## 實作步驟

### 步驟 1：取得與驗證磁碟鏡像
```bash
# 以 dd 建立鏡像（實機操作需小心裝置路徑）
sudo dd if=/dev/sdb of=image.dd bs=4M conv=noerror,sync

# 計算雜湊值供後續完整性驗證
md5sum image.dd
sha256sum image.dd
```
CTF 題目通常直接給 `.dd` / `.raw` / `.E01`，E01 需用 `ewfmount` 掛載後再分析。

### 步驟 2：檢視檔案類型與分割表
```bash
file image.dd
mmls image.dd
fsstat image.dd
```
`mmls` 顯示分割槽與起始 offset，`fsstat` 顯示檔案系統類型、區塊大小、inode 數、卷標與最近修改時間。

### 步驟 3：瀏覽檔案與目錄
```bash
# 列出根目錄
fls -r -o <offset> image.dd

# 找出特定 inode 的檔案名稱
fls -o <offset> image.dd <inode>

# 將檔案導出
icat -o <offset> image.dd <inode> > extracted.pdf
```
搭配 `-r` 遞迴、`-p` 顯示已刪除項目，常能在目錄中看到「已刪除但槽位尚未覆寫」的檔案名稱。

### 步驟 4：建立時間線（MAC 時間）
```bash
# Sleuth Kit 時間線
fls -r -o <offset> -m bodyfile image.dd > body.file
mactime body.file -d 2024-01-01..2024-01-31 > timeline.txt
```
關注 M（修改）、A（存取）、C（變更）時間異常集中在短時間內的檔案，多為攻擊者工具或被竄改的系統檔。

### 步驟 5：從未配置空間找回已刪除檔案
已刪除的檔案內容常仍殘留在未配置區塊：
```bash
# blkls 取出未配置區塊
blkls -o <offset> image.dd > unalloc.dd

# foremost / scalpel 雕刻
foremost -i unalloc.dd -o carved/
```
找出的圖片、文件與壓縮檔，再用 `file` 與 exiftool 確認內容。

## 作業清單

- [ ] 用 `file`、`mmls`、`fsstat` 辨認鏡像的分割表與檔案系統
- [ ] 用 `fls` 列出根目錄，找出 3 個可疑檔案（含已刪除項目）
- [ ] 用 `icat` 將一個可疑檔案導出並以 `file` 確認類型
- [ ] 用 `fls` + `mactime` 建立 24 小時內的檔案活動時間線
- [ ] 用 `blkls` + `foremost` 從未配置空間雕刻出至少 1 個已刪除檔案
- [ ] 撰寫取證簡報：什麼時候、誰、做了什麼、證據在哪個 inode/offset

## 分級提示與摺疊答案

<details>
<summary>初級：mmls 看出多個分割槽，該分析哪一個</summary>
以 `fsstat` 的檔案系統類型與卷標為準，通常最大的那個 NTFS/ext4 分割槽才是主要作業系統分區；offset 值會傳給後續 `fls` / `icat` 的 `-o` 參數。
</details>

<details>
<summary>中級：fls 看到檔案名稱前面有星號 (*) 代表什麼</summary>
星號表示該目錄槽位已標記為已刪除，檔案內容可能仍在區塊中，可用 `icat` 依 inode 嘗試導出，或從未配置空間雕刻。
</details>

<details>
<summary>高級：時間線中 M、A、C 三個時間不一致怎麼解讀</summary>
M=內容修改、A=最後存取、C=inode 中繼資料變更（如權限、重命名）。惡意程式常會「時間戳竊 timestomping」將 M 改成舊日期，但 C 與 A 較難偽造，三者差距過大即為竄改線索。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `mmls image.dd`：起始 offset 2048 區（512 位元組區塊）為主 NTFS 分區。
2. `fsstat -o 2048 image.dd`：NTFS，區塊大小 4096，卷標 `EVIDENCE`。
3. `fls -r -o 2048 image.dd`：發現 `Users/evil/Documents/secret.docx` 已刪除（*）。
4. `icat -o 2048 image.dd 45-128-4 > secret.docx`，`file` 確認為 Microsoft Word 2007+。
5. `mactime` 時間線顯示 14:32 左右大量 System32 檔案被寫入，符合惡意程式安裝時段。
6. `blkls -o 2048 image.dd | foremost -i -` 雕刻出 `00000000.jpg`，exiftool 顯示 GPS 座標。
</details>

---

## 相關工具速查

- dd / guymamer：磁碟鏡像擷取
- mmls / fsstat：分割表與檔案系統資訊
- fls / icat：目錄瀏覽與檔案導出（Sleuth Kit）
- blkls：未配置區塊擷取
- foremost / scalpel / photorec：檔案雕刻
- mactime：MAC 時間時間線

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)