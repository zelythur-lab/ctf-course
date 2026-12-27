---
layout: page
title: W208：原型污染深入
---

# W208：原型污染深入


## 為什麼重要

JavaScript 中所有物件皆繼承自原型鏈（Prototype Chain），`Object.prototype` 是幾乎所有物件的頂端原型。若攻擊者能透過不安全的物件合併（如 `merge`、`clone`、`set`）將屬性寫入 `Object.prototype`，則所有繼承該原型的物件都會受影響，可能導致拒絕服務、程式碼執行、繞過權限檢查或 XSS。現代前後端框架（Node.js、前端 SPA）廣泛使用物件合併，原型污染是進階 Web 漏洞中影響廣且難以偵測的一類。CTF 題目常出現不安全的 `merge` 函數、JSON 請求污染伺服器端物件、或前端原型污染導致 XSS。


## 核心概念

- **原型鏈 (Prototype Chain)**：物件查找屬性時，若自身沒有則沿 `__proto__` / `prototype` 向上尋找，最終到 `Object.prototype`。

- **污染向量**：不安全的遞迴合併函數（如 `lodash.merge` 舊版）允許使用者輸入 `{"__proto__": {"isAdmin": true}}`。

- **路徑操縱**：透過 `foo["__proto__"]["bar"]` 或 `constructor.prototype` 間接寫入原型。

- **影響**：所有新建立的物件（`{}`、`new Object()`）皆會繼承被污染的屬性，可能導致 `if (user.isAdmin)` 被誤判為 true。

- **原型污染導向的 XSS**：污染 `Object.prototype.toString` 或事件處理常式，導致應用程式輸出惡意內容。

- **伺服器端原型污染 (Server-side Prototype Pollution)**：Node.js 應用透過 JSON 請求污染伺服器端物件，導致 RCE 或權限繞過。

- **Object.freeze(Object.prototype)**：防禦手段，凍結頂端原型防止被寫入。


## 實作步驟

1. 建立一個 Node.js Express 應用，提供一個 `/update-settings` 端點，將請求 JSON 合併到使用者設定物件。
2. 使用不安全的合併函數（如自製遞迴 merge 或舊版 `lodash.merge`），允許 `__proto__` 鍵被遞迴處理。
3. 發送請求：`POST /update-settings` 內容 `{"__proto__": {"polluted": "yes"}}`。
4. 建立一個全新的物件 `const obj = {};`，檢查 `obj.polluted` 是否為 `"yes"`，確認原型已被污染。
5. 嘗試污染 `isAdmin`：`{"__proto__": {"isAdmin": true}}`，然後檢查應用程式中的權限判斷 `if (user.isAdmin)` 是否被繞過。
6. 嘗試污染 `toString` 或 `constructor`，導致應用程式輸出時執行惡意程式碼。
7. 使用 `JSON.parse` 與不安全的 `merge` 結合，從 HTTP 請求 Body 直接觸發伺服器端原型污染。
8. 使用瀏覽器開發者工具 Console 檢查 `({}).polluted` 是否非 `undefined`，確認客戶端原型污染。
9. 嘗試經由 `constructor.prototype` 間接污染原型，繞過僅過濾 `__proto__` 的防禦。
10. 撰寫一個客戶端原型污染的 HTML 頁面，確認 `({}).polluted` 變更。


## 作業清單

- [ ] 建立 Node.js Express 應用，使用不安全的遞迴物件合併函數。

- [ ] 發送含 `__proto__` 的 JSON 請求，確認 `({}).polluted` 被污染。

- [ ] 污染 `isAdmin` 並繞過應用程式的權限檢查。

- [ ] 污染 `toString` 導致應用程式輸出異常內容。

- [ ] 嘗試經由 `constructor.prototype` 間接污染原型。

- [ ] 撰寫一個客戶端原型污染的 HTML 頁面，確認 `({}).polluted` 變更。

- [ ] 撰寫防禦建議：凍結 `Object.prototype`（`Object.freeze`）、使用 `Object.create(null)` 建立無原型物件、擋下 `__proto__` / `prototype` 鍵、升級至安全的合併庫。

- [ ] 在本地環境驗證防禦後原型污染攻擊失效。

- [ ] 撰寫一份原型污染偵測腳本，掃描不安全的合併函數。

- [ ] 測試污染 `Object.prototype` 對不同 JavaScript 物件的影響範圍。


## 分級提示與摺疊答案


### 初級：什麼是原型污染，為什麼會影響所有物件？

<details>
<summary>提示：JavaScript 物件查找屬性時會沿原型鏈向上尋找，`Object.prototype` 是幾乎所有物件的頂端，污染它會讓所有新建立的物件繼承惡意屬性。</summary>

當你建立 `const obj = {}` 時，obj 本身可能沒有 `polluted` 屬性，但它會沿 `__proto__` 找到 `Object.prototype`。若 `Object.prototype` 被寫入 `polluted: "yes"`，則 `obj.polluted` 會回傳 `"yes"`，影響所有未自定義該屬性的物件。
</details>



### 中級：`__proto__` 與 `constructor.prototype` 有何不同？

<details>
<summary>提示：`__proto__` 是物件實例的原型存取子，`constructor.prototype` 是透過建構子函數取得的原型物件，兩者皆可指向同一個 `Object.prototype`。</summary>

`obj.__proto__` 直接存取 obj 的原型；`obj.constructor.prototype` 先取得建構子（如 `Object`）再存取其 `prototype` 屬性。兩者在一般情況下都指向 `Object.prototype`，攻擊者可使用任一路徑寫入原型，但部分防禦僅過濾 `__proto__`，忽略 `constructor.prototype`，成為繞過點。
</details>



### 進階：如何防禦伺服器端原型污染？

<details>
<summary>提示：在合併物件前過濾掉 `__proto__`、`prototype`、`constructor` 等危險鍵，或使用 `Object.create(null)` 建立無原型物件，並將 `Object.prototype` 凍結。</summary>

在合併函數中加入鍵名白名單，拒絕 `__proto__`、`prototype`、`constructor`；使用 `Object.create(null)` 建立不繼承 `Object.prototype` 的純物件；在應用啟動時呼叫 `Object.freeze(Object.prototype)` 防止被寫入；升級 `lodash` 等庫至修正原型污染的版本。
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
