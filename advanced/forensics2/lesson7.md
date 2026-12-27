---
layout: page
title: F207
---

# F207 加密磁碟鑑識

## 1. 概念為什麼

全碟加密（FDE）如 BitLocker、FileVault 與 LUKS 可防止實體存取竊取資料，但也讓鑑識擷取變得複雜。沒有正確金鑰或復原密碼，磁碟內容僅為亂數。鑑識人員需從記憶體、休眪檔、金鑰儲存服務或使用者行為中尋找金鑰殘留，或在系統仍開機時進行即時擷取。了解加密架構與金鑰管理是成功解鎖證據的前提。

關鍵概念：

- 全碟加密：BitLocker（Windows）、FileVault（macOS）、LUKS（Linux）。
- 金鑰加密金鑰（KEK）與資料加密金鑰（DEK）的分層架構。
- TPM 與安全啟動：硬體綁定金鑰與啟動完整性。
- 復原金鑰：BitLutton 復原金鑰、FileVault 復原金鑰與 Microsoft 帳戶備份。
- 休眪檔與頁面檔：可能包含未加密的記憶體頁面與金鑰殘留。

## 2. 實作

進行加密磁碟鑑識流程：

1. 計算磁碟映像檔雜湊值，建立證據鏈。
2. 識別加密類型：檢查 BitLocker 元資料、FileVault 標頭或 LUKS 標頭。
3. 若系統仍開機，進行即時記憶體擷取，尋找金鑰殘留。
4. 搜尋復原金鑰：印刷文件、Microsoft 帳戶、雲端備份與金鑰管理伺服器。
5. 使用 `bdemount`、`libfvde` 或 `cryptsetup` 嘗試掛載加密磁碟。
6. 若取得金鑰，以唯讀方式掛載並擷取檔案，保留檔案系統時間戳。
7. 對擷取檔案計算雜湊並記錄解密過程。

## 3. 作業

1. 給定 BitLocker 加密磁碟映像檔，識別加密元資料並嘗試掛載。
2. 從記憶體映像檔中搜尋可能的金鑰殘留字串與復原金鑰格式。
3. 搜尋系統中的復原金鑰備份檔案與雲端同步紀錄。
4. 撰寫加密磁碟鑑識報告，說明解密步驟與證據保全流程。

## 4. 賽題方向附課後

常見賽題類型：

- 從加密磁碟映像檔中找出隱藏的 flag，需先取得金鑰或密碼。
- 從記憶體中提取 BitLocker 或 FileVault 金鑰殘留，解密磁碟。
- 找出儲存的復原金鑰，解鎖加密容器並擷取機密檔案。
- 分析加密容器標頭，判斷加密演算法與金鑰長度。

課後練習：使用 VeraCrypt 建立加密容器，練習從記憶體與檔案中提取金鑰並解鎖。

## 5. 分級提示與答案

<details>
<summary>提示（初級）</summary>

使用 `file` 與 `blkident` 識別加密磁碟類型。檢查系統中的 `recovery key` 文字檔、雲端備份與印刷文件，這些常是解鎖的直接線索。

</details>

<details>
<summary>提示（進階）</summary>

對記憶體映像檔執行 `bdek` 或 `bitlocker` 金鑰掃描模組，尋找金鑰殘留。若找到金鑰，使用 `bdemount` 以唯讀方式掛載 BitLocker 磁碟。

</details>

<details>
<summary>提示（高級）</summary>

分析 TPM 綁定的金鑰與啟動完整性，判斷是否可在其他硬體上解鎖。將記憶體中的金鑰殘留與磁碟元資料比對，完成全碟解密與檔案擷取。

</details>

## 6. 常見工具與資源

本課常用分析工具與公開資源，供實作與作業參考：

- 檔案分析：file、strings、binwalk、exiftool、CyberChef。
- 記憶體鑑識：Volatility 3、Rekall、LiME、DumpIt。
- 網路封包：Wireshark、tshark、NetworkMiner。
- 行動裝置：ADB、idevice、sqlite3、undark。
- 雲端調查：AWS CLI、Azure CLI、gcloud、CloudTrail。
- 編碼與隱寀：steghide、zsteg、線上解碼平台。

## 7. 實作範例指令

常用指令範例，請依實際環境調整路徑與參數：

- 計算雜湊：`sha256sum 證據.dd`
- 檢視檔案類型：`file 證據.dd`
- 搜尋字串：`strings 證據.dd | grep -i flag`
- 掃描隱藏檔案系統：`binwalk -e 證據.dd`
- Volatility 進程列表：`python3 vol.py -f mem.raw windows.pslist`

## 8. 注意事項與倫理

所有分析請在隔離環境與複本上進行，絕不直接寫入原始證據媒體。涉及個人資料與機密資訊時，遵守相關法規與資料保護原則，避免外洩與濫用。賽題僅供學習與練習使用，請勿對未授權系統進行攻擊或存取。

## 9. 參考閱讀與延伸練習

- 官方文件與工具手冊：Volatility、Wireshark、Autopsy 等工具的官方說明。
- 公開練習資料集：鑑識映像檔、惡意程式樣本庫與 CTF 題庫。
- 社群與論壇：資安社群、CTF 戰隊分享與開源情報資源。
- 延伸練習：嘗試不同類型的證據來源，並撰寫完整的鑑識報告與解題筆記。
