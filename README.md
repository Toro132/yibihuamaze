# 一筆畫迷宮

手指從星星那格出發，一筆走完所有格子，不能重複經過同一格。

- **單人：** 30 關，從 3×3 到 8×10，進度存在這支手機。
- **同一支手機兩人玩：** 手機平放在中間，上下各一個棋盤，同一關比快。
- **遠端對戰：** 兩支手機打開同一個網址，輸入同一個 4 位數房號，就能即時看到對方畫到哪裡。不用登入任何帳號。

## 放上 GitHub Pages（約 5 分鐘）

1. 登入 GitHub，按右上角「+」→「New repository」，名稱例如 `yibihua-maze`，選 **Public**，按「Create repository」。
2. 在新的 repository 頁面按「uploading an existing file」，把這個資料夾裡的 `index.html`、`peerjs.min.js`、`PEERJS-LICENSE.txt`、`README.md` 四個檔案拖進去，按「Commit changes」。
3. 到「Settings」→ 左邊「Pages」→「Branch」選 `main`、資料夾選 `/ (root)`，按「Save」。
4. 等一兩分鐘，頁面上方會出現網址，長得像 `https://你的帳號.github.io/yibihua-maze/`。把這個網址傳給朋友，兩個人都打開就能玩。

小提醒：Public 的網址任何拿到的人都打得開。

## 遠端對戰怎麼玩

1. 兩個人都按「對戰」，各自輸入暱稱和同一個 4 位數房號，按「進入房間」。
2. 兩個人都到了以後，誰按「開始」都可以，倒數 3 秒後畫同一關，先畫完的贏。
3. 右上角的小棋盤是對方的畫面。

## 連不上的時候

- 遠端對戰用 WebRTC 讓兩支手機直接連線，中間只用 PeerJS 的免費公用伺服器幫忙配對。
- 少數公司、學校的 Wi-Fi 或部分電信網路會擋這種直連，連不上時可以改用行動網路，或換一個房號再試。
- 畫面下方「連線狀態」會顯示代碼：A 是連線元件沒載入，T 是等太久，C 開頭是伺服器回報的錯誤。

## 檔案

- `index.html`：遊戲本體，全部的程式和關卡都在裡面。
- `peerjs.min.js`：PeerJS 1.5.5（MIT 授權，見 `PEERJS-LICENSE.txt`），負責遠端對戰的連線。
