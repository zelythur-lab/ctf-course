---
layout: page
title: "M101：編碼與壓縮進階"
---

# M101 編碼與壓縮進階

## 一、為什麼要學這一課

Misc 題目經常把 flag 藏在看似隨機的亂碼或壓縮檔裡。入門課只教過單層 base64 / hex，中階要往更深走：多層疊加編碼（base64 → hex → rot13 → base32）、壓縮檔加密、多層壓縮（zip 套 gzip 套 tar）、甚至壓縮炸彈與路徑遍歷陷阱。學會這些，你才能把「看起來沒有用的垃圾檔」變成 flag。

## 二、概念重點

1. 編碼不是加密：base64、base32、hex、rot13 只是資料表示，沒有金鑰，直接反轉即可。
2. 常見組合：題目常疊加兩層以上，需逐層辨識 magic bytes 與字元集。
3. 壓縮格式差異：gzip 單檔、tar 多檔打包、zip 支援加密與中央目錄、xz/bz2 壓縮率高。
4. 壓縮炸彈：極小檔案解壓後極大，直接解會撐爆磁碟，需先檢查壓縮比。
5. 路徑遍歷：tar/zip 內可能包含 `../` 路徑，解壓到不當位置會覆寫系統檔。
6. 工具鏈：`file`、`xxd`、`binwalk`、`strings`、`zip2john`、`fcrackzip`、`7z`。

## 三、實作步驟

### 步驟 1：辨識與解單層編碼

用 `file` 看檔案類型，`xxd` 看開頭位元組：

```bash
file mystery.txt
xxd mystery.txt | head -5
```

如果開頭是 `VGhpcyBpcyBh...` 就是 base64，直接解：

```bash
cat mystery.txt | base64 -d
```

若解出來仍是亂碼，可能是多層，重複用 `file` 判斷下一層。

### 步驟 2：多層編碼自動化解碼

寫一個小腳本偵測並逐層解：

```bash
#!/bin/bash
while true; do
  type=$(file -b --mime-encoding "$1")
  case "$type" in
    base64) base64 -d "$1" > decoded && mv decoded "$1" ;;
    *) echo "done: $1"; break ;;
  esac
done
```

常見編碼對應工具：`base64 -d`、`xxd -r -p`（hex）、`tr 'A-Za-z' 'N-ZA-Mn-za-m'`（rot13）、`base32 -d`。

### 步驟 3：壓縮檔拆解

先查壓縮內容不直接解壓：

```bash
zipinfo archive.zip
tar -tf archive.tar.gz
gzip -l archive.gz
```

安全解壓（先列出，避免路徑遍歷）：

```bash
mkdir -p out && tar -xf archive.tar.gz -C out
7z x archive.zip -oout
```

若 zip 有密碼，先用 `zip2john` 產出雜訊檔，再拿字典跑：

```bash
zip2john archive.zip > hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

### 步驟 4：多層壓縮與壓縮炸彈偵測

連續解壓直到拿到純文字：

```bash
mv layer1.gz layer1.tar.gz
tar -xf layer1.tar.gz
```

偵測炸彈：解壓前看未壓縮大小，`gzip -l` 顯示的未壓縮尺寸若異常巨大，不要直接解，改用 `zcat | head` 只看前段。

## 四、作業清單

1. 解出 `challenge/encoded.txt`：經過 base64 → hex → rot13 → base32 四層疊加，取得 flag。
2. 解開 `challenge/secret.zip`：使用已知明文攻擊或字典，取得內部 flag.txt。
3. 拆解 `challenge/nested.tar.gz.bz2`：多層壓縮，最終找到藏在最內層的 flag。
4. 檢查 `challenge/bomb.zip`：不直接解壓，先判斷是否為壓縮炸彈，僅擷取前 1KB 內容。
5. 將以上五題的解題過程寫成筆記，標註每層使用的工具與指令。

## 五、分級提示與答案

<details>
<summary>提示 1（溫和：方向指引）</summary>
先用 `file` 看檔案類型與編碼，base64 開頭通常是英文字母加 `=` 補位，hex 只有 0-9a-f。多層時要一層一層解，每解一次再用 `file` 確認下一層。
</details>

<details>
<summary>提示 2（中等：具體工具）</summary>
hex 用 `xxd -r -p`，rot13 用 `tr 'A-Za-z' 'N-ZA-Mn-za-m'`，base32 用 `base32 -d`。zip 密碼用 `zip2john` 轉成 john 可讀雜訊，再用 `john --wordlist` 跑字典。多層壓縮用 `tar -xf` 與 `gzip -dc` 配合。
</details>

<details>
<summary>提示 3（直接：關鍵指令）</summary>
四層解碼範例：`cat f.txt | base64 -d | xxd -r -p | tr 'A-Za-z' 'N-ZA-Mn-za-m' | base32 -d`。zip 破解：`zip2john secret.zip > h && john --wordlist=rockyou.txt h && 7z x secret.zip -p<密碼>`。炸彈偵測用 `gzip -l` 看未壓縮大小，若超過幾 GB 改用 `zcat f.gz | head -c 1024`。
</details>
