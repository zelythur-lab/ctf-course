---
layout: page
title: "M110：社工與釣魚概念"
---

# M110 社工與釣魚概念

## 一、為什麼要學這一課

社工（社交工程）與釣魚是利用人的心理而非技術漏洞來取得存取權的手段。CTF Misc 題目偶爾會出現釣魚郵件分析、偽登入頁面、聲譽與權威誘導。理解攻擊手法與心理觸發點，能讓你從可疑郵件、網頁或訊息中識出 flag，也能學會如何防護自己與組織。本課僅講概念與分析，不鼓勵對他人進行社工或釣魚，也不鼓勵冒充他人身分取得未授權存取。

## 二、概念重點

1. 社工核心：利用權威、緊急、貪婪、好奇、恐懼等心理，誘導目標採取行動（點擊連結、開啟附件、提供密碼）。
2. 釣魚郵件構成：偽寄件者、惡意連結、惡意附件、誘導語句、偽冒品牌標誌。
3. 偽登入頁面：與正品頁面高度相似，URL 近似（typosquatting）、以 HTTP 而非 HTTPS、欄位名稱可疑。
4. 檢視郵件標頭：`Received`、`SPF`、`DKIM`、`DMARC` 驗證寄件者真實性。
5. 附件分析：惡意 Office 宏、PDF 漏洞、可執行檔偽裝（`.pdf.exe`）。
6. 防禦：多因素驗證、不點不明連結、檢查寄件者網域、安全意識訓練。

## 三、實作步驟

### 步驟 1：檢視郵件標頭

將 `.eml` 檔案用文字編輯器開啟，查看：

```
Received: from ...
Authentication-Results: spf=pass dkim=...
X-Mailer: ...
```

SPF/DKIM 失敗可能表示寄件者偽造。追蹤 `Received` 欄位找出真實來源 IP。

### 步驟 2：分析連結與附件

將郵件中的連結貼進 `urlscan.io` 或 VirusTotal 檢查惡意名譽。附件用 `file` 與 `strings` 檢查，Office 文件用 `olevba` 檢查宏：

```bash
file suspicious.docx
strings suspicious.docx | grep -i "http"
olevba suspicious.docm
```

### 步驟 3：偽登入頁面分析

若題目給一個偽登入頁 HTML，檢查：
- `<form action>` 發送到哪個網域。
- 是否有 `hidden` 欄位存放 token。
- 頁面中是否有旗標格式字串（flag{...}）。

```bash
grep -o 'flag{[^}]*}' phishing.html
```

### 步驟 4：心理觸發點辨識

標記郵件中的誘導詞：「你的帳戶將被停用」、「點此領取獎金」、「緊急發票」。這些觸發點常與 flag 的藏匿位置相關，如附件檔名或郵件標題本身。

## 四、作業清單

1. 分析 `challenge/phishing.eml`，檢查 SPF/DKIM 與寄件者來源。
2. 提取郵件中的可疑連結，用線上掃描工具判斷惡意程度。
3. 用 `olevba` 或 `strings` 檢查附件中的巨集與惡意字串。
4. 分析 `challenge/fake-login.html` 偽登入頁，找出 form 提交位置與隱藏 flag。
5. 撰寫釣魚分析報告，說明攻擊手法、心理誘導點與防禦建議。

## 五、分級提示與答案

<details>
<summary>提示 1（溫和：方向指引）</summary>
社工題目多從釣魚郵件或偽登入頁入手。先看郵件標頭的 SPF/DKIM，再檢查連結與附件，最後搜尋頁面中的 flag 格式字串。
</details>

<details>
<summary>提示 2（中等：具體工具）</summary>
`.eml` 檔直接用文字編輯器開，看 `Received`、`SPF`、`DKIM`。連結用 VirusTotal/urlscan 檢查。附件用 `file`、`strings`，Office 文件用 `olevba` 巨集分析。HTML 頁面用 `grep "flag{"` 搜尋。
</details>

<details>
<summary>提示 3（直接：關鍵操作）</summary>
1) 開 phishing.eml 看 SPF/DKIM 結果與來源 IP。2) 提取連結丟 urlscan.io。3) `strings suspicious.docm | grep -i macro`，用 olevba 看巨集。4) `grep -o 'flag{[^}]*}' fake-login.html` 直接找 flag。5) 整理為分析報告。
</details>
