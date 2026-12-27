---
layout: page
title: P306
lang: zh-TW
---

# P306 Pwn專家主題 DMA攻擊（地圖版）

## 概念為什麼

直接記憶體存取（DMA）讓週期裝置可直接讀寫系統記憶體，繞過 CPU 與作業系統的存取控制。DMA 攻擊可導致記憶體竊取、程式碼注入與系統完全控制，是硬體安全研究的核心。DMA 裝置在存取系統記憶體時，若缺乏 IOMMU 隔離或 IOMMU 設定不正確，即可直接讀取敏感資料或寫入惡意程式碼。研究 DMA 攻擊可發現硬體裝置與記憶體存取控制的攻擊面，是實體存取攻擊與硬體滲透測試的關鍵。

## 研究方向

- PCIe 裝置與 DMA 傳輸機制，及裝置對系統記憶體的直接存取路徑。
- IOMMU 與 DMA 記憶體隔離機制，及 IOMMU 設定與頁面表隔離邊界。
- Thunderbolt 與 FireWire 裝置的 DMA 存取，及連接埠裝置的直接記憶體存取權限。
- DMA 記憶體竊取與鍵盤輸入攔截，透過 DMA 讀取系統記憶體中的敏感資料。
- 裝置韌體惡意程式與 DMA 惡意載荷，透過惡意裝置韌體達成 DMA 攻擊載荷。
- DMA 保護技術（如 Kernel DMA Protection）的設定與繞過條件。

## 閱讀步驟

1. 閱讀 PCIe 規格與 DMA 傳輸機制文件，理解裝置對系統記憶體的直接存取路徑與傳輸協議。
2. 研究 IOMMU 對 DMA 記憶體存取的隔離與翻譯機制，及第二層頁面表對 DMA 的設定。
3. 追蹤 DMA 攻擊 CVE 與公開記憶體竊取利用案例，分析 Thunderbolt / FireWire DMA 攻擊的根本原因。
4. 分析公開 Thunderbolt / FireWire DMA 攻擊案例，特別是記憶體竊取與程式碼注入的段落。
5. 建立硬體除錯環境，嘗試對 DMA 裝置記憶體存取進行模糊測試與單步追蹤。
6. 撰寫測試腳本，從 DMA 裝置發送異常記憶體存取請求，觀察系統回應與 IOMMU 隔離行為。

## 作業

- 撰寫一份 PCIe 裝置 DMA 傳輸分析報告，列出三個可能導致記憶體竊取的傳輸模式與裝置存取路徑。
- 使用硬體除錯環境，觀察 IOMMU 對 DMA 記憶體存取的隔離行為，記錄 DMA 頁面表設定。
- 撰寫一份 DMA 裝置韌體惡意程式安全檢查清單，列出裝置韌體簽章驗證與 DMA 存取權限項目。
- 建立測試環境，驗證 Kernel DMA Protection 設定與 IOMMU 隔離效果，觀察 DMA 存取被阻擋的行為。
- 撰寫一份裝置連接埠（Thunderbolt / FireWire）DMA 存取控制安全檢查報告，列出連接埠授權與裝置白名單項目。

## 賽題方向

- DMA 記憶體竊取與敏感資料外洩，透過 DMA 直接讀取系統記憶體中的金鑰與密碼。
- DMA 程式碼注入與系統控制，透過 DMA 寫入惡意程式碼至系統記憶體達成執行。
- 裝置韌體惡意程式與 DMA 惡意載荷植入，透過惡意韌體達成持久性 DMA 攻擊。

## 分級提示與答案

<details>
<summary>初級提示</summary>

關注 DMA 裝置是否在未經 IOMMU 授權的情況下直接存取系統記憶體，及 IOMMU 是否正確啟用與設定。
</details>

<details>
<summary>中級提示</summary>

觀察 IOMMU 對 DMA 記憶體存取的隔離與翻譯機制是否正確設定，及是否存在繞過路徑與設定缺失。
</details>

<details>
<summary>進階提示與參考方向</summary>

將 DMA 攻擊轉為系統完全控制的路徑，需配合硬體記憶體配置與裝置韌體分析，建議先在受控環境下重現 DMA 記憶體存取行為，切勿在未授權環境測試。
</details>

## 參考資料與延伸閱讀

- PCIe 規格與 DMA 傳輸機制文件（PCI-SIG）。
- IOMMU 與 DMA 記憶體隔離機制技術文件。
- DMA 攻擊 CVE 與公開記憶體竊取利用案例分析。
- 公開 Thunderbolt / FireWire DMA 攻擊案例分析。
- Kernel DMA Protection 設定與 IOMMU 隔離效果驗證方法。
