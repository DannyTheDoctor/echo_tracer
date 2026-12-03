# 專案程式碼檢視問題清單（Code Review）

> 檢視日期：2026-12-03  
> 檢視範圍：`index.html`、`scan-form.html`、`qrcode-generator.html`、`google-apps-script.js`

---

## P0 — 嚴重 Bug（直接影響功能或造成異常資料）

- [ ] **`scan-form.html` 借出送出必爆 `ReferenceError`，且 `location` 誤指 `window.location`**
  - **位置**：`scan-form.html` L595-L608、L636-L640
  - **問題**：`const phoneNumber` 與 `const location` 宣告在 `if (actionType === '借出')` 區塊內，但在 `try` 區塊的 L638-L639 存取這兩個變數，導致 `localStorage.setItem('dm_phoneNumber', phoneNumber)` 必定拋出 `ReferenceError`，下一行的 `location` 亦會解析成 `window.location`。
  - **影響**：POST 已寫入 Google Sheets 卻一定跳入 `catch` 顯示「送出失敗」，容易誘發使用者重送造成重複紀錄，且 `localStorage` 與 `form.reset()` 永遠不會執行。
  - **建議修法**：改存 `data.username` 與 `data.location`（並加上 `try/catch` 保護 `localStorage`）。

- [ ] **`google-apps-script.js` 的 `getAllLatest` 寫死過時設備 ID 且重複讀取整張表 3 次**
  - **位置**：`google-apps-script.js` L72-L86
  - **問題**：寫死 `['device_a', 'device_b', 'device_c']`，與前端實際名稱（`CVC echo`、`新三頭超音波`、`舊二頭超音波`）不符；且迴圈內呼叫 `getLatestDeviceRecord` 重複讀取試算表 3 次。
  - **建議修法**：同步實際設備清單並改為只讀一次試算表；同步更新 `index.html`（L957-L961）改用單次 `getAllLatest` 請求取代 3 次 `getLatest`。

- [ ] **`qrcode-generator.html` 存在反射型 XSS 漏洞**
  - **位置**：`qrcode-generator.html` L438-L464、L487-L495
  - **問題**：頁面載入時自動讀取 URL 參數 `?base=...` 並呼叫 `generateUrls()`，未經驗證與跳脫就直接插入 `card.innerHTML` 與行內 `onclick="copyUrl(this, '...')"`.
  - **建議修法**：用 `new URL()` 驗證 `http:` / `https:` 協定並以 `url.searchParams.set()` 組網址；DOM 渲染改用 `textContent` 與 `addEventListener('click', ...)`。

- [ ] **`index.html` Modal 開啟時，錯誤訊息被遮在背景後方看不到**
  - **位置**：`index.html` L1101-L1107、L1144-L1147、L1193-L1196
  - **問題**：借出／歸還表單驗證失敗或 `fetch` 失敗時，錯誤寫入 `#globalMessage`，但 Modal 仍未關閉且遮罩為 `z-index: 1000`，使用者完全看不到錯誤提示。
  - **建議修法**：在 `#borrowModal` 與 `#returnModal` 內各自新增專屬錯誤顯示元素。

- [ ] **`mode: 'no-cors'` 隱藏所有後端錯誤，且 `setTimeout(..., 1000)` 容易抓到舊狀態**
  - **位置**：`index.html` L1113-L1138、L1166-L1187；`scan-form.html` L620-L627
  - **問題**：`mode: 'no-cors'` 會丟棄 `Content-Type: application/json` 標頭並回傳 opaque response，無法偵測 GAS 錯誤或 HTTP 錯誤；寫死 1 秒後重抓狀態在 GAS 冷啟動時常抓到舊資料。
  - **建議修法**：移除 `mode: 'no-cors'` 並改用 `Content-Type: text/plain;charset=utf-8`，直接 `await response.json()` 驗證 `{ status: 'success' }` 後再刷新設備狀態。

---

## P1 — 中度 Bug、資料正確性與安全性

- [ ] **`scan-form.html` 歸還表單有未閉合的 `<div class="formheader">`**
  - **位置**：`scan-form.html` L545-L560
  - **問題**：L545 多出一個未閉合的 `<div class="formheader">`，導致後續所有歸還區塊皆被包進 `text-align: center` 的容器內。
  - **建議修法**：移除多餘的開頭標籤與註解掉的舊 HTML。

- [ ] **`index.html` 載入中及載入失敗時，「借出」與「歸還」兩顆按鈕同時顯示且無間距**
  - **位置**：`index.html` L762-L775、L798-L811、L834-L847、L1060-L1065
  - **問題**：初始狀態兩顆按鈕皆可見且緊貼在一起、皆可點擊；載入失敗時按鈕也未停用或隱藏。
  - **建議修法**：預設隱藏或停用按鈕，待狀態成功回傳後才顯示對應操作按鈕；載入失敗時保持不可操作並提示重試。

- [ ] **`index.html` `formatPhoneNumber(0)` 會把公務機號碼 `0000` 誤判成 `-`**
  - **位置**：`index.html` L963-L966
  - **問題**：Google Sheets 會把 `"0912"`、`"0000"` 轉為數字 `912`、`0`，而 `if (!value || value === '-')` 會將 `0` 判為 falsy。
  - **建議修法**：前端改為檢查 `value === null || value === undefined || value === '' || value === '-'`；後端寫入公務機號碼前加上單引號或強制純文字格式，避免試算表自動去零。

- [ ] **`google-apps-script.js` 補強併發安全、輸入驗證、公式注入防護與分頁指定**
  - **位置**：`google-apps-script.js` L19-L51、L54-L98、L101-L123
  - **待修正項目**：
    - `doPost` 使用 `LockService.getScriptLock()` 避免併發寫入競爭。
    - 驗證 `deviceId`、`borrowStatus`、`username`、`location` 白名單與格式；過濾以 `=`、`+`、`-`、`@` 開頭的字串以防試算表公式注入。
    - 將 `getActiveSheet()` 改為 `getSheetByName('...')`，避免分頁順序變動造成讀寫錯表。
    - 加入 `e` / `e.parameter` / `e.postData` 存在性檢查，且不要直接把 `error.toString()` 暴露給外部呼叫端。
    - 評估效能優化（資料量成長後，從尾端分批讀取或維護獨立的「最新狀態」摘要分頁）。

- [ ] **`qrcode-generator.html` `copyUrl` 連點卡死與非 HTTPS 報錯**
  - **位置**：`qrcode-generator.html` L471-L484
  - **問題**：2 秒內連點第二次會把 `originalText` 覆蓋成 `'已複製！'`；在非 HTTPS / `file://` 環境 `navigator.clipboard` 為 `undefined` 會同步拋錯。
  - **建議修法**：使用固定文案（如 `'複製 URL'`）並搭配 `clearTimeout`；檢查 `navigator.clipboard?.writeText` 並提供 `execCommand('copy')` 或明確提示作為降級處理。

- [ ] **`qrcode-generator.html` `autoFillCurrentUrl()` 與查詢參數拼接不穩健**
  - **位置**：`qrcode-generator.html` L412-L416、L431-L432
  - **問題**：`currentUrl.lastIndexOf('/')` 遇到查詢參數內含 `/` 時會截錯；若 `baseUrl` 已含 `?` 直接拼接會產生兩個 `?`。
  - **建議修法**：改用 `new URL('scan-form.html', window.location.href).href` 與 `URL` / `URLSearchParams` 組網址。

- [ ] **`localStorage` 讀寫缺少 `try/catch` 與舊選項檢查**
  - **位置**：`index.html` L1071-L1072、L1131-L1132；`scan-form.html` L530-L537、L638-L639
  - **問題**：無痕模式或受限 WebView 存取 `localStorage` 可能拋 `SecurityError`；若 `dm_location` 不再存在於 `<select>` 選項中，會讓選單顯示空白。
  - **建議修法**：封裝安全讀寫 helper（含 `try/catch`），帶入 `<select>` 前確認選項存在。

---

## P2 — UI／UX、無障礙與程式碼細節

- [ ] **修正 `#globalMessage` 計時器競爭**：`index.html`（L1140-L1142、L1189-L1191）記錄 timer ID，每次顯示新訊息前先 `clearTimeout`。
- [ ] **修正重整按鈕連點與 `async` 未等待**：`index.html`（L855、L957-L961）在 `loadAllDevices()` 使用 `await Promise.all(...)`（或改單一請求），載入期間停用重整按鈕避免重複請求與回應亂序覆寫。
- [ ] **補齊或清理缺失／多餘的 CSS**：
  - `scan-form.html` L58（`fadeInDown`）、L394（`fadeIn`）補定義 `@keyframes`，並清理未使用的 `.header-icon`、`.formheader-icon`、`.device-name`、`.type-badge`、`.copyright`。
  - `index.html` L930（`.return-btn`）、L763（`.btn-borrow`／`.btn-return`）補樣式或移除無效 class；`.btn:hover` 與 `.btn:hover::before` 加上 `:not(:disabled)` 並調整波紋尺寸；移除 `.device-card` 多餘的 `cursor: pointer`（L132）。
- [ ] **統一借出／歸還 SVG 圖示方向**：`index.html`（L764-L772）與 `qrcode-generator.html`（L445-L457）目前上下箭頭剛好相反。
- [ ] **補載 Google Fonts `600` 字重**：`index.html`（L8）與 `scan-form.html`（L8）補上 `600` 以符合 CSS 大量使用的 `font-weight: 600`。
- [ ] **改善無障礙（a11y）**：
  - `scan-form.html`（L5）移除 `maximum-scale=1.0, user-scalable=no`，允許使用者縮放。
  - `index.html`（L868-L934）Modal 支援 `Escape` 鍵關閉、補上 `role="dialog"`、`aria-modal="true"`、`aria-labelledby` 與開啟時自動 focus。
- [ ] **清理殘留程式碼與一致性**：
  - `scan-form.html`（L682）與 `qrcode-generator.html`（L400）移除過時的 `document.write()`，統一改用 `<span id="year">`。
  - `index.html` 移除除錯用 `console.log`（L1023、L1026、L1051），統一標點符號（L1194 半形逗號改全形）。
  - `scan-form.html` 清除註解掉的大段舊 HTML（L479-L488、L546-L555）。
  - 評估是否將 `qrcode-generator.html` 重新命名（如 `url-generator.html`）或補上真正的 QR Code 產生功能，避免檔名與功能不符。

---

## P3 — 架構與可維護性改善

- [ ] **抽離共用設定檔 `config.js` 與樣式檔 `styles.css`**
  - 統一管理 `SCRIPT_URL`、設備清單與歸還地點、借出病棟清單、`safeStorage` 等共用工具，以及共用設計系統 CSS 與 Logo SVG。
  - 將 `index.html` 的設備卡片與病棟 `<option>` 改為由 `config.js` 動態渲染，避免多檔手動同步再次脫節。
- [ ] **評估後端存取保護機制**
  - 若不希望公開網址被任意寫入，可評估加上簡易驗證 token，或調整 Apps Script 存取權限（例如限特定 Google Workspace 網域帳號）。
