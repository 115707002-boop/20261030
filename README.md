# 日序 Daymark

個人行程與待辦單頁網站。使用原生 HTML、CSS、JavaScript 與 Firebase Web SDK；Google 登入、Firestore 即時同步都由瀏覽器直接連接 Firebase，不使用 Cloud Functions、不需要 Blaze。

## 功能

- 行程月曆與清單檢視、搜尋、分類篩選，以及新增、編輯、刪除。
- 任務新增、完成狀態、截止時間與優先順序建議。
- 行程與任務同步至登入者自己的 Firestore 空間。
- Google 登入由 Firebase Authentication 提供。
- LINE 登入使用 Firebase Identity Platform OIDC provider `oidc.line`；需先在 Firebase Authentication 設定 OIDC，並填入 LINE Login channel 資料。

## 專案

- 網站：https://115707002-boop.github.io/20261030/
- GitHub：https://github.com/115707002-boop/20261030
- Firebase 專案：`daymark-20261030-ncu`

## Firebase 一次性設定

1. Firebase Console → Authentication → Sign-in method，啟用 Google provider。
2. Authentication → Settings → Authorized domains，加入 `115707002-boop.github.io`。
3. Firestore Database → Rules，貼上本專案 `firestore.rules` 並按「發布」。資料路徑為 `users/{Firebase UID}/items/{itemId}`，規則只允許該 UID 讀寫自己的資料。
4. GitHub Pages 網址必須使用 HTTPS。完成後重新載入登入頁即可。

### LINE 登入（選用）

LINE 登入需 Firebase Authentication with Identity Platform 的自訂 OIDC provider。在 Firebase Authentication 啟用 Identity Platform 並建立 provider ID `line`，依 LINE Login 的 OIDC 設定填入 issuer、client ID 與 client secret，回呼網址則使用 Firebase 顯示的 handler URL；在 LINE Developers 將該回呼網址設為 Callback URL。Channel Secret 只填 Firebase provider 設定，不能放前端或 GitHub。Firebase Spark 對 OIDC 有每日活躍使用者上限（官方文件列為 2 DAU），超過限制可能無法登入。

## 部署 Firestore 規則（可選 CLI）

已登入 Firebase CLI 的環境可執行：

```sh
firebase use daymark-20261030-ncu
firebase deploy --only firestore:rules
```

## 費用與限制

此版本不部署 Functions，也不呼叫 Gemini；助理面板只顯示本機提示。Google 登入與 Firestore 依 Firebase Spark 免費方案的配額運作。Firebase Web API key 是 Firebase 用戶端設定識別碼，會出現在網頁程式中；資料權限由 Authentication 與 Firestore Rules 控制，不是靠隱藏 API key。建議在 Google Cloud API Credentials 將 API key 限制為網站 referrer 與必要 Firebase API。

## 本機預覽

直接開啟 `index.html` 可查看版面。登入與 Firestore 操作需由 HTTPS 網站或本機 HTTP server 開啟，並完成上述 Firebase Authentication 與 Firestore 設定。
