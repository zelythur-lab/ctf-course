---
layout: page
title: "M109：AWD 攻防概念"
---

# M109 AWD 攻防概念

## 一、為什麼要學這一課

AWD（Attack-With-Defense）是 CTF 的對抗賽制：每隊同時擁有相同的易受攻擊服務，既要攻擊其他隊伍奪取 flag，又要防守自己的服務不被入侵。與傳統 Jeopardy 不同，AWD 強調即時修補、流量監控與服務可用性。理解 AWD 節奏與防禦流程，能讓你在攻防對抗中保持服務上線並持續得分。

## 二、概念重點

1. 賽制結構：每隊一組相同主機（flag server），上面跑幾個易受攻擊服務，flag 定期更新並儲存在服務內。
2. 攻擊面：掃描對方主機、找漏洞（溢位、注入、邏輯）、繞過驗證、讀取 flag、提交給評分系統。
3. 防禦面：修補漏洞（打補丁、封連接埠、改設定）、監控異常流量、確保自身服務可用（uptime 得分）。
4. flag 擷取：flag 常存在服務記憶體、檔案或資料庫，攻擊時需讀取並提交。
5. 腳本化：攻防都需要自動化腳本（掃描、利用、修補、提交），手動來不及。
6. 可用性優先：把自己的服務弄掛會失分，防禦時要測試補丁不會中斷服務。

## 三、實作步驟

### 步驟 1：偵測對方服務

```bash
nmap -sV -p- <對方IP>
```

找出開放連接埠與服務版本，比對題目給定的易受攻擊服務清單。

### 步驟 2：分析漏洞並撰寫利用腳本

以 Web 服務為例，找出 SQL 注入或路徑遍歷，用 Python `requests` 自動化讀取 `/flag`：

```python
import requests
url = f"http://{target}/vuln?page=../../flag"
r = requests.get(url)
print(r.text)
```

### 步驟 3：自動提交 flag

把讀到的 flag 提交給評分系統 API：

```python
requests.post(submit_url, data={"flag": flag, "token": team_token})
```

### 步驟 4：防禦與修補

檢查自身服務的同樣漏洞，應用補丁：
- 封不需要的連接埠（iptables/ufw）。
- 修改易受攻擊的參數或路徑。
- 用 WAF 規則攔截常見攻擊負載。

修補後重啟服務並確認正常運作，避免自身失分。

### 步驟 5：循環執行

用 cron 或 systemctl 定時跑攻擊與防禦腳本，持續掠奪對方 flag 並維護自身服務可用性。

## 四、作業清單

1. 掃描練習主機，找出開放連接埠與易受攻擊服務。
2. 撰寫一支自動化腳本，讀取遠端服務中的 flag 並列出。
3. 撰寫提交腳本，將 flag 送給模擬評分系統。
4. 針對自身練習服務套用一項防禦修補（封埠或改設定），並驗證服務仍可用。
5. 撰寫 AWD 攻防流程筆記，包含掃描、利用、提交、修補四個步驟。

## 五、分級提示與答案

<details>
<summary>提示 1（溫和：方向指引）</summary>
AWD 同時要攻也要守。先用 nmap 找對方開的服務，再找漏洞讀 flag，提交得分；同時修補自己的同樣服務，不要讓自己掛掉。
</details>

<details>
<summary>提示 2（中等：具體做法）</summary>
`nmap -sV -p- <IP>` 找服務。Python `requests` 自動化讀 flag，再 `requests.post` 提交。防禦用 `ufw` 封不需要埠，或修補漏洞程式碼，重啟後測試服務還在線。
</details>

<details>
<summary>提示 3（直接：流程）</summary>
1) nmap 掃描對方主機。2) 撰寫 exploit 自動讀取 /flag。3) POST flag 到評分系統。4) 自身服務套用相同補丁，ufw 封埠，systemctl 重啟並確認可用。5) 用 cron 定時循環攻防，維持 uptime 與得分。
</details>
