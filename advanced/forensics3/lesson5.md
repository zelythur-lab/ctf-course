---
layout: page
title: "F305：行動研究"
---

# F305：行動研究

## 1 為什麼要研究行動鑑識

行動裝置已成為個人與企業的主要計算平台，APP 與作業系統包含豐富的鑑識證據。實際上：

- iOS / Android 檔案系統與 sandbox 機制隔離 APP 資料，但仍有共享儲存與日誌。
- APP 反編譯（dex / ipa）可揭露後門與隱藏行為。
- 聊天應用資料庫（WhatsApp / Signal / Telegram）是通訊證據的核心來源。
- 行動惡意軟體與綁架軟體常透過偽裝 APP 與越獄 / root 進行。
- 行動記憶體與 crash log 可提供執行時狀態證據。

## 2 研究方向

- iOS / Android 檔案系統與 sandbox 結構。
- APP 反編譯：apktool、jadx 與 ipa 解壓。
- 行動惡意軟體行為分析：C2 通訊、竊取權限與持久性。
- 聊天應用資料庫鑑識：msgstore.db、ChatStorage.db 與本地備份。
- 行動 C2 與綁架軟體：惡意 APP 與行動裝置管理（MDM）濫用。
- 行動記憶體與 crash dump：分析應用程式崩潰與記憶體殘留。

## 3 閱讀步驟

1. 學習 Android ART 與 iOS 檔案系統結構，理解資料存放位置。
2. 使用 apktool 與 jadx 反編譯 APK，分析 Smali 與 Java 原始碼。
3. 研究 iOS 權限與 Keychain，理解敏感資料儲存方式。
4. 閱讀聊天應用 SQLite 資料庫結構，理解訊息儲存與刪除機制。
5. 練習用 ADB 與 libimobiledevice 進行行動裝置備份與擷取。
6. 撰寫行動鑑識標準作業程序（SOP）與證據保全清單。

## 4 作業清單

1. 反編譯惡意 APK，找出嵌入的 C2 伺服器位址與竊取權限。
2. 從 WhatsApp msgstore.db 恢復已刪除或封存的訊息。
3. 分析 iOS 權限資料庫（TCC.db）與 Keychain 項目。
4. 提取行動裝置 crash log，分析應用程式異常與潛在漏洞。
5. 使用 ADB 或 libimobiledevice 建立裝置備份，擷取應用程式資料夾。
6. 撰寫行動惡意軟體 IOC 報告，包含 C2、簽章與行為特徵。

## 5 賽題方向

Forensics 行動題目常見型態：

- APK 惡意行為分析：找出隱藏的後門與竊取邏輯。
- 聊天資料庫恢復：從 SQLite 恢復被刪除的訊息與多媒體。
- 行動裝置持久性：找出開機自啟動或裝置管理員濫用。
- APP 資料竊取鑑識：追蹤敏感資料外流路徑。

拆解步驟：

1. 取得行動裝置備份或鏡像，找出目標 APP 的資料目錄。
2. 反編譯 APP，識別網路通訊、檔案存取與權限使用。
3. 開啟聊天應用 SQLite 資料庫，提取訊息表與附件路徑。
4. 檢查裝置日誌與 crash report，尋找惡意 APP 的執行痕跡。
5. 綜合分析，重建資料竊取或間諜活動的完整時間軸。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 先找出 APP 的資料目錄。Android 在 /data/data/<package>，iOS 在 /var/mobile/Containers，這裡通常藏有資料庫與偏好設定。

### 提示 B（中等）

> WhatsApp 的訊息存在 msgstore.db（加密）與 db.crypt12 備份中。若有金鑰檔（key）可解密，否則可從本地備份或 iTunes 備份中找未加密副本。

### 提示 C（直接）

> iOS TCC.db 記錄每個 APP 的權限授權狀態。若一個沒有正當理由的 APP 被授予行事曆或聯絡人存取，即為可疑持久性或竊取行為。

<details>
<summary>練習 1 方向（APK 反編譯）</summary>

用 apktool 將 APK 反編譯為 Smali，再用 jadx 轉成可讀程式碼。搜尋「http」、「socket」、「sendTextMessage」與「DeviceAdminReceiver」等關鍵字，找出 C2 與惡意權限使用。

</details>

<details>
<summary>練習 2 方向（WhatsApp 資料庫）</summary>

msgstore.db 使用 SQLCipher 加密，需 key 資料庫解密。亦可從 Google Drive / iCloud 本地備份或電腦 iTunes 備份中找到未加密的 msgstore.db.crypt12 對應解密資源。

</details>

<details>
<summary>練習 3 方向（iOS 權限分析）</summary>

從 /var/mobile/Library/TCC/TCC.db 查詢 access 資料庫，比對 bundle ID 與服務名稱（如 kTCCServiceAddressBook）。異常授權即為可疑 APP。

</details>

## 7 小結

行動鑑識揭露個人裡裡外外的數位足跡，是現代事件回應的重要一環。掌握 APK 反編譯、聊天資料庫恢復與裝置備份擷取，能有效分析行動類賽題與進行行動裝置鑑識。這也是 Forensics 專家第三批的最後一課。
