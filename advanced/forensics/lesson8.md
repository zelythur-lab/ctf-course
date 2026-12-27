---
layout: page
title: "F108：隱寫術進階"
---

# F108：隱寫術進階

## 為什麼要學這一課

隱寫術（Steganography）是將資料藏進無害載體（圖片、音訊、影片、文件、甚至空白字元）中，不改變載體外觀。與加密不同，隱寫的目的在於「不讓人懷疑有訊息存在」。Forensics 賽題中，隱藏旗標在圖片的最小有效位元（LSB）、音訊頻譜、文件元資料或 ZIP 備註都很常見。

中階隱寫分析重點在於辨認「哪裡不對勁」：檔案大小異常、元資料可疑、LSB 位元呈現非隨機分佈、音訊有高頻雜訊。接著選對工具提取，不一定需要破解密碼，常只需找出正確的隱藏層。

## 實作步驟

### 步驟 1：檢查檔案完整性與元資料
```bash
file suspect.png
exiftool suspect.png
strings suspect.png | head -50
binwalk suspect.png
```
`exiftool` 可能顯示異常註解、作者或 GPS；`binwalk` 可能發現圖片內嵌了 ZIP 或其他檔案；`strings` 可能直接印出明文旗標。

### 步驟 2：圖片 LSB 隱寫（zsteg / stegseek / steghide）
```bash
# zsteg 適合 PNG / BMP，會嘗試多種 LSB 位元組合
zsteg -a suspect.png

# steghide 提取（需密碼，若無密碼可先嘗試空密碼或常見字典）
steghide extract -sf suspect.jpg -xf extracted.txt

# stegseek 自動嘗試常見密碼（僅 JPEG）
stegseek suspect.jpg wordlist.txt
```
注意：本課不提供挑戰題目的密碼，steghide / stegseek 僅示範工具用法，實戰時請依題目給定提示或嘗試常見弱密碼。

### 步驟 3：音訊隱寫（頻譜分析）
```bash
# 用 Audacity / Sonic Visualiser 開啟音訊
# 切換到頻譜圖（Spectrogram），尋找可疑的文字圖形或高頻雜訊
```
隱藏資訊常出現在人耳聽不到的高頻區段，頻譜圖可將其可視化為文字或圖案。

### 步驟 4：文件與零寬字元隱寫
PDF、Word、HTML 可藏在元資料、物件流、或零寬字元（U+200B、U+200C、U+200D）中：
```bash
# 檢查 PDF 元資料
exiftool document.pdf
pdftotext document.pdf - | strings

# 檢查零寬字元（複製文字後用十六進位檢查）
cat secret.txt | xxd | grep -iE 'e2 80 8b|e2 80 8c|e2 80 8d'
```

### 步驟 5：Arithmetic / 最小有效位元手動解碼
若工具都失敗，用 Python 讀取圖片位元，自行嘗試 LSB 位元 0~7、RGB 通道順序、位元遞增/遞減順序：
```python
from PIL import Image
im = Image.open('suspect.png')
# 範例：讀取最低位元
```
這層屬於進階，建議先用 `zsteg -a` 自動嘗試。

### 步驟 6：驗證提取結果
提取出的檔案用 `file` 確認類型；若是壓縮檔，解壓後再檢查內容；若是文字，直接檢視是否含旗標格式。

## 作業清單

- [ ] 用 `exiftool`、`strings`、`binwalk` 檢查可疑檔案的元資料與內嵌物
- [ ] 用 `zsteg -a` 對 PNG / BMP 嘗試 LSB 隱寫提取
- [ ] 用 `steghide` / `stegseek` 對 JPEG 嘗試提取（視題目給定提示）
- [ ] 用 Audacity / Sonic Visualiser 檢視音訊頻譜圖
- [ ] 檢查文件或文字中是否有零寬字元隱藏資料
- [ ] 驗證提取結果並找出隱藏的旗標或證據

## 分級提示與摺疊答案

<details>
<summary>初級：不知道該用哪個工具</summary>
先依檔案類型選：圖片用 `zsteg` / `steghide`，音訊用頻譜圖，文件用 `exiftool` / `strings`，壓縮檔用 `binwalk`。多數 CTF 隱寫題在第一層就能被 `zsteg -a` 或 `strings` 發現。
</details>

<details>
<summary>中級：steghide 要求密碼，題目沒給怎麼辦</summary>
不要亂猜。先用 `exiftool`、`strings` 檢查圖片內是否有提示文字；有些題目會把密碼藏在圖片註解或鄰近檔案。若確實無提示，可嘗試常見弱密碼（password、secret、ctf），但不應暴力破解。
</details>

<details>
<summary>高級：zsteg 輸出很多雜訊，該怎麼判斷哪一個是真旗標</summary>
尋找符合旗標格式（如 `FLAG{...}`、`CTF{...}`）或可讀英文的輸出；若多層都有資料，依位元深度由淺入深（LSB 位元 0 先）與輸出可讀性判斷，通常第一個可讀結果即為正解。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `exiftool suspect.png` 顯示 Comment 欄位有 `flag{...}` 格式字串（範例）。
2. `binwalk suspect.png` 發現內嵌 ZIP 檔案，`binwalk -e` 解出後找到 `note.txt`。
3. `zsteg -a suspect.png` 輸出 `b1,rgb,lsb,xy : "FLAG{st3g0_lsb_f0und}"`（範例格式）。
4. 音訊頻譜圖中 18kHz 以上區段可見文字圖形「HIDE_ME」。
5. 零寬字元檢查發現 `E2 80 8B` 序列，轉換後得出隱藏訊息。
6. 最終提取出旗標，以 `file` 確認提取檔案為純文字。
</details>

---

## 相關工具速查

- exiftool / strings / binwalk：元資料與內嵌物初探
- zsteg：PNG/BMP LSB 隱寫自動嘗試
- steghide / stegseek：JPEG 隱寫提取（視密碼提示）
- Audacity / Sonic Visualiser：音訊頻譜圖分析
- xxd：零寬字元與位元組層級檢查

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)