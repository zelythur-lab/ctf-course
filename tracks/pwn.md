---
layout: track
title: "Pwn 記憶體漏洞"
---

程式記憶體被打穿是怎麼回事：stack、buffer overflow、保護機制、format string、ROP。

<details class="unit-group track-group">
<summary><span>基礎課程（Lesson 37-42）</span><span class="course-group-meta">6 項</span></summary>
<ul>
<li><a href="../lessons/unit8-lesson1.html">Lesson 37：Pwn 是什麼（記憶體漏洞、pwntools 環境）</a></li>
<li><a href="../lessons/unit8-lesson2.html">Lesson 38：Stack 與 return address（函式呼叫怎麼存返回位置）</a></li>
<li><a href="../lessons/unit8-lesson3.html">Lesson 39：Buffer overflow 入門（ret2win 實作）</a></li>
<li><a href="../lessons/unit8-lesson4.html">Lesson 40：保護機制（canary、NX、PIE、ASLR、RELRO）</a></li>
<li><a href="../lessons/unit8-lesson5.html">Lesson 41：Format string 漏洞（%x 洩漏、%n 寫入）</a></li>
<li><a href="../lessons/unit8-lesson6.html">Lesson 42：ROP 入門（gadget、ret2libc 概念）</a></li>
</ul></details>

## 之後路線

中階 P1xx 規劃中：ret2libc 完整實作、shellcode 手寫、heap 入門。進階 P2xx：heap 漏洞全套、kernel pwn、瀏覽器 JIT 漏洞概念。先修建議先讀 Reverse 基礎，組合語言與 stack 概念共用。

## 怎麼開始

先照順序讀完上面的基礎課、作業做完，再接中階。還沒讀過網路與 Linux 地基的人，先從[基礎階段](basic.html) Lesson 1 開始，不要直接跳進來。

---

[回課程目錄](../index.html) | [課程結構](../STRUCTURE.html)

## 之後路線

<details class="unit-group track-group">
<summary><span>中階</span><span class="course-group-meta">12 項</span></summary>
<ul>
<li><a href="../advanced/pwn/lesson1.html">P101：堆疊溢位進階與 canary</a></li>
<li><a href="../advanced/pwn/lesson2.html">P102：ROP 進階</a></li>
<li><a href="../advanced/pwn/lesson3.html">P103：ret2libc</a></li>
<li><a href="../advanced/pwn/lesson4.html">P104：格式化字串</a></li>
<li><a href="../advanced/pwn/lesson5.html">P105：GOT 覆寫</a></li>
<li><a href="../advanced/pwn/lesson6.html">P106：堆漏洞入門</a></li>
<li><a href="../advanced/pwn/lesson7.html">P107：use-after-free</a></li>
<li><a href="../advanced/pwn/lesson8.html">P108：整數溢位</a></li>
<li><a href="../advanced/pwn/lesson9.html">P109：shellcode 撰寫</a></li>
<li><a href="../advanced/pwn/lesson10.html">P110：沙箱逃逸入門</a></li>
<li><a href="../advanced/pwn/lesson11.html">P111：核心漏洞概念</a></li>
<li><a href="../advanced/pwn/lesson12.html">P112：Pwn 賽題綜合</a></li>
</ul></details>

<details class="unit-group track-group">
<summary><span>進階</span><span class="course-group-meta">12 項</span></summary>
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
<summary><span>專家</span><span class="course-group-meta">8 項</span></summary>
<ul>
<li><a href="../advanced/pwn3/lesson1.html">P301</a></li>
<li><a href="../advanced/pwn3/lesson2.html">P302</a></li>
<li><a href="../advanced/pwn3/lesson3.html">P303</a></li>
<li><a href="../advanced/pwn3/lesson4.html">P304</a></li>
<li><a href="../advanced/pwn3/lesson5.html">P305</a></li>
<li><a href="../advanced/pwn3/lesson6.html">P306</a></li>
<li><a href="../advanced/pwn3/lesson7.html">P307</a></li>
<li><a href="../advanced/pwn3/lesson8.html">P308</a></li>
</ul></details>
