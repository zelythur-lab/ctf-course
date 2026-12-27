---
layout: page
title: "M104：git 鑑識"
---

# M104 git 鑑識

## 一、為什麼要學這一課

Git 儲存完整的提交歷史，開發者常不小心 commit 含 flag 的程式碼，之後又在後續提交中刪除，誤以為已經隱藏。其實 `.git` 目錄裡的所有歷史版本都還在，CTF 題目常把 flag 藏在舊的 commit、被刪除的分支或 dangling object 裡。學會 git 鑑識，就能挖回那些「已刪除」的內容。

## 二、概念重點

1. `.git` 結構：`objects/` 儲存所有物件（blob、tree、commit）、`refs/` 儲存分支與標記、`HEAD` 指向目前分支。
2. commit 物件：包含樹物件指標、父提交、作者、訊息，每個 commit 有唯一 SHA-1 雜湊。
3. `git log` 與 `git reflog`：`log` 顯示可達提交，`reflog` 顯示 HEAD 移動紀錄，可找到已重設或已刪除分支的提交。
4. dangling object：未被任何 ref 指向的孤立物件，常藏著被刪除的內容，用 `git fsck --lost-found` 尋找。
5. 檢視歷史檔案：`git show <commit>:<path>`，`git log -p` 顯示每次提交的差異。
6. 被刪除分支與標記：`git branch -a`、`git tag` 可能還保留舊分支指標。

## 三、實作步驟

### 步驟 1：檢視倉庫與提交歷史

進入含 `.git` 的題目目錄：

```bash
git log --all --oneline
git branch -a
git tag
```

`--all` 會顯示所有分支的提交，不只目前分支。

### 步驟 2：檢查每個提交的內容差異

```bash
git log -p
git show <commit-hash>
```

看每次提交新增或刪除什麼，flag 常出現在某次提交的新增行，後續又被刪除。

### 步驟 3：查看特定提交中的檔案

```bash
git show <commit-hash>:filename.txt
git show <commit-hash> -- <path>
```

即使檔案在目前工作目錄不存在，舊提交裡的版本仍可取出。

### 步驟 4：尋找 dangling 與隱藏物件

```bash
git fsck --lost-found
git reflog
```

`git fsck` 會列出 dangling commit / blob，用 `git show <dangling-hash>` 檢查內容。`reflog` 能找到已被 `git reset` 移除的提交。

### 步驟 5：完整導出所有物件

若懷疑有許多隱藏版本，可將所有 blob 導出並搜尋 flag 格式：

```bash
git cat-file --batch-all-objects --batch-check | while read hash type size; do
  git cat-file -p "$hash" | grep -i "flag{" || true
done
```

## 四、作業清單

1. 列出倉庫所有分支與標記，找出非目前分支的提交。
2. 用 `git log -p` 掃描所有提交差異，找出曾經出現過 flag 的行。
3. 取出某個舊提交中已被刪除的檔案內容。
4. 用 `git fsck --lost-found` 找出 dangling object，檢查其內容是否含 flag。
5. 撰寫鑑識報告，說明 flag 在哪一個 commit / 哪個物件中被發現。

## 五、分級提示與答案

<details>
<summary>提示 1（溫和：方向指引）</summary>
Git 不會真的刪除舊版本，`.git/objects` 裡保留所有提交。用 `git log --all` 看所有分支，`git reflog` 看 HEAD 移動紀錄，找被遺忘的提交。
</details>

<details>
<summary>提示 2（中等：具體指令）</summary>
`git log -p` 顯示每次提交的程式碼差異。`git show <commit>:<檔案>` 取出該提交的檔案內容。`git fsck --lost-found` 找出沒有被任何分支指向的 dangling object。
</details>

<details>
<summary>提示 3（直接：關鍵操作）</summary>
先 `git log --all --oneline` 找可疑 commit，再 `git show <hash>` 看內容；`git show <hash>:filename` 單獨取檔。若沒分支線索，用 `git fsck --lost-found` + `git show <dangling-hash>` 搜尋所有物件，找含 `flag{}` 的內容。
</details>
