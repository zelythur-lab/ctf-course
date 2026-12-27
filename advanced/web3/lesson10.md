---
layout: page
title: W310
lang: zh-TW
---

# W310 Web專家主題 Site Isolation（地圖版）

## 概念為什麼

Site Isolation 將不同來源的頁面放入獨立渲染程序，減少跨站資料洩漏風險，但也引入新的程序間通訊與資源分攤機制。在 Site Isolation 啟用前，同一瀏覽器行程內的不同來源頁面可共享記憶體空間，跨站資料洩漏風險較高。啟用後，每個來源皆獨立於渲染程序，跨來源 iframe 與視窗的存取需透過程序間通訊。研究 Site Isolation 可發現跨來源資料存取與程序隔離繞過技術，是現代瀏覽器防禦與攻擊面研究的重要方向。

## 研究方向

- 跨來源 iframe 與視窗的程序分配機制，及不同來源頁面的渲染程序歸屬規則。
- 程序間通訊（IPC）與訊息驗證邊界，特別是跨程序物件代理的型別檢查與來源驗證。
- 共享記憶體與效能資源的隔離邊界，及多程序間的記憶體壓力與快取分攤。
- 服務工作者（Service Worker）與共享資源的存取控制，特別是多來源共享服務工作者的範圍與權限。
- Cross-Origin-Embedder-Policy 與 Cross-Origin-Opener-Policy 標頭，及對隔離邊界的強化作用。
- Spectre 類側通道攻擊與 Site Isolation 的防禦關係，及程序隔離對側通道資料洩漏的緩解效果。

## 閱讀步驟

1. 閱讀 Chromium Site Isolation 設計文件與實作細節，理解程序分配與跨來源隔離機制。
2. 研究跨來源 iframe 與視窗的程序分配與通訊機制，特別是 postMessage 與跨來源物件存取。
3. 追蹤 Site Isolation 相關 CVE 與跨來源資料洩漏案例，分析程序隔離被繞過的根本原因。
4. 分析公開 Spectre 類側通道攻擊與 Site Isolation 的防禦關係，理解程序隔離對側通道的緩解與限制。
5. 建立測試頁面，驗證不同來源頁面的程序分離行為，使用瀏覽器任務管理器觀察渲染程序 ID。
6. 撰寫測試腳本，驗證 Cross-Origin-Embedder-Policy 與 Cross-Origin-Opener-Policy 標頭的隔離強化效果。

## 作業

- 撰寫一份跨來源 iframe 程序分配分析報告，記錄三種頁面嵌入模式下的程序歸屬與隔離行為。
- 使用 Chrome 任務管理器觀察頁面與 iframe 的渲染程序 ID，記錄同一來源與跨來源頁面的程序分配差異。
- 撰寫一份 Cross-Origin-Embedder-Policy 與 Cross-Origin-Opener-Policy 標頭測試報告，列出隔離強化前後的行為差異。
- 建立測試環境，驗證服務工作者註冊與資源快取時的來源隔離邊界，及多來源共享服務工作者的權限。
- 撰寫一份程序間通訊（IPC）訊息驗證安全檢查清單，列出跨程序物件代理的型別檢查與來源驗證項目。

## 賽題方向

- 跨來源資料洩漏與程序隔離繞過，透過程序分配差異達成跨來源資料讀取。
- Site Isolation 旁路與跨站資料讀取，透過 IPC 漏洞或側通道繞過程序隔離。
- 服務工作者共享資源存取控制繞過，透過服務工作者範圍缺失存取跨來源資源。

## 分級提示與答案

<details>
<summary>初級提示</summary>

關注跨來源 iframe 與主頁面是否被分配至相同渲染程序，及訊息傳遞驗證邏輯是否正確檢查來源。
</details>

<details>
<summary>中級提示</summary>

觀察服務工作者註冊與資源快取時，是否正確檢查來源隔離邊界，及共享資源的存取控制是否依據來源分隔。
</details>

<details>
<summary>進階提示與參考方向</summary>

將程序隔離繞過轉為跨來源資料讀取的路徑，需配合側通道分析與 IPC 漏洞利用，建議先在受控環境下重現程序分配行為，切勿在未授權環境測試。
</details>

## 參考資料與延伸閱讀

- Chromium Site Isolation 設計文件與實作細節。
- 跨來源 iframe 與視窗程序分配與通訊機制技術文件。
- Site Isolation 相關 CVE 與跨來源資料洩漏案例分析。
- Spectre 類側通道攻擊與 Site Isolation 防禦關係研究。
- Cross-Origin-Embedder-Policy 與 Cross-Origin-Opener-Policy 標頭規格。
