---
layout: page
title: "M107：區塊鏈 CTF 入門"
---

# M107 區塊鏈 CTF 入門

## 一、為什麼要學這一課

區塊鏈題目多與以太坊智慧合約相關，flag 常藏在合約狀態、私鑰或需要呼叫特定函式才會顯現。理解合約編譯後的位元組碼、Storage 佈局、常見漏洞（reentrancy、權限控制缺失），能讓你從合約原始碼或 ABI 中推導出取得 flag 的方法。本課僅介紹概念與實驗工具，不鼓勵對主網合約進行攻擊，也不鼓勵將所學用於非授權的鏈上合約。

## 二、概念重點

1. 以太坊帳戶：外部擁有帳戶（EOA）與合約帳戶，皆有地址與餘額，透過私鑰控制。
2. 智慧合約：用 Solidity 寫成，編譯成 EVM 位元組碼部署在區塊鏈上，部署後程式碼不可篡改。
3. Storage 與 Memory：合約狀態變數儲存於 Storage，索引為 slot，即使標記 private 也仍可讀取，因為區塊鏈資料公開。
4. ABI 與函式選擇器：外部呼叫合約需編碼函式選擇器與參數，view/pure 函式不消耗 Gas 且可免費呼叫。
5. 常見漏洞：reentrancy（重入）、權限檢查缺失（onlyOwner 繞過）、整數溢舊（舊版 Solidity）、delegatecall 濫用、讀取未初始化 storage。
6. 工具鏈：Remix IDE、Foundry、Hardhat、web3.py、ethers.js、Etherscan、cast。

## 三、實作步驟

### 步驟 1：取得合約資訊

若題目給合約地址，上 Etherscan 查看原始碼與 ABI。若無原始碼，用 `cast` 或 web3.py 讀取位元組碼：

```bash
cast code <合約地址>
cast abi-encode "owner()"
```

確認合約是否有原始碼可供直接閱讀。

### 步驟 2：讀取 Storage 私有變數

Solidity 的 `private` 不會隱藏 Storage。用 slot 索引讀取：

```bash
cast storage <合約地址> <slot-index>
```

flag 或私鑰常儲存在某個 storage slot，從 slot 0 開始掃描，直到發現可疑長字串。

### 步驟 3：呼叫合約函式

若合約有 `revealFlag()` 或 `getFlag()` 但需要條件（如 `msg.sender == owner`），先找出 owner 是誰，再用該帳戶呼叫：

```bash
cast call <合約地址> "getFlag()"
cast send <合約地址> "revealFlag()" --private-key <私鑰>
```

view 函式用 `cast call`，會修改狀態的用 `cast send`。

### 步驟 4：偵測權限漏洞

檢查合約是否有缺少 `onlyOwner` 修飾詞的函式，或能改變 owner 的函式。若可直接呼叫管理員函式，即可取得 flag。留意 `initialize` 是否可被重複呼叫。

### 步驟 5：本地部署與偵錯

用 Remix 或 Hardhat 在本地網路部署合約，搭配 debugger 逐步執行，確認哪種輸入能讓合約輸出 flag。本地測試不影響主網，安全又能反覆嘗試。

## 四、作業清單

1. 用 Etherscan 或 `cast code` 檢查題目合約的位元組碼與是否有原始碼。
2. 掃描合約 storage slot 0~20，找出含 flag 或私鑰的儲存值。
3. 找出合約中可公開呼叫且會回傳敏感資訊的函式。
4. 若需要 owner 權限，嘗試繞過權限檢查或冒充 owner 呼叫。
5. 將呼叫過程與取得 flag 的交易紀錄寫成解題筆記。

## 五、分級提示與答案

<details>
<summary>提示 1（溫和：方向指引）</summary>
區塊鏈題目多與智慧合約有關，flag 可能存在合約的 storage 裡，或需呼叫某個函式才會顯現。先看合約原始碼或 ABI。
</details>

<details>
<summary>提示 2（中等：具體工具）</summary>
`cast storage <地址> <slot>` 讀取儲存值，`cast call <地址> "函式名()"` 呼叫唯讀函式。private 變數在 storage 中仍可讀取。Etherscan 能看合約原始碼與事件日誌。
</details>

<details>
<summary>提示 3（直接：關鍵操作）</summary>
1) Etherscan 看原始碼與 ABI。2) `cast storage <地址> 0` ~ `20` 掃描 slot 找 flag/私鑰。3) `cast call <地址> "getFlag()"` 呼叫公開函式。4) 若需 owner，檢查有無沒加 onlyOwner 的管理函式可直接呼叫。5) view 函式用 cast call，不需私鑰即可免費呼叫。
</details>
