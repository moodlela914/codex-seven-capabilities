# 版本紀錄與還原方式

## 優化前備份：2026-12-03

- Git 標記：`backup-before-optimization-20261203`
- 對應提交：`a322ce1d518f604e3628eee19bde320734f1c57e`
- 內容：56 頁版本，含 dot 教學附錄與尾頁。
- 修改前的本機完整離線 ZIP：工作資料夾上層的「Codex七大能力教學簡報-優化前-20261203.zip」。
- GitHub 封存下載：https://github.com/moodlela914/codex-seven-capabilities/archive/refs/tags/backup-before-optimization-20261203.zip

## 2026-12-03 操作與教學優化

修正方向鍵與複製狀態；改善手機工具列、目錄分組、圖片延遲載入與七項練習驗收提示。保留第 25 頁指定指令及既有頁序。

## 2026-12-03 加入講者介紹前的備份

- Git 標記：`backup-before-presenter-20261203`
- 對應提交：`f2d94df304a7cacb1f4772bb81c2a56a3b41a1b8`
- 完整封存：https://github.com/moodlela914/codex-seven-capabilities/archive/refs/tags/backup-before-presenter-20261203.zip
- 本機離線 ZIP：工作資料夾上層「Codex七大能力教學簡報-講者頁前-20261203.zip」。
- 本次在第 2 頁加入使用者指定的 Canva 講者介紹，調整後續頁碼與目錄；縮放翻飛比照指定參考簡報的 Reveal.js Zoom 動畫（800 ms、ease、0.2 倍至 16 倍）。

## 2026-12-04 編號修正

第 42 頁補上「② 記憶」，七項能力的編號完整；「⑦ 排程」改以卡片呈現。

## 2026-12-04 七大能力示意圖一致性修正

- 修改前 Git 標記：`backup-before-image-alignment-20261204`
- 對應提交：`7643a630680a3b4ac6c07e8e7d0462b1a3dcb476`
- 原版下載：https://github.com/moodlela914/codex-seven-capabilities/archive/refs/tags/backup-before-image-alignment-20261204.zip
- 第 7 頁示意圖調整為國小高年級、40 分鐘；第 19 頁改成確認教室無人後再關燈，插圖不含文字。

## 還原方法

先備份或提交目前尚未保存的變更。查看舊版可以直接下載上述 GitHub 封存或使用本機離線 ZIP，不會改動目前網站。

若要讓 GitHub Pages 公開網站回到舊版，請明確要求「將網站回復到 backup-before-optimization-20261203」。操作者應先確認現有未提交變更，再以新提交還原標記對應的網站檔案，推送 main 並確認 Pages 建置；不需要強制推送或刪除後續歷史。
