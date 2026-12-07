# 智慧防回籠覺鬧鐘系統 V3.0｜純網頁版

## 檔案
- `index.html`：完整純前端網頁，包含 HTML、CSS、JavaScript；無需 Flask、Python、Node.js、資料庫或 API。
- `.nojekyll`：GitHub Pages 靜態網站設定輔助檔。

## 放到 GitHub
1. 解壓縮 ZIP。
2. 將 `index.html` 和 `.nojekyll` 上傳到 Repository 最外層（root）。
3. GitHub Repository → Settings → Pages。
4. Build and deployment 選擇 `Deploy from a branch`。
5. Branch 選 `main`，資料夾選 `/(root)`，按 Save。
6. 等待 GitHub Pages 部署完成，使用顯示的網址開啟。

## 功能
- 多組鬧鐘新增、編輯、刪除、暫停與啟用
- 每日或指定星期重複
- 溫和／標準／強力模式、漸強音量
- 裝置支援時震動
- 數字排序、反應測試、圖像辨識任務
- 任務完成後 5 分鐘清醒確認，逾時再次提醒
- 起床紀錄
- 鬧鐘與紀錄使用瀏覽器 localStorage 保存

## 重要限制
這是純瀏覽器網頁，不是手機原生鬧鐘。需要讓網頁保持開啟；瀏覽器關閉、裝置休眠、省電模式或系統暫停背景分頁時，無法保證準時響鈴。資料只存在目前瀏覽器，清除網站資料或更換裝置不會自動同步。
