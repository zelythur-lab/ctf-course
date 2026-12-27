---
layout: page
title: M211
---

# M211 pyjail 深入

## 1. 概念為什麼

Python Jail（pyjail）是 CTF 中常見的沙箱逃逸題型，題目提供受限的 Python 執行環境，禁止直接存取檔案、系統指令與危險內建函式。目標是在限制下執行任意程式碼，讀取 flag 檔案。理解 Python 物件模型、內建函式與類別層級關係，是找出逃逸路徑的關鍵。pyjail 考驗對 Python 語言深層機制的熟悉程度，而非單純的語法知識。

關鍵概念：

- 受限環境：內建函式被移除、__builtins__ 被清空、輸入被過濾。
- 物件模型：一切皆為物件，每個物件皆有 __class__ 與 __bases__。
- 逃逸路徑：透過類別層級找回危險物件，如 os 模組與 file 物件。
- 字元與字串操作：在無法直接輸出關鍵字時，用 chr() 與拼湊組建指令。
- Python 版本差異：Python 2 與 Python 3 的物件模型與內建函式有所不同。

## 2. 實作

進行 pyjail 逃逸：

1. 觀察可用的內建函式與物件，列出未被移除的危險屬性。
2. 透過 `().__class__.__bases__[0].__subclasses__()` 找出所有載入的類別。
3. 在類別清單中尋找可讀取檔案的物件，如 `file`、`warnings.catch_warnings` 或 `os`。
4. 組建「cat flag」或開啟 flag 檔案的指令，在受限環境下執行。
5. 若關鍵字被過濾，使用 `chr()` 與字串拼湊繞過過濾器。
6. 測試不同 Python 版本的逃逸路徑，確認可用路徑。
7. 記錄找到的 payload 與逃逸步驟。

## 3. 作業

1. 給定受限 Python 環境，列出可用的內建函式與危險屬性。
2. 透過 `__subclasses__()` 找出可讀取檔案的類別物件。
3. 撰寫 payload，在受限環境下讀取 flag 檔案內容。
4. 撰寫 pyjail 逃逸分析筆記，說明找到的逃逸路徑。

## 4. 賽題方向附課後

常見賽題類型：

- 在無 builtins 的 Python 環境中讀取 /flag 檔案。
- 透過類別層級找回 os 模組，執行系統指令。
- 在關鍵字被過濾的環境中，用 chr() 拼湊組建指令。
- 分析 Python 版本差異，找出適用於特定版本的逃逸路徑。

課後練習：搭建受限 Python 環境，練習透過 `__subclasses__()` 尋找逃逸路徑。

## 5. 分級提示與答案

<details>
<summary>提示（初級）</summary>

觀察可用的內建函式，嘗試 `().__class__` 與 `().__class__.__bases__` 觀察物件層級。Python 中一切皆為物件，透過類別關係可能找回被隱藏的危險物件。

</details>

<details>
<summary>提示（進階）</summary>

使用 `().__class__.__bases__[0].__subclasses__()` 列出所有載入類別，尋找 `file`、`warnings.catch_warnings` 或與 os 相關的物件。利用這些物件讀取 flag 檔案。

</details>

<details>
<summary>提示（高級）</summary>

若 `cat`、`flag` 或 `open` 等關鍵字被過濾，使用 `chr()` 與字串拼湊組建指令。測試 Python 2 與 Python 3 的差異，找出適用於題目環境的逃逸路徑。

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
