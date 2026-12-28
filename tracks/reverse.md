---
layout: track
title: "Reverse 逆向工程"
---

把程式拆開看它到底在做什麼：組合語言、反編譯、動態除錯、加殼混淆，最後自己寫 crackme、分析加密 exe。這是四套難度最完整的一條類別線。

## 會學到什麼

基礎學完組合語言指令、ELF/PE 結構、Ghidra 靜態分析與 gdb 動態除錯，練 crackme 與加密 exe；中階往加殼混淆、Windows、Android、惡意文件與 IOC 監控；進階碰 kernel/driver、韌體、反作弊、VMProtect；專班則 fuzzing、0day 與漏洞研究發表。

<details class="unit-group track-group">
<summary><span>課程地圖</span><span class="course-group-meta">4 項</span></summary>
<ul>
<li><strong>基礎：Lesson 30-36（7 課）</strong>，組合語言、ELF/PE、Ghidra、gdb、crackme、加密 exe。</li>
<li><strong>中階 R101-R134（34 課，已完成）</strong>，加殼混淆、Windows、Android、惡意文件、IOC 與行為監控。</li>
<li><strong>進階 R201-R221（21 課，已完成）</strong>，kernel/driver、韌體與 IoT、反作弊、VMProtect、漏洞挖掘。</li>
<li><strong>專家 R301-R312（12 課，已完成）</strong>，fuzzing、0day、瀏覽器與作業系統漏洞研究、硬體攻擊、寫工具與發表。</li>
</ul></details>

## 怎麼開始

還沒讀過網路與 Linux 地基的人，先從[基礎階段](basic.html) Lesson 1 開始，不要直接跳進來。有地基後照順序讀完上面的基礎課、作業做完，再接中階 [R101-R134](../advanced/reverse-r1.html)。

<details class="unit-group track-group">
<summary><span>全部課程</span><span class="course-group-meta">74 課 · 4 個單元</span></summary>
<div style="padding:12px 12px 4px">
<details class="unit-group track-group">
<summary><span>基礎課程（Lesson 30-36）</span><span class="course-group-meta">7 課</span></summary>
<ul>
<li><a href="../lessons/unit7-lesson1.html">Lesson 30：程式怎麼跑的（CPU、暫存器、記憶體、stack/heap）</a></li>
<li><a href="../lessons/unit7-lesson2.html">Lesson 31：組合語言入門（mov、cmp、jmp、call）</a></li>
<li><a href="../lessons/unit7-lesson3.html">Lesson 32：ELF / PE 檔案結構（file、strings、objdump）</a></li>
<li><a href="../lessons/unit7-lesson4.html">Lesson 33：Ghidra 靜態分析（反編譯、找 main、追字串）</a></li>
<li><a href="../lessons/unit7-lesson5.html">Lesson 34：動態分析（gdb 下斷點、改暫存器）</a></li>
<li><a href="../lessons/unit7-lesson6.html">Lesson 35：crackme 練習（找密碼比對、patch 跳轉）</a></li>
<li><a href="../lessons/unit7-lesson7.html">Lesson 36：加密 exe 實戰（連網驗證怎麼看）</a></li>
</ul></details>
<details class="unit-group track-group">
<summary><span>中階 Reverse（R101-R134）</span><span class="course-group-meta">34 課</span></summary>
<ul>
<li><a href="../advanced/reverse-r1.html">Reverse 中階 R101-R134（加殼混淆、Windows、Android、惡意文件、IOC 與行為監控）</a></li>
</ul></details>
<details class="unit-group track-group">
<summary><span>進階 Reverse（R201-R221）</span><span class="course-group-meta">21 課</span></summary>
<ul>
<li><a href="../advanced/reverse-r2.html">Reverse 進階 R201-R221（kernel/driver、韌體與 IoT、反作弊、VMProtect、漏洞挖掘）</a></li>
</ul></details>
<details class="unit-group track-group">
<summary><span>專家 Reverse（R301-R312）</span><span class="course-group-meta">12 課</span></summary>
<ul>
<li><a href="../advanced/reverse-r3.html">Reverse 專家 R301-R312（fuzzing、0day、瀏覽器與作業系統漏洞研究、硬體攻擊、寫工具與發表）</a></li>
</ul></details>
</div></details>

---

[回課程目錄](../index.html) | [課程結構](../STRUCTURE.html)
