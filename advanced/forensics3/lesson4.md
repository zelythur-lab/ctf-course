---
layout: page
title: "F304：雲端研究"
---

# F304：雲端研究

## 1 為什麼要研究雲端鑑識

雲端基礎設施成為主要攻擊面，傳統以實體磁碟為中心的鑑識需轉向 API、日誌與多租戶環境。實際上：

- 雲端服務模型（IaaS / PaaS / SaaS）與責任分攤模型決定取證範圍。
- AWS CloudTrail、Azure 活動日誌與 GCP 稽核日誌是主要證據來源。
- 容器與 Kubernetes 引入新的取證層（容器層、除錯容器、kube-apiserver 稽核）。
- 無伺服器（Lambda / Cloud Functions）執行環境短暫，取證時機關鍵。
- 跨區域與司法管轄權影響證據取得與法律效力。

## 2 研究方向

- 雲端架構與共享責任模型：客戶與雲服務商各自負責的安全範圍。
- AWS / Azure / GCP 日誌：CloudTrail、活動日誌、稽核日誌與 VPC Flow Logs。
- 容器與 Kubernetes 鑑識：containerd、Docker 層、除錯容器與 kube-apiserver 稽核。
- 無伺服器取證：Lambda 執行記錄與短暫容器快照。
- 雲端快照與磁碟擷取：EBS 快照、Azure 磁碟複製與跨區域取證。
- 跨租戶與司法管轄權：多租戶隔離失敗與跨境證據取得。

## 3 閱讀步驟

1. 學習雲端架構與共享責任模型，界定取證權限範圍。
2. 閱讀 AWS CloudTrail 與 VPC Flow Logs 規格，理解 API 事件記錄。
3. 研究 Docker / Kubernetes 容器鑑識：鏡像層、除錯容器與節點日誌。
4. 學習雲端快照取證與 EBS / 受控磁碟擷取方法。
5. 閱讀雲端事件回應（IR）流程，了解雲端中的遏制與根除步驟。
6. 撰寫雲端鑑識標準作業程序（SOP）與證據保全清單。

## 4 作業清單

1. 分析 CloudTrail 事件，找出異常 API 呼叫（如 CreateUser、AttachRolePolicy）。
2. 從容器鏡像與層中提取可疑檔案與環境變數。
3. 練習 Kubernetes 稽核日誌分析，找出未授權的 pod 建立與 exec。
4. 撰寫雲端鑑識擷取 SOP，涵蓋快照、日誌與容器層。
5. 評估多租戶環境資料隔離風險，找出可能的側頻道洩漏。
6. 模擬雲端事件回應：從偵測到遏制、證據保全與事後檢討。

## 5 賽題方向

Forensics 雲端題目常見型態：

- 雲端日誌異常偵測：從 CloudTrail 中找出惡意 API 序列。
- 容器脫逸鑑識：分析容器逃逸後對主機的存取痕跡。
- 雲端快照檔案恢復：從 EBS 快照中找出已刪除證據。
- IAM 權限濫用追蹤：找出過度授權或被竊取的憑證使用。

拆解步驟：

1. 識別雲端服務商與涉及的服務（EC2、S3、Lambda、EKS 等）。
2. 收集相關日誌來源（CloudTrail、VPC Flow Logs、容器稽核）。
3. 依時間排序 API 呼叫，找出第一個異常事件。
4. 檢查 IAM 政策與角色信任關係，找出權限濫用。
5. 從快照或容器層中恢復相關檔案與環境變數。

## 6 分級提示與摺疊答案

### 提示 A（溫和）

> 不要只看伺服器檔案。雲端證據大多在 API 日誌中，先翻 CloudTrail 與稽核日誌。

### 提示 B（中等）

> 找出短時間內大量的 CreateAccessKey 或 AssumeRole 呼叫，這常是憑證竊取後的權限擴大行為。

### 提示 C（直接）

> 若容器逃逸，檢查 /proc 對主機檔案系統的掛載，或查看 kube-apiserver 稽核中是否有 privileged pod 建立與 exec 記錄。

<details>
<summary>練習 1 方向（CloudTrail 分析）</summary>

用 Athena 或 CloudWatch Logs Insights 查詢 eventName，篩選出 DeleteTrail、StopLogging、CreateAccessKey 與 ModifyVPC 等高風險 API，依 eventTime 排序還原攻擊時間軸。

</details>

<details>
<summary>練習 2 方向（容器鑑識）</summary>

檢查容器鏡像的每一層 (layer)，用 strings 搜尋可疑命令；檢查 /var/log/containers 與 kubelet 日誌，找出異常 exec 或 portForward。

</details>

<details>
<summary>練習 3 方向（快照恢復）</summary>

建立 EBS 快照的新磁碟並掛載至調查執行個體，用 sleuthkit 或 autopsy 分析已刪除檔案與未分配區塊殘留。

</details>

## 7 小結

雲端鑑識從實體磁碟轉向 API、日誌與多租戶環境。掌握 CloudTrail、容器稽核與快照取證，能有效分析雲端類賽題並進行雲端事件回應。下一課將轉向行動研究。
