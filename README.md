# Dogfish Lab

Dogfish 的個人網頁實驗室：把瀏覽器變成虛擬桌面、遊戲大廳，以及手機與電腦之間的跨裝置控制器。

線上體驗：https://dogfish0528.github.io/

## 作品一覽

| 作品 | 說明 | 需要的設備／權限 |
| --- | --- | --- |
| [Dogfish OS](https://dogfish0528.github.io/os.html) | 仿桌面作業系統介面，含記事本、小畫家、計算機、踩地雷、天氣與背景切換 | 電腦或平板體驗最佳 |
| [Dogfish Arcade](https://dogfish0528.github.io/games.html) | 遊戲大廳，含連擊對戰、井字對戰、聊天、貪吃蛇、2048、宇宙戰機等 | 部分遊戲支援多人連線 |
| [Dogfish Lab](https://dogfish0528.github.io/lab.html) | 跨裝置感測器實驗室：手機當方向盤、滑鼠、搖桿、光劍與吹氣感應 | 手機＋電腦；可能需要動作感測器或麥克風權限 |
| [Dogfish AudioCast](https://dogfish0528.github.io/audio.html) | 遠端音訊廣播，一端當麥克風發送、另一端當喇叭播放 | 兩台設備；發送端需要麥克風權限 |
| [Dogfish Adventure](https://dogfish0528.github.io/adventure.html) | 跨屏 RPG 迷宮，手機當搖桿控制器 | 手機＋電腦；可能需要動作感測器權限 |
| [Sandbox](https://dogfish0528.github.io/sanbox.html) | 互動沙盒實驗頁 | 依頁面內容而定 |

## 技術方式

- 純 HTML / CSS / JavaScript，每個作品以單一 HTML 檔為主，不需要建置流程
- GitHub Pages 託管，推送到 `main` 分支後自動發布
- Firebase 用於即時連線、聊天與跨裝置同步
- WebRTC 用於跨裝置資料通道
- localStorage 保存部分本機狀態（只存在自己的瀏覽器）
- PWA：`manifest.json` 與 `sw.js` 支援加入主畫面

## 本機開發

不需要安裝套件，在專案根目錄啟動任一靜態伺服器即可，例如：

```bash
python -m http.server 8000
```

然後開啟 http://localhost:8000/ 。

注意：麥克風、相機與動作感測器等功能通常需要 HTTPS 或 localhost，手機連線測試時請使用正式站網址。

## 專案結構

```text
.
├── index.html        # 首頁入口（作品導覽）
├── publish.html      # GitHub 同步發佈工具（維護者用，noindex）
├── os.html           # Dogfish OS 虛擬桌面
├── games.html        # 遊戲大廳
├── lab.html          # 跨裝置感測器實驗室
├── audio.html        # 遠端音訊廣播
├── adventure.html    # 跨屏 RPG 迷宮
├── sanbox.html       # 沙盒實驗（檔名保留相容性）
├── manifest.json     # PWA 設定
├── sw.js             # Service Worker
└── Program Files/    # 下載檔案（規劃移至 GitHub Releases）
```

## 隱私與權限

- 部分作品會要求麥克風、相機或動作感測器權限，只在使用者操作後啟用
- 跨裝置功能會透過 Firebase / WebRTC 傳送即時互動資料，請勿在聊天或廣播中分享個人敏感資訊
- 本機狀態以 localStorage 保存在自己的瀏覽器，清除網站資料即可刪除
- 發佈工具需要 GitHub token，請使用 fine-grained token、只授權本儲存庫並設定效期，不要把 token 提交進儲存庫

## 已知限制

- 這是個人實驗專案，功能與介面可能隨時調整
- 外部圖示與背景圖片來自第三方服務，離線或來源失效時可能無法顯示
- 舊檔名 `sanbox.html` 為了相容既有連結暫時保留

## 授權

尚未決定。未經同意，請勿直接複製本站原創程式碼與素材用於商業用途；第三方名稱、圖示與圖片的權利屬於其原權利人。
