---
layout: track
title: "Pwn 記憶體漏洞"
---

程式記憶體被打穿是怎麼回事：stack、buffer overflow、保護機制、format string、ROP。建議先讀 Reverse 基礎，組合語言與 stack 概念兩者共用。

## 會學到什麼

從 pwntools 環境、stack 與 return address 開始，做 ret2win 練習 buffer overflow，學 canary/NX/PIE/ASLR/RELRO 保護機制，再進 format string 漏洞與 ROP 入門（gadget、ret2libc 概念）。讀完了解記憶體漏洞怎麼利用、怎麼繞過保護。

<details class="unit-group track-group">
<summary><span>課程地圖</span><span class="course-group-meta">2 項</span></summary>
<ul>
<li><strong>基礎：Lesson 37-42（6 課）</strong>，pwntools、stack/return address、buffer overflow、保護機制、format string、ROP 入門。</li>
<li><strong>中階 P1xx（規劃中）</strong>，ret2libc 完整實作、shellcode 手寫、heap 入門；進階 P2xx：heap 漏洞全套、kernel pwn、瀏覽器 JIT 漏洞概念。</li>
</ul></details>

## 怎麼開始

還沒讀過網路與 Linux 地基的人，先從[基礎階段](basic.html) Lesson 1 開始，不要直接跳進來。建議先讀完 Reverse 基礎 Lesson 30-36，再照順序讀完下面基礎課、作業做完，接中階 P1xx（講義寫好會在 tracks/intermediate.md 補連結）。

<details class="unit-group track-group">
<summary><span>全部課程</span><span class="course-group-meta">6 課 · 1 個單元</span></summary>
<div style="padding:12px 12px 4px">
<details class="unit-group track-group">
<summary><span>基礎課程（Lesson 37-42）</span><span class="course-group-meta">6 課</span></summary>
<ul>
<li><a href="../lessons/unit8-lesson1.html">Lesson 37：Pwn 是什麼（記憶體漏洞、pwntools 環境）</a></li>
<li><a href="../lessons/unit8-lesson2.html">Lesson 38：Stack 與 return address（函式呼叫怎麼存返回位置）</a></li>
<li><a href="../lessons/unit8-lesson3.html">Lesson 39：Buffer overflow 入門（ret2win 實作）</a></li>
<li><a href="../lessons/unit8-lesson4.html">Lesson 40：保護機制（canary、NX、PIE、ASLR、RELRO）</a></li>
<li><a href="../lessons/unit8-lesson5.html">Lesson 41：Format string 漏洞（%x 洩漏、%n 寫入）</a></li>
<li><a href="../lessons/unit8-lesson6.html">Lesson 42：ROP 入門（gadget、ret2libc 概念）</a></li>
</ul>
<p style="margin-top:8px;color:#666">中階 P1xx 與進階 P2xx 規劃中，寫好會在 tracks/intermediate.md 與 tracks/advanced.md 補上連結。</p>
</details>
</div></details>

---

[回課程目錄](../index.html) | [課程結構](../STRUCTURE.html)
