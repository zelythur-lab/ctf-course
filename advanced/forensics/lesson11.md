---
layout: page
title: "F111：雲端鑑識概念"
---

# F111：雲端鑑識概念

## 為什麼要學這一課

越來越多資料與服務跑在雲端（AWS、Azure、GCP），傳統「拿到實體磁碟鏡像」的取證模型不再適用。雲端取證的重點轉向 API 日誌、雲端快照、IAM 權限、儲存桶存取記錄與虛擬機器記憶體/磁碟快照。中階 Forensics 解題者應能從雲端日誌中找出誰、何時、呼叫了什麼 API、存取了哪些資源。

雲端鑑識也涉及跨管轄權與多租戶環境，證據可能分散在多個區域與服務中，取證前需確認授權與保存鏈。

## 實作步驟

### 步驟 1：了解雲端取證證源
| 來源 | 說明 |
|------|------|
| AWS CloudTrail | API 呼叫記錄（誰、何時、呼叫什麼、從哪個 IP） |
| AWS S3 伺服器端存取日誌 | 儲存桶物件讀寫記錄 |
| AWS EC2 快照 / EBS | 可製作磁碟快照後以傳統方式分析 |
| Azure Activity Log | Azure 資源管理層操作記錄 |
| GCP Cloud Audit Logs | GCP 管理活動與資料存取記錄 |
| IAM Access Advisor / 認證日誌 | 帳號與金鑰使用情形 |

### 步驟 2：分析 CloudTrail JSON
```bash
# CloudTrail 紀錄為 JSON，可用 jq 濾取
jq '.Records[] | select(.eventName=="ConsoleLogin")' CloudTrail.json

# 找出可疑的 API 呼叫來源 IP
jq -r '.Records[].sourceIPAddress' CloudTrail.json | sort | uniq -c | sort -rn | head -20

# 找出對 S3 的 GetObject / PutObject
jq '.Records[] | select(.eventSource=="s3.amazonaws.com" and (.eventName=="GetObject" or .eventName=="PutObject"))' CloudTrail.json
```
關注來自非預期 IP、非常時段、或異常頻繁的 API 呼叫（如大量 `GetObject` 可能代表資料外洩）。

### 步驟 3：製作與分析雲端磁碟快照
```bash
# AWS 範例（CLI，需授權）
aws ec2 create-snapshot --volume-id vol-xxxx --description "forensics"
aws ec2 copy-snapshot --source-region us-east-1 --source-snapshot-id snap-xxxx
```
取得快照後，掛載到分析用 EC2 或下載後用 Sleuth Kit（F102）分析，與本地磁碟鑑識方法相通。

### 步驟 4：檢查 IAM 與存取金鑰
```bash
# 列出使用者與最近活動
aws iam list-users
aws iam get-access-key-last-used --access-key-id xxx
```
尋找未輪替的長期存取金鑰、過度寬鬆的 IAM 政策（`*` 資源）、或從不尋常地區登入的主控台帳號。

### 步驟 5：建立雲端攻擊時間線
將 CloudTrail、S3 存取日誌、VPC 流日誌（Flow Logs）與 IAM 事件依時間排序，標記：創建實例、上傳/下載物件、修改安全群組、建立存取金鑰、停用日誌等關鍵動作。

## 作業清單

- [ ] 用 `jq` 從 CloudTrail JSON 找出所有 `ConsoleLogin` 事件與來源 IP
- [ ] 找出頻率最高的 `sourceIPAddress`，判斷是否非預期
- [ ] 用 `jq` 篩出對 S3 儲存桶的 `GetObject` / `PutObject` 紀錄
- [ ] 檢查 IAM 使用者與存取金鑰最後使用時間，找出異常金鑰
- [ ] 說明如何從雲端 EC2 製作磁碟快照並以 Sleuth Kit 分析
- [ ] 撰寫一頁雲端取證報告：涉及服務、來源 IP、關鍵 API、時間線、建議處置

## 分級提示與摺疊答案

<details>
<summary>初級：CloudTrail 檔案很大，jq 慢如何縮小範圍</summary>
先用 `grep` 篩出特定 `eventName` 或 `eventSource` 的行，再交給 `jq` 解析；或先依 `eventTime` 排序只取可疑時段的紀錄。
</details>

<details>
<summary>中級：CloudTrail 與 VPC Flow Logs 差別在哪</summary>
CloudTrail 記錄「管理平面 API 呼叫」（誰建立了什麼資源），VPC Flow Logs 記錄「網路層封頭」（哪個 IP 與哪個 IP 通了什麼埠）；兩者互補，分別代表控制層與資料層證據。
</details>

<details>
<summary>高級：攻擊者停用了 CloudTrail，還有什麼證據</summary>
檢查 S3 伺服器端存取日誌、VPC Flow Logs、防火牆日誌、負載平衡器日誌，以及目標實例的作業系統日誌（若可取得快照）；雲端控制平面被停用不代表資料層與網路層完全沒有紀錄。
</details>

<details>
<summary>實作參考答案（摺疊，非題目密碼）</summary>
1. `jq '.Records[] | select(.eventName=="ConsoleLogin")'` 顯示 `203.0.113.55` 在 01:00 登入主控台。
2. 來源 IP 統計中 `203.0.113.55` 出現 1,200 次，遠高於公司辦公室 IP。
3. `GetObject` 對 `s3://company-backups/` 被大量呼叫，推斷備份資料外洩。
4. IAM 金鑰 `AKIA...` 最後使用於 3 個月前，卻在 01:05 被用來呼叫 `CreateAccessKey`，疑似金鑰竊取。
5. 時間線：異地登入 → 建立新存取金鑰 → 大量下載 S3 備份 → 嘗試停用 CloudTrail。
6. 報告建議：撤銷可疑金鑰、鎖定帳號、開啟 S3 版本控制與 CloudTrail 寫入獨立帳戶。
</details>

---

## 相關工具速查

- jq：CloudTrail JSON 篩選與彙整
- AWS CLI / Azure CLI / gcloud：雲端資源與快照操作
- aws ec2 create-snapshot：EBS 磁碟快照製作
- aws iam：使用者與存取金鑰審查
- VPC Flow Logs：雲端網路層封頭記錄

---

[回課程結構](../STRUCTURE.html) | [回課程目錄](../index.html)