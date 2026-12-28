---
layout: track
title: "Crypto 密碼學"
---

編碼不是加密：古典密碼、XOR、hash 爆破、RSA、AES 與模式弱點。從編碼與古典密碼開始，逐步建立到 RSA 與對稱加密的基礎概念。

## 會學到什麼

從 Base64/hex/ROT13 辨識編碼，進 Caesar/Vigenère 與單字節 XOR 爆破，學 MD5/SHA 雜湊與密碼爆破（john/hashcat 概念），再到 RSA 基礎（質數、模運算、小 e 攻擊概念）與 AES 對稱加密（ECB 洩漏、padding oracle 概念）。讀完能判斷常見加密強弱與基本攻擊思路。

<details class="unit-group track-group">
<summary><span>課程地圖</span><span class="course-group-meta">2 項</span></summary>
<ul>
<li><strong>基礎：Lesson 43-47（5 課）</strong>，編碼 vs 加密、古典密碼與 XOR、hash 與密碼爆破、RSA 基礎、對稱加密與模式弱點。</li>
<li><strong>中階 C1xx（規劃中）</strong>，RSA 攻擊實作、ECC 基礎、padding oracle 實作；進階 C2xx：格攻擊、側信道、零知識證明概念。</li>
</ul></details>

## 怎麼開始

還沒讀過網路與 Linux 地基的人，先從[基礎階段](basic.html) Lesson 1 開始，不要直接跳進來。有地基後照順序讀完下面基礎課、作業做完，再接中階 C1xx（講義寫好會在 tracks/intermediate.md 補連結）。

<details class="unit-group track-group">
<summary><span>全部課程</span><span class="course-group-meta">5 課 · 1 個單元</span></summary>
<div style="padding:12px 12px 4px">
<details class="unit-group track-group">
<summary><span>基礎課程（Lesson 43-47）</span><span class="course-group-meta">5 課</span></summary>
<ul>
<li><a href="../lessons/unit9-lesson1.html">Lesson 43：編碼不是加密（Base64、hex、ROT13）</a></li>
<li><a href="../lessons/unit9-lesson2.html">Lesson 44：古典密碼與 XOR（Caesar、Vigenère、單字節 XOR 爆破）</a></li>
<li><a href="../lessons/unit9-lesson3.html">Lesson 45：Hash 與密碼爆破（MD5/SHA、john、hashcat 概念）</a></li>
<li><a href="../lessons/unit9-lesson4.html">Lesson 46：RSA 基礎（質數、模運算、小 e 攻擊概念）</a></li>
<li><a href="../lessons/unit9-lesson5.html">Lesson 47：對稱加密與模式弱點（AES、ECB 洩漏、padding oracle 概念）</a></li>
</ul>
<p style="margin-top:8px;color:#666">中階 C1xx 與進階 C2xx 規劃中，寫好會在 tracks/intermediate.md 與 tracks/advanced.md 補上連結。</p>
</details>
</div></details>

---

[回課程目錄](../index.html) | [課程結構](../STRUCTURE.html)
