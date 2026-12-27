---
layout: page
title: "M102：OSINT"
---

# M102 OSINT

## 一、為什麼要學這一課

OSINT（開源情報）是不主動滲透目標、僅用公開資料蒐集情報的技術。在 CTF Misc 與實戰偵察中，經常需要從一張照片、一個用戶名、一個網域反推出旗標。學 OSINT 能讓你從零線索開始，透過反向圖片搜尋、WHOIS、DNS、社群媒體留痕，拼湊出目標的真實身分與位置。

## 二、概念重點

1. 被動偵察：不與目標伺服器直接交互（或只做最小互動），避免留下攻擊者痕跡。
2. 照片中的隱藏資訊：EXIF 經緯度、拍攝時間、相機型號、縮圖殘留。
3. 網域與 DNS 情報：WHOIS 註冊人、記錄歷史、子域名列舉、DNS zone transfer。
4. 社群媒體足跡：用戶名一致性、地理標記、照片反向搜尋、公開貼文時間戳。
5. 搜尋引擎進階操作：site:、filetype:、inurl:、intitle: 搭配 Google dorks。
6. 合法與道德：只使用公開可取得資料，不暴力破解、不社工、不進入非公開系統。

## 三、實作步驟

### 步驟 1：照片 EXIF 與地理資訊

下載題目圖片，用 `exiftool` 檢視中繼資料：

```bash
exiftool target.jpg
```

關注 `GPS Latitude`、`GPS Longitude`、`DateTimeOriginal`、`Software`。若有經緯度，直接貼進 Google Maps 定位。若無 GPS，看拍攝場景特徵再用反向圖片搜尋。

反向圖片搜尋：Google Lens、Yandex Images、TinEye，尋找同圖出處與發布者。

### 步驟 2：網域 WHOIS 與 DNS

```bash
whois example.com
dig example.com ANY
dig axfr example.com @ns1.example.com
subfinder -d example.com
```

查註冊人信箱、建立日期、網域伺服器，嘗試 zone transfer 取得全區記錄。用 `subfinder` 或 `amass` 列舉子域名，找出可能藏 flag 的開發環境。

### 步驟 3：用戶名與社群媒體追蹤

若題目給一個用戶名 `ctfplayer2024`，用 `sherlock` 檢查該用戶名在各平台是否被註冊：

```bash
sherlock ctfplayer2024
```

再到該平台公開頁面查看貼文、地理標記、關聯帳號。使用搜尋引擎語法：

```
site:twitter.com "ctfplayer2024"
filetype:pdf "target-company.com"
```

### 步驟 4：陣容拼湊與 flag 定位

把所得資訊整理：照片拍攝地 → 城市 → 網域註冊地 → 社群帳號 → 公開貼文中的提示。flag 常藏在某個公開 pastebin、GitHub Gist、或被標註地點的照片描述裡。

## 四、作業清單

1. 分析 `challenge/photo.jpg` EXIF，取得拍攝經緯度並標註地點。
2. 反向圖片搜尋同一張照片，找出原始發布平台與用戶名。
3. 對 `challenge-target.com` 執行 WHOIS 與子域名列舉，找出三個子域名。
4. 用搜尋引擎 dorks 找出該目標公開上傳的 PDF，其中包含 flag 片段。
5. 將五個線索串聯，寫出完整的偵察報告與最終 flag。

## 五、分級提示與答案

<details>
<summary>提示 1（溫和：方向指引）</summary>
照片裡的 GPS 資訊在 EXIF 中，用 exiftool 查看。網域資訊用 whois 與 dig。用戶名可以用搜尋引擎或 sherlock 找關聯帳號。
</details>

<details>
<summary>提示 2（中等：具體工具）</summary>
exiftool target.jpg 看 GPS Latitude/Longitude。whois example.com 看註冊人。dig axfr 嘗試區域傳輸。sherlock <用戶名> 查社群平台。site: 與 filetype: 用於 Google dorks。
</details>

<details>
<summary>提示 3（直接：關鍵指令）</summary>
exiftool challenge.jpg | grep -i gps。whois challenge-target.com。subfinder -d challenge-target.com。site:challenge-target.com filetype:pdf。最終 flag 通常出現在搜尋到的公開文件描述或貼文中。
</details>
