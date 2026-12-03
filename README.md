# 日序 Daymark

個人行程與待辦單頁網站，前端使用 HTML、CSS、JavaScript；不使用前端框架。使用 Google 或 LINE 登入後，行程由 Firebase Functions 驗證及同步至 Firestore。待辦目前依登入帳戶保存在瀏覽器。Gemini 助理只在使用者送出問題時讀取該帳戶的行程；新增、修改、刪除行程都需要使用者按確認。

## 功能

- 月曆與清單檢視、月份導覽、行程搜尋及工作／個人／健康／學習／家庭／其他分類篩選。
- 新增、編輯、刪除行程；支援全天事件、時間、地點及備註。
- 今日任務摘要、待辦完成狀態與優先順序建議。
- Gemini 行程助理會先提出操作內容，需使用者確認才會變更行程。
- 行程即時同步至登入帳戶的 Firestore 資料空間。

## 專案

- 網站：<https://115707002-boop.github.io/20261030/>
- GitHub：<https://github.com/115707002-boop/20261030>
- Firebase 專案：`daymark-20261030-ncu`
- Functions：Node.js 20，部署區域 `asia-east1`

## 設定登入

1. Google Cloud Console 建立 Web OAuth Client ID，將 `https://115707002-boop.github.io` 加入 Authorized JavaScript origins。
2. LINE Developers 建立 LINE Login channel 與 LIFF app，啟用 `openid`、`profile` scopes，Endpoint URL 設為 `https://115707002-boop.github.io/20261030/`。記下 LIFF ID 與該 channel 的 Channel ID。
3. 將 OAuth Client ID 和 LINE Channel ID 寫入專案根目錄的 `.env.daymark-20261030-ncu`：

   ```dotenv
   GOOGLE_CLIENT_ID=你的Google網頁用戶端ID
   LINE_CHANNEL_ID=你的LINE_Login_Channel_ID
   ```

4. 將 `index.html` 裡的 `YOUR_GOOGLE_OAUTH_CLIENT_ID`、`YOUR_LINE_LIFF_ID` 換成對應的 Google Client ID 和 LIFF ID。這兩個是公開用戶端識別碼，不是密鑰。

## 設定伺服器密鑰及部署

請在本機終端機執行，密鑰只輸入 Firebase Secret Manager，不要貼到網頁、GitHub、README 或聊天內容：

```sh
npm install --global firebase-tools
firebase login
firebase use daymark-20261030-ncu
firebase functions:secrets:set SESSION_SIGNING_SECRET
firebase functions:secrets:set GEMINI_API_KEY
firebase deploy --only functions,firestore:rules
```

`SESSION_SIGNING_SECRET` 請使用至少 32 bytes 的隨機值。Gemini API key 由伺服器函式讀取。Firebase 專案需啟用 Firestore、Functions 和計費方案，首次部署也可能要求啟用相關 Google Cloud API。

## 本機預覽

`index.html` 可直接開啟檢視版面。Google / LINE OAuth 只接受已登記的網站來源；要完整操作登入與雲端同步，請透過 HTTPS 網站開啟並完成以上控制台設定及 Firebase 部署。

## 資料與安全

- 行程欄位（名稱、開始／結束時間、地點、備註、分類）依登入帳戶保存於 Firestore。
- 待辦、完成狀態與排序目前存在瀏覽器 `localStorage`，不跨裝置同步。
- Firestore 規則拒絕瀏覽器直接讀寫；Functions 先驗證 Google ID token 或 LINE ID token，再簽發限時工作階段。
- LINE Channel Secret、Gemini API key 和工作階段簽章密鑰不得放進公開前端或 GitHub。
- 首次登入會建立三筆範例行程；可以在網站中刪除或修改。

