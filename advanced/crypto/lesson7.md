---
layout: page
title: "C107：隨機數攻擊"
---

# C107：隨機數攻擊

## 為什麼要學這一課

許多密碼協議與 CTF 題目依賴「隨機數」產生金鑰、nonce、IV、session token 或挑戰值。若隨機數來源可預測、種子（seed）洩漏、或產生器有缺陷，攻擊者就能復現全部隨機序列，破解加密或偽造身份。

本課教你如何從觀察到的輸出反推種子或內部狀態，以及為什麼必須使用密碼學安全偽隨機數產生器（CSPRNG）。理解後，你能在題目看到 `random.seed(time)` 或 `rand()` 時立刻判斷可攻。本課不給出題目 flag。

## 實作步驟

### 步驟 1：識別隨機數來源

確認題目用的是語言內建 random（如 Python random、C rand、Java Random）還是 CSPRNG（os.urandom、secrets、/dev/urandom）。非密碼學產生器通常可預測，是攻擊目標。查看原始碼或輸出分布來判斷。

### 步驟 2：蒐集輸出樣本

從輸出中取得多組隨機值。Python random.getrandbits / randint 可用 MT19937 狀態回復；624 個 32 位元輸出即可完整還原內部狀態，預測以後所有輸出。輸出越多，回復越可靠。

### 步驟 3：破 MT19937 內部狀態

Python 的 random 模組基於 MT19937，每次輸出經過 tempering 變換。透過 untemper 還原 624 個內部狀態字，再用 MT19937 回轉算法預測下一次輸出，或推回種子。untemper 是可逆的位元操作。

### 步驟 4：破時間種子

若種子為 `time.time()` 或時間戳，範圍有限（如近幾秒內）。暴力列舉候選種子，產生隨機序列並與觀察輸出比對，找到匹配者即得種子，可預測過去與未來輸出。範圍越小越快破解。

### 步驟 5：利用預測結果

用復現的隨機序列重新產生金鑰、nonce、IV 或 token，解密密文、偽造簽章或繞過驗證。例如預測 session token 即可冒用使用者身份。將預測值帶回原邏輯驗證。

### 步驟 6：驗證與防禦

將預測的隨機值帶入原邏輯，確認輸出一致。防禦：永遠用 CSPRNG（Python secrets、os.urandom），不要用時間當種子，不要將 random 輸出直接當密鑰。

## 常見陷阱與除錯

- 不要假設所有 random 都是 MT19937：不同語言與版本使用不同演算法，先確認。
- 624 個輸出是 MT19937 完整狀態所需最少數量，較少時無法可靠回復。
- 時間種子暴力破解的範圍需合理估計，範圍太大會導致時間過長。
- 預測的隨機值若用於密鑰，須確認密鑰派生方式是否直接使用該隨機值。

## 作業清單

- [ ] 識別題目使用的隨機數產生器，判斷是否為 CSPRNG。
- [ ] 蒐集足夠輸出樣本（如 Python random 取 624 個 32 位元值）。
- [ ] 實作 MT19937 untemper 與狀態回復，預測下一個隨機值。
- [ ] 對時間種子進行暴力破解，比對輸出找出正確種子。
- [ ] 用復現隨機序列解密密文或偽造 token，並驗證成功。
- [ ] 撰寫隨機數使用檢查清單：CSPRNG、種子來源、輸出暴露範圍。

## 分級提示與摺疊答案

<details>
<summary>提示 A（入門）：為什麼語言內建 random 不安全？</summary>
Python random、C rand 等是偽隨機數產生器，經過固定演算法從種子展開。種子已知或可推測時，全部輸出皆可預測，不適合產生金鑰、token 或 nonce。
</details>

<details>
<summary>提示 B（中階）：MT19937 為什麼 624 個輸出就能破解？</summary>
MT19937 內部狀態為 624 個 32 位元字。每次輸出經過可逆的 tempering，untemper 後可還原一個狀態字；收集 624 個即完整還原狀態，之後可完全複製產生器。
</details>

<details>
<summary>提示 C（進階）：時間種子如何限制搜尋範圍？</summary>
若種子為 Unix 時間戳，只需在合理區間（如題目上傳時間前後幾秒到幾小時）內暴力列舉，對每個候選種子產生序列並與觀察輸出比對，匹配即為正確種子。
</details>

<details>
<summary>參考答案（摺疊，僅供自檢，不含題目 flag）</summary>
MT19937：untemper 每個輸出還原狀態字，重建 624 字狀態，預測後續。時間種子：遍歷時間區間，random.seed(candidate)，比對輸出。利用：重現金鑰/nonce/token 解密或偽造。防禦：secrets.token_bytes()、os.urandom、不以時間當 seed。
</details>

---

[回 Crypto 課程目錄](STRUCTURE.html) | [回課程目錄](../index.html)
