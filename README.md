# Threads / Instagram 下載工具 — 公開發佈與自動更新

本倉庫專門用來發佈 **Threads / Instagram 影片、圖片、輪播與 Instagram 限時動態／精選動態下載工具** 的最新版本安裝檔，所有連結均指向固定最新版本（`releases/latest/download/`），不需登入 GitHub 即可直接下載或自動更新。

---

## 最新版本固定下載與自動更新連結

| 平台／版本 | 檔案 | 固定最新版本連結 |
|---|---|---|
| **瀏覽器腳本（Tampermonkey / Userscripts）** | `threads-ig.user.js` | https://github.com/ktt823/threads-ig-downloader-releases/releases/latest/download/threads-ig.user.js |
| **Android（HTTP Request Shortcuts）** | `shortcuts-import.json` | https://github.com/ktt823/threads-ig-downloader-releases/releases/latest/download/shortcuts-import.json |
| **電腦 Chrome 擴充功能** | `threads-ig-extension.zip` | https://github.com/ktt823/threads-ig-downloader-releases/releases/latest/download/threads-ig-extension.zip |
| **iPhone Scriptable 解析腳本** | `scriptable_parser.js` | https://github.com/ktt823/threads-ig-downloader-releases/releases/latest/download/scriptable_parser.js |
| **iPhone 純捷徑內嵌 HTML 範本** | `shortcut_inline_parser.html` | https://github.com/ktt823/threads-ig-downloader-releases/releases/latest/download/shortcut_inline_parser.html |
| **書籤版** | `bookmarklet.txt` | https://github.com/ktt823/threads-ig-downloader-releases/releases/latest/download/bookmarklet.txt |
| **版本資訊與 SHA-256 校驗碼** | `version.json` | https://github.com/ktt823/threads-ig-downloader-releases/releases/latest/download/version.json |

---

## 各平台安裝與更新說明

### 1. 瀏覽器腳本（Android Firefox + Tampermonkey / iOS Safari + Userscripts / 桌面瀏覽器）
- **首次安裝**：點擊上方 `threads-ig.user.js` 連結，由 Tampermonkey / Violentmonkey / Userscripts 開啟並按下安裝即可。
- **自動更新**：腳本已內建 `@updateURL` 與 `@downloadURL`，腳本管理器會定期自動檢查並更新至最新版本，也可在擴充套件管理介面手動點選「檢查更新」。

### 2. Android 免瀏覽器（HTTP Request Shortcuts v4.10.0+）
- **首次安裝**：
  1. 安裝開源免費的 **HTTP Request Shortcuts**（F-Droid 或 Google Play）。
  2. 開啟 App → 右上角選單（⋮）→ **匯入 / 匯出（Import / Export）** → **從 URL 匯入（Import from URL）**，貼上上方 `shortcuts-import.json` 固定連結，選擇 **合併（Merge）**。
  3. 於 **目錄（Directories）** 新增並授權一個下載資料夾，命名為 **`ThreadsIG`**，並在「Threads/IG 下載」與隱藏捷徑「Threads/IG 存檔」的回應處理中綁定此目錄。
  4. 於 **全域變數（Global Variables）** 填入你的 `threads_cookie` 與 `ig_cookie`（抓取私人貼文或 Instagram 限時動態／精選時必填）。
- **一鍵更新（保留 Cookie）**：
  - 再次點選 **匯入 / 匯出 → 從 URL 匯入**，貼上同一條 `shortcuts-import.json` 固定連結並選 **合併（Merge）** 即可更新腳本；因 Cookie 變數已設定為匯出排除且預設留空，**重新匯入不會清除你原本填好的 Cookie**。

### 3. 電腦 Chrome 擴充功能
- **首次安裝**：
  1. 下載 `threads-ig-extension.zip` 並解壓縮，取得 `threads-extension` 資料夾。
  2. 在 Chrome 網址列開啟 `chrome://extensions`，開啟右上角 **開發人員模式**。
  3. 點選 **載入未封裝項目**，選擇解壓後的 `threads-extension` 資料夾。
- **更新**：下載新版 `threads-ig-extension.zip` 解壓覆蓋原 `threads-extension` 資料夾，回到 `chrome://extensions` 點擊該擴充功能的重新載入圖示即可。

### 4. iPhone 捷徑 / Scriptable
- **Scriptable 版**：開啟上方 `scriptable_parser.js` 連結複製全文，貼入 Scriptable App 的對應腳本並儲存即可完成安裝或更新（不影響捷徑內既有的 Cookie 設定）。
- **純捷徑內嵌版**：開啟上方 `shortcut_inline_parser.html` 連結取得最新內嵌 HTML/JS 範本，更新至捷徑中的 HTML「文字」動作即可。

### 5. 書籤版（備用）
- 開啟 `bookmarklet.txt`，全選複製整行 `javascript:...` 程式碼，貼為瀏覽器書籤的網址；在 Threads 或 Instagram 貼文頁點一下該書籤即可顯示下載按鈕。

### 6. 檔案校驗（`version.json`）
- 每次發佈均附帶 `version.json`，列出當前版本號、發佈時間與各檔案的 byte 大小及 SHA-256 雜湊值，可供下載前後核對完整性。
