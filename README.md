# MEMS 光催化除味設計

[專題網站](https://e54126103-dotcom.github.io/MEMS-Project/) · [Claude 協作提示詞](CLAUDE.md)

純 HTML、CSS 與 JavaScript。首頁以 iframe 載入各章節，直接編輯對應檔案即可。原 ChatGPT Site 保留為獨立版本，不會跟著 GitHub 更新。

| 分工 | 檔案 |
|---|---|
| 光催化原理、奈米島 | chip-principle.html、chip-material.html |
| V3 晶片製程 | chip-fabrication.html |
| LED、接線、燈板製程 | chip-led.html |
| 遮光殼 | chip-shield.html |
| 鞋墊、V1 單向閥、PI 走線 | product-insole.html |
| 垃圾桶、鞋櫃 | product-bin.html、product-cabinet.html |
| 雙頰台架 | product-mask.html |
| 導覽、跨產品比較、舊鞋跟模型 | index.html |
| 共用樣式、歷史版 | style.css、archive-*.html |

## 共同編輯

1. 擁有者在 Settings → Collaborators → Add people 輸入組員的 GitHub 帳號。組員接受邀請後可推分支。
2. 在最新 main 上開分支，例如 shoe-valve。也可以直接在 GitHub 打開檔案，按鉛筆編輯，再選 Commit changes 和建立新分支。
3. 發起 Pull Request，檢查 Files changed 是否只有預期檔案。若同一檔案已有更新，先整合後再測試。
4. 組員確認後 Merge pull request。Pages 設定為 Deploy from a branch、main、/(root) 時會自動發布。到 Actions 查看 pages build and deployment，再重新整理網站。
5. 普通 Claude 若無 GitHub 寫入工具，讓它交付修改後的完整單一 HTML，透過 GitHub 網頁上傳到新分支，保持原檔名。

本機在專案根目錄執行 python3 -m http.server 8000 --bind 127.0.0.1，開啟 http://127.0.0.1:8000/ 。檢查手機與桌面、動畫、導覽、附錄及主頁內嵌高度。使用相對路徑。請勿提交帳密、私有連結或未授權文件。
