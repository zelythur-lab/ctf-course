---
layout: track
title: "進階階段"
---

進階套程度對照 picoCTF Hard、OSED / OSEE。中階同類別讀完再來，這一階段開始碰作業系統底層、韌體與真正的漏洞利用。

<details class="unit-group track-group">
<summary><span>目前進度</span><span class="course-group-meta">6 項</span></summary>
<ul>
<li><strong>Reverse：已完成</strong>，<a href="../advanced/reverse-r2.html">R201-R221 共 21 課</a>，主題含 kernel/driver、韌體與 IoT、反作弊與 DRM、VMProtect 深入、其他平台、漏洞挖掘與連網驗證實戰拆解。</li>
<li>Web（W2xx，規劃中）：瀏覽器漏洞概念、HTTP 走私、快取投毒、供應鏈攻擊。</li>
<li>Pwn（P2xx，規劃中）：heap 漏洞全套、kernel pwn、瀏覽器 JIT 漏洞概念。</li>
<li>Crypto（C2xx，規劃中）：格攻擊、側信道、零知識證明概念。</li>
<li>Forensics（F2xx，規劃中）：進階記憶體鑑識、反鑑識對策、雲端鑑識。</li>
<li>Misc（M2xx，規劃中）：硬體雜題、無線電與 SDR 概念。</li>
</ul></details>

## 先修

先把中階同類別讀完。Reverse 路線就是基礎 Lesson 30-36 → 中階 R101-R134 → 進階 R201 起，不要跳級，底層概念缺一塊後面會整段看不懂。

---

[回課程目錄](../index.html) | [課程結構](../STRUCTURE.html)

## 全部課程

<details class="unit-group track-group">
<summary><span>Web</span><span class="course-group-meta">17 項</span></summary>
<ul>
<li><a href="../advanced/web2/lesson1.html">W201：瀏覽器漏洞概念</a></li>
<li><a href="../advanced/web2/lesson2.html">W202：HTTP 走私深入</a></li>
<li><a href="../advanced/web2/lesson3.html">W203：快取投毒深入</a></li>
<li><a href="../advanced/web2/lesson4.html">W204：供應鏈攻擊深入</a></li>
<li><a href="../advanced/web2/lesson5.html">W205：OAuth 攻擊</a></li>
<li><a href="../advanced/web2/lesson6.html">W206：SAML 攻擊</a></li>
<li><a href="../advanced/web2/lesson7.html">W207：DNS 重綁定</a></li>
<li><a href="../advanced/web2/lesson8.html">W208：原型污染深入</a></li>
<li><a href="../advanced/web2/lesson9.html">W209：反序列化 gadget 鏈</a></li>
<li><a href="../advanced/web2/lesson10.html">W210：WAF 繞過深入</a></li>
<li><a href="../advanced/web2/lesson11.html">W211：零日概念與 CVE 分析</a></li>
<li><a href="../advanced/web2/lesson12.html">W212：SSRF深入</a></li>
<li><a href="../advanced/web2/lesson13.html">W213：XXE深入</a></li>
<li><a href="../advanced/web2/lesson14.html">W214：JWT深入</a></li>
<li><a href="../advanced/web2/lesson15.html">W215：GraphQL深入</a></li>
<li><a href="../advanced/web2/lesson16.html">W216：WebSocket深入</a></li>
<li><a href="../advanced/web2/lesson17.html">W217：Race condition</a></li>
</ul></details>

<details class="unit-group track-group">
<summary><span>Pwn</span><span class="course-group-meta">12 項</span></summary>
<ul>
<li><a href="../advanced/pwn2/lesson1.html">P201：堆利用深入</a></li>
<li><a href="../advanced/pwn2/lesson2.html">P202：tcache攻擊</a></li>
<li><a href="../advanced/pwn2/lesson3.html">P203：FSOP概念</a></li>
<li><a href="../advanced/pwn2/lesson4.html">P204：核心pwn入門</a></li>
<li><a href="../advanced/pwn2/lesson5.html">P205：瀏覽器pwn概念</a></li>
<li><a href="../advanced/pwn2/lesson6.html">P206：ARM pwn</a></li>
<li><a href="../advanced/pwn2/lesson7.html">P207：Windows pwn概念</a></li>
<li><a href="../advanced/pwn2/lesson8.html">P208：沙箱逃逸深入</a></li>
<li><a href="../advanced/pwn2/lesson9.html">P209：ROP鏈自動化</a></li>
<li><a href="../advanced/pwn2/lesson10.html">P210：符號執行angr</a></li>
<li><a href="../advanced/pwn2/lesson11.html">P211：模糊測試AFL</a></li>
<li><a href="../advanced/pwn2/lesson12.html">P212：漏洞挖掘流程</a></li>
</ul></details>

<details class="unit-group track-group">
<summary><span>Crypto</span><span class="course-group-meta">12 項</span></summary>
<ul>
<li><a href="../advanced/crypto2/lesson1.html">C201：格攻擊深入</a></li>
<li><a href="../advanced/crypto2/lesson2.html">C202：ECC攻擊深入</a></li>
<li><a href="../advanced/crypto2/lesson3.html">C203：zk密碼學</a></li>
<li><a href="../advanced/crypto2/lesson4.html">C204：同態加密概念</a></li>
<li><a href="../advanced/crypto2/lesson5.html">C205：多方計算概念</a></li>
<li><a href="../advanced/crypto2/lesson6.html">C206：側信道深入</a></li>
<li><a href="../advanced/crypto2/lesson7.html">C207：量子密碼概念</a></li>
<li><a href="../advanced/crypto2/lesson8.html">C208：後量子深入</a></li>
<li><a href="../advanced/crypto2/lesson9.html">C209：密碼協議分析</a></li>
<li><a href="../advanced/crypto2/lesson10.html">C210：TLS攻擊</a></li>
<li><a href="../advanced/crypto2/lesson11.html">C211：隨機數深入</a></li>
<li><a href="../advanced/crypto2/lesson12.html">C212：密碼賽題流程</a></li>
</ul></details>

<details class="unit-group track-group">
<summary><span>Forensics</span><span class="course-group-meta">12 項</span></summary>
<ul>
<li><a href="../advanced/forensics2/lesson1.html">F201</a></li>
<li><a href="../advanced/forensics2/lesson2.html">F202</a></li>
<li><a href="../advanced/forensics2/lesson3.html">F203</a></li>
<li><a href="../advanced/forensics2/lesson4.html">F204</a></li>
<li><a href="../advanced/forensics2/lesson5.html">F205</a></li>
<li><a href="../advanced/forensics2/lesson6.html">F206</a></li>
<li><a href="../advanced/forensics2/lesson7.html">F207</a></li>
<li><a href="../advanced/forensics2/lesson8.html">F208</a></li>
<li><a href="../advanced/forensics2/lesson9.html">F209</a></li>
<li><a href="../advanced/forensics2/lesson10.html">F210</a></li>
<li><a href="../advanced/forensics2/lesson11.html">F211</a></li>
<li><a href="../advanced/forensics2/lesson12.html">F212</a></li>
</ul></details>

<details class="unit-group track-group">
<summary><span>Misc</span><span class="course-group-meta">12 項</span></summary>
<ul>
<li><a href="../advanced/misc2/lesson1.html">M201</a></li>
<li><a href="../advanced/misc2/lesson2.html">M202</a></li>
<li><a href="../advanced/misc2/lesson3.html">M203</a></li>
<li><a href="../advanced/misc2/lesson4.html">M204</a></li>
<li><a href="../advanced/misc2/lesson5.html">M205</a></li>
<li><a href="../advanced/misc2/lesson6.html">M206</a></li>
<li><a href="../advanced/misc2/lesson7.html">M207</a></li>
<li><a href="../advanced/misc2/lesson8.html">M208</a></li>
<li><a href="../advanced/misc2/lesson9.html">M209</a></li>
<li><a href="../advanced/misc2/lesson10.html">M210</a></li>
<li><a href="../advanced/misc2/lesson11.html">M211</a></li>
<li><a href="../advanced/misc2/lesson12.html">M212</a></li>
</ul></details>
