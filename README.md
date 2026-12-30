# FrameHarbor Web

橫式互動漫畫產品原型。讀者可切換整頁、逐格與自動播放；作者可編輯分鏡、圖層、關鍵影格與音效。資料保存在各自的瀏覽器。

## 線上展示

開啟 GitHub Pages 網址後，選擇「原創動態示範」。切換「自動播放」並開啟音訊，即可觀看分格演出。整頁模式呈現靜態分格。

| 作品 | 演出 |
| --- | --- |
| 潮汐燈塔 | 雨絲、鏡頭推近、海浪與訊號音效 |
| 紙鳶郵局 | 樹葉漂移、角色起伏、風聲 |
| 凌晨兩點的修錶店 | 光點閃動、鏡頭變化、鐘錶滴答 |

每部有 3 頁、6 格。進入「作者工作室」可選取圖層，調整關鍵影格與聲音設定。另有「產品案例」說明設計取捨與驗證計畫。

## 本機使用

直接以 Chrome 或 Edge 開啟 `index.html`。音訊預設關閉。草稿存於目前瀏覽器，建議透過作品管理匯出備份。瀏覽器與網址不同時，資料可能不共用。

## 部署至 GitHub Pages

1. 建立專用的 GitHub repository，將本資料夾內的檔案放在根目錄。包含 `.nojekyll`。
2. 推送至預設分支，例如 `main`。
3. 開啟 repository 的 Settings → Pages。
4. 在 Build and deployment 選擇 Deploy from a branch，再選擇 `main` 和 `/(root)`，儲存。
5. 等待部署完成，使用 Pages 顯示的網址測試閱讀、音訊與手機畫面。

Git 是版本控制工具，GitHub Pages 提供靜態網站託管。公開 repository 的程式碼與檔案可供瀏覽及 fork。若不希望公開原始碼，請先確認可用的私有託管方案與方案限制。

## 範圍與限制

- 這是靜態互動原型。會員、正式金流、跨裝置同步與內容審核尚未實作。
- 購買、收入及讀者指標為本機模擬。
- 公開站點的訪客各自使用瀏覽器儲存空間，網站不會收集其草稿。GitHub Pages 本身的資料處理依 GitHub 政策。
- 插畫、故事與音效由 AI 輔助產製或程式合成。公開前請確認素材使用權與呈現方式。

## 著作權

請參閱 [著作權與素材說明](COPYRIGHT.md)。本包未提供開源授權。公開展示不代表允許任意再利用。GitHub 公開儲存庫的瀏覽與 fork 仍受 GitHub 服務條款規範。

## 官方參考

- [GitHub Pages 說明](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [設定 Pages 發布來源](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub 儲存庫授權說明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
