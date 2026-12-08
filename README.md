# 電鍋立體拆解館

可在瀏覽器操作的 3D 電鍋教學展館：紅色電鍋、磨石子地板與深綠牆面的復古台灣老廚房風格。旋轉縮放觀看、一鍵拆解十二個零件、切剖面、加水通電模擬加熱到跳起保溫，跟著步驟學煮飯並做測驗。

**線上展示：** `https://<你的帳號>.github.io/rice-cooker-3d-museum/`（依下方步驟啟用 GitHub Pages 後）

## 功能特色

- 🏛️ **滿版 3D 展館**：全景、剖面、自轉、換色、聲音開關。
- 🧩 **拆解**：一鍵拆解／組裝復原、拆解程度滑桿、12 個零件清單與模型點選說明。
- 🌡️ **原理**：加水通電模擬，觀察加熱 → 沸騰 → 跳起 → 保溫。
- 🍚 **使用**：跟著步驟學煮飯。
- 📝 **測驗**：隨堂小測驗；展館人物可點擊聊天。
- 🌗 自動跟隨系統淺色／深色模式。

## 專案結構

```text
rice-cooker-3d-museum/
├── css/
│   └── style.css
├── icons/
│   ├── apple-touch-icon.png
│   ├── favicon.svg
│   ├── icon-192.png
│   ├── icon-512.png
│   └── icon-maskable-512.png
├── js/
│   ├── app.js
│   └── pwa.js
├── .gitignore
├── .nojekyll
├── index.html
├── manifest.webmanifest
├── README.md
└── sw.js
```

| 檔案 | 說明 |
|---|---|
| `index.html` | 首頁（唯一頁面） |
| `css/style.css` | 樣式（含 RWD 響應式規則） |
| `js/app.js` | 主程式（3D 場景、模擬、教學互動） |
| `js/pwa.js` | 註冊 Service Worker |
| `sw.js` | Service Worker：離線快取策略 |
| `manifest.webmanifest` | PWA 設定（名稱、圖示、主題色） |
| `icons/` | favicon、App 圖示（192／512／maskable）與 Apple Touch Icon |
| `.nojekyll` | 讓 GitHub Pages 不經 Jekyll 處理 |
| `.gitignore` | 排除系統與編輯器暫存檔 |

## 優化內容

- 原本約 1.19 MB 的打包程式碼嵌在 HTML 內，現在拆為獨立的 `js/app.js`（以 esbuild 再壓縮）與 `css/style.css`，HTML 僅剩約 3 KB，結構清楚且可被瀏覽器長期快取。
- Google Fonts 加上 `preconnect`，加快字型載入。
- 將內部用的 `claude:search` meta 換成標準的 `description` 與社群分享 meta。

## 本機預覽

Service Worker 必須在 `http://localhost` 或 `https://` 下才會啟用，直接雙擊 `index.html`（`file://`）雖然可看畫面，但不會有 PWA 功能。

```bash
# 擇一即可
python -m http.server 8000
npx serve .
```

開啟 <http://localhost:8000/> 即可。

## 上傳 GitHub 並啟用 GitHub Pages

```bash
cd rice-cooker-3d-museum
git init
git add .
git commit -m "init: 電鍋立體拆解館"
git branch -M main
git remote add origin https://github.com/<你的帳號>/rice-cooker-3d-museum.git
git push -u origin main
```

1. 到 GitHub 儲存庫 → **Settings → Pages**。
2. **Source** 選 `Deploy from a branch`，Branch 選 `main`、資料夾 `/ (root)`，按 **Save**。
3. 約 1 分鐘後即可在 `https://<你的帳號>.github.io/rice-cooker-3d-museum/` 瀏覽。

> 所有路徑都是相對路徑（`./`），放在子路徑或自訂網域都能正常運作；`.nojekyll` 讓 GitHub Pages 原樣提供檔案。

## PWA（安裝與離線）

- `manifest.webmanifest`：名稱、主題色、啟動網址與 192／512／maskable 圖示，可「加到主畫面」或從瀏覽器網址列安裝成 App。
- `sw.js`：
  - 頁面採「網路優先」，離線時改用快取的 `index.html`。
  - 站內 CSS／JS／圖示安裝時預先快取，之後採 stale-while-revalidate 背景更新。
  - Google Fonts 字型在第一次連線時存入快取，之後即可離線使用（字型載入失敗時會自動改用系統字型）。
- **更新網站後**請把 `sw.js` 開頭的 `VERSION` 加一（例如 `v1.0.1`），使用者下次開啟時就會清掉舊快取並取得新版。

## RWD 響應式設計

- 原有設計：桌機（≥ 900px）左展館右說明；手機上展館下說明，說明面板可收合。
- 加入 `100dvh`，避免手機網址列遮住下方說明面板。
- **手機橫式（高度 ≤ 520px）**：改為左右並排（說明面板最寬 360px），避免 3D 畫面被壓扁；工具列移到展館右下角。
- 加入 `env(safe-area-inset-*)` 安全區，避免瀏海與 Home 指示條遮住按鈕。

## 瀏覽器支援

需支援 WebGL 的現代瀏覽器：Chrome／Edge 100+、Safari 15.4+（iOS／iPadOS）、Firefox 100+。

## 使用技術與授權

| 項目 | 載入方式 | 授權 |
|---|---|---|
| Three.js、Tone.js、GSAP（已打包於 `js/app.js`） | 本機 | MIT／MIT／GSAP Standard License |
| Google Fonts：Huninn、Noto Sans TC | Google Fonts | OFL |

## 開發備註

`js/app.js` 為已打包、壓縮的建置產物（含 Three.js、Tone.js、GSAP），請勿直接手動修改。

---

本專案為教學用途的電鍋原理模擬，溫度、時間與水量均為簡化模型；實際操作請依手邊機型的使用說明書。
