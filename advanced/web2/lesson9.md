---
layout: page
title: W209：反序列化 gadget 鏈
---

# W209：反序列化 gadget 鏈


## 為什麼重要

反序列化漏洞發生在應用程式將不可信資料（JSON、XML、PHP serialize、Java Object、Python pickle）還原為物件時，未驗證內容即執行物件方法。攻擊者構造惡意序列化資料，當應用程式反序列化時，會透過一連串方法呼叫（gadget chain）最終達到任意程式碼執行（RCE）、檔案讀取或權限提升。不同語言有不同的序列化格式與 gadget（PHP 的 `PHPGGC`、Java 的 `ysoserial`、Python 的 `pickle`、Node.js 的 `serialize-javascript`），CTF 進階題目常出現需自行組裝 gadget 鏈的場景。


## 核心概念

- **序列化 (Serialization)**：將物件狀態轉換為可儲存或傳輸的格式（字串、位元組）。

- **反序列化 (Deserialization)**：將序列化資料還原為記憶體中的物件，可能觸發物件的魔術方法（如 PHP `__wakeup`、`__destruct`、Java `readObject`、Python `__reduce__`）。

- **Gadget**：應用程式或依賴庫中現有的方法，可被攻擊者串接使用。

- **Gadget Chain**：多個 gadget 依序呼叫，從反序列化觸發點一路達到危險操作（如 `system()`、`exec()`、`file_get_contents()`）。

- **PHPGGC**：PHP 反序列化 gadget 鏈產生器，預設包含許多常見框架（Laravel、Symfony、Monolog）的 gadget。

- **ysoserial**：Java 反序列化 payload 產生器，包含 CommonsCollections、Spring 等 gadget。

- **Pickle**：Python `pickle` 模組在反序列化時會執行 `__reduce__` 回傳的指令，本身即可直接達到 RCE。

- **反序列化注入點**：Cookie、HTTP 參數、JSON Body、檔案上傳、API 請求皆可能是序列化資料的載體。


## 實作步驟

1. 建立一個 PHP 應用，接收使用者傳入的序列化字串並呼叫 `unserialize()`。
2. 建立一個包含危險魔術方法的類別（如 `__destruct` 中呼叫 `file_get_contents($this->file)`）。
3. 構造一個序列化物件，將 `$this->file` 設為 `/etc/passwd`，傳給應用程式，觀察是否讀取檔案內容。
4. 安裝 `PHPGGC`，產生針對特定框架（如 Laravel）的反序列化 payload，嘗試達到 `system('id')`。
5. 建立一個 Python 應用，使用 `pickle.loads()` 反序列化使用者傳入的位元組資料。
6. 撰寫一個 `__reduce__` 回傳 `os.system` 呼叫的類別，序列化後傳給應用程式，觀察是否執行命令。
7. 建立一個 Java 應用，使用 `ObjectInputStream.readObject()` 反序列化，安裝 `ysoserial` 產生 CommonsCollections 鏈 payload。
8. 使用 Burp Suite 或自製腳本將序列化 payload 放入 HTTP 請求（Cookie、參數、JSON Body），觀察伺服器反應。
9. 嘗試將 payload 放入不同注入點（Cookie 值、HTTP Header、JSON 欄位），找出應用程式反序列化的入口。
10. 撰寫一份反序列化漏洞分析報告，記錄觸發點、gadget 鏈路徑與防禦建議。


## 作業清單

- [ ] 建立 PHP 應用，使用 `unserialize()` 處理使用者輸入。

- [ ] 撰寫含 `__destruct` 魔術方法的類別，構造序列化物件讀取 `/etc/passwd`。

- [ ] 使用 `PHPGGC` 產生 Laravel/Symfony 反序列化 payload，嘗試執行命令。

- [ ] 建立 Python 應用使用 `pickle.loads()`，構造 `__reduce__` payload 執行 `id`。

- [ ] 建立 Java 應用使用 `ObjectInputStream`，嘗試 `ysoserial` CommonsCollections 鏈。

- [ ] 將反序列化 payload 放入 HTTP Cookie 與 JSON Body，測試多種注入點。

- [ ] 撰寫防禦建議：避免反序列化不可信資料、改用 JSON、簽名與加密序列化資料、禁止危險魔術方法、使用安全的反序列化庫。

- [ ] 在本地環境驗證防禦後反序列化攻擊失效。

- [ ] 撰寫一份反序列化漏洞偵測腳本，掃描常見的反序列化函數呼叫。

- [ ] 比較不同語言序列化格式的安全性差異（PHP vs Java vs Python）。


## 分級提示與摺疊答案


### 初級：什麼是反序列化漏洞，為什麼危險？

<details>
<summary>提示：應用程式將不可信資料還原為物件時，若未驗證內容，可能觸發物件的魔術方法，導致任意程式碼執行。</summary>

序列化是將物件轉為字串方便儲存或傳輸，反序列化則是還原。若反序列化過程自動呼叫物件方法（如 PHP `__wakeup`、Python `__reduce__`），攻擊者可構造惡意序列化資料，讓應用程式在還原時執行攻擊者控制的指令。
</details>



### 中級：Gadget Chain 是什麼，與單一漏洞有何不同？

<details>
<summary>提示：Gadget Chain 是將應用程式中現有的多個方法依序串接，從反序列化觸發點一路達到危險操作（如 system()），而非單一函數即有漏洞。</summary>

單一漏洞可能是某個函數直接執行使用者輸入；Gadget Chain 則是攻擊者找不到直接危險函數，但發現多個無害方法（如 `__destruct` 呼叫 `toString`，`toString` 呼叫 `file_get_contents`）可串接，形成從反序列化到 RCE 的完整路徑。
</details>



### 進階：如何防禦 PHP 的反序列化攻擊？

<details>
<summary>提示：最佳做法是完全避免對不可信資料使用 `unserialize()`，改用 `json_decode()`；若必須使用，需對類別進行白名單限制並驗證資料完整性。</summary>

將 `unserialize()` 替換為 `json_decode()`（JSON 不會執行物件方法）；若必須反序列化物件，使用 `allowed_classes` 選項僅允許特定類別；對序列化資料加上 HMAC 簽名，反序列化前驗證；移除或重寫危險的魔術方法（`__wakeup`、`__destruct`、`__toString`）。
</details>


---

> ⚠️ 注意：所有實作僅限於你擁有權限或授權的環境，嚴禁未經授權攻擊第三方系統。本課不提供挑戰題目的 flag 或密碼。


## 延伸閱讀與工具

- MDN Web Docs：Same-Origin Policy、CORS、CSP 官方文件。

- PortSwigger Web Security Academy：進階 Web 漏洞實作環境。

- OWASP：各類 Web 漏洞防禦最佳實務指南。

- Burp Suite：攔截代理與自動化掃描工具。


## 總結

本課介紹了本主題的核心概念與實作步驟，請完成作業清單並驗證防禦措施，再進入下一課。
