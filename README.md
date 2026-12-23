# Dogfish Lab

Dogfish 的個人網頁實驗室：把瀏覽器變成虛擬桌面、遊戲大廳，以及手機與電腦之間的跨裝置控制器。

線上體驗：https://dogfish0528.github.io/

## 作品一覽

| 作品 | 說明 | 需要的設備／權限 |
| --- | --- | --- |
| [Dogfish OS](https://dogfish0528.github.io/os.html) | 仿桌面作業系統介面，含記事本、小畫家、計算機、踩地雷、終端機指令、素材庫圖片預覽與音樂播放、相機拍照下載、真實天氣（Open-Meteo，可切換城市）與內建漸層桌布切換 | 電腦或平板體驗最佳；相機需要權限 |
| [Dogfish Arcade](https://dogfish0528.github.io/games.html) | 遊戲大廳，9 款單機小遊戲，含貪吃蛇、2048、宇宙戰機、井字對戰等 | 手機或電腦皆可，支援觸控 |
| [Dogfish Lab](https://dogfish0528.github.io/lab.html) | 跨裝置感測器實驗室：手機當方向盤、滑鼠、搖桿、光劍與吹氣感應 | 手機＋電腦；可能需要動作感測器或麥克風權限 |
| [Dogfish AudioCast](https://dogfish0528.github.io/audio.html) | 遠端音訊廣播，一端當麥克風發送、另一端當喇叭播放 | 兩台設備；發送端需要麥克風權限 |
| [Dogfish Adventure](https://dogfish0528.github.io/adventure.html) | 跨屏 RPG 迷宮，手機當搖桿控制器 | 手機＋電腦；可能需要動作感測器權限 |

## 🏆 速通獎盃角

經 Speedrun.com 驗證通過的成績（個人頁：[YT_dogfish](https://www.speedrun.com/users/YT_dogfish)）：

- Super Mario Maker 2 A Downhill Battle（Clear）：0:17，並列世界紀錄
- Super Mario Maker 2 ON/OFF Switch Research Expedition（Clear）：0:43，第 25 名
- Super Mario Maker 2 Hello, 3D World!（Clear）：0:20，第 19 名
- Super Mario Maker 2 Under the Angry Sun（Clear）：1:05，第 13 名
- Super Mario Maker 2 The Mystery of the Haunted Manor（Clear）：0:46，第 22 名
- Super Mario Maker 2 Underground Coin Collecting（Clear）：1:11，第 14 名
- Google Snake Classic Mode 25 Apples（Bomb・Normal・Small）：00:04.995
- Google Snake Bridge Mode 25 Apples（1 Apple・Fast・Large）：00:53.549，第 2 名
- Google Snake Gate Mode 25 Apples（Tally・Normal・Large）：00:48.060
- Google Snake Gate Mode 50 Apples（Tally・Normal・Large）：02:32.550
- 99 Nights in the Forest All Children（雙人，與 YT_weiwei_104）：第 21 名，9m 07s 467ms
- 99 Nights in the Forest Max Multiplier（單人）：第 30 名，39m 38s 683ms
- Super Mario Land 2: 6 Golden Coins Intro - Mushroom House（Glitchless route）：47.030 秒，第 5 名

## 技術方式

- 純 HTML / CSS / JavaScript，每個作品以單一 HTML 檔為主，不需要建置流程
- GitHub Pages 託管，推送到 `main` 分支後自動發布
- PeerJS（WebRTC）用於跨裝置配對與即時資料傳輸，免後端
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
├── manifest.json     # PWA 設定
├── sw.js             # Service Worker
└── Program Files/    # 下載檔案（規劃移至 GitHub Releases）
```

## 隱私與權限

- 部分作品會要求麥克風、相機或動作感測器權限，只在使用者操作後啟用
- 跨裝置功能會透過 WebRTC 傳送即時互動資料，請勿在廣播中分享個人敏感資訊
- 本機狀態以 localStorage 保存在自己的瀏覽器，清除網站資料即可刪除
- 發佈工具需要 GitHub token，請使用 fine-grained token、只授權本儲存庫並設定效期，不要把 token 提交進儲存庫

## 已知限制

- 這是個人實驗專案，功能與介面可能隨時調整
- 部分外部圖示來自第三方服務，離線或來源失效時可能無法顯示（Dogfish OS 桌布已改為內建漸層，不依賴外部背景圖片）

## 授權

尚未決定。未經同意，請勿直接複製本站原創程式碼與素材用於商業用途；第三方名稱、圖示與圖片的權利屬於其原權利人。
