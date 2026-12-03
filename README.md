# 日序 Daymark

個人行程與待辦單頁網站。使用原生 HTML、CSS、JavaScript 與 Firebase Web SDK；Google 登入與 Firestore 即時同步由瀏覽器直接連接 Firebase，不使用 Cloud Functions、不需要 Blaze。

## 功能

- 行程月曆與清單檢視、搜尋、分類篩選，以及新增、編輯、刪除。
- 任務新增、完成狀態、截止時間與優先順序建議。
- 行程與任務同步至登入者自己的 Firestore 空間。
- Google 登入由 Firebase Authentication 提供。
- Gemini 助理使用 Firebase AI Logic Gemini Developer API；新增、修改、刪除前會先要求確認。
- LINE 登入使用 Firebase Identity Platform OIDC provider `oidc.line`；需先在 Firebase Authentication 設定 OIDC，並填入 LINE Login channel 資料。

## 專案

- 網站：https://115707002-boop.github.io/20261030/
- GitHub：https://github.com/115707002-boop/20261030
- Firebase 專案：`daymark-20261030-ncu`

## Firebase 基本設定

1. Firebase Console → Authentication → Sign-in method，啟用 Google provider。
2. Authentication → Settings → Authorized domains，確認 `115707002-boop.github.io` 已列入（已完成）。
3. Firestore Database → Rules，發布本專案 `firestore.rules`（已完成）。資料路徑為 `users/{Firebase UID}/items/{itemId}`，規則只允許該 UID 讀寫自己的資料。

## Gemini 助理（選用，不需 Blaze）

Firebase 官方文件說 Gemini Developer API 免費方案可在 Spark 使用，不需提供付款方式；Firebase AI Logic 本身不收費，但模型有各自的使用限制。不要改選 Agent Platform Gemini API，該選項需要 Blaze。

1. Firebase Console → AI Services → AI Logic → Get started，選 Gemini Developer API 完成 API 啟用流程。
2. AI Logic 自動要求 App Check。Firebase Console → App Check → Apps → Daymark Web，註冊 Fraud Defense（reCAPTCHA Enterprise）驗證提供者，取得網站 Site Key。
3. 將 Site Key 填入 `index.html` 的 `APP_CHECK_SITE_KEY`。只使用 Firebase 給這個網頁應用程式的 Site Key，不要放 Gemini API key。
4. 重新發布 GitHub Pages。使用者送出助理問題時，問題與當前行程會傳送至 Gemini；行程異動必須先按確認。

目前專案尚未註冊 App Check provider，因此 Gemini 助理會顯示設定提示；Google 登入和 Firestore 同步可獨立使用。Firebase AI Logic 使用 Gemini Developer API 的方式和免費方案限制請參閱[官方定價說明](https://firebase.google.com/docs/ai-logic/pricing)及[網頁快速入門](https://firebase.google.com/docs/ai-logic/get-started?platform=web)。

## LINE 登入（選用）

LINE 登入需 Firebase Authentication with Identity Platform 的自訂 OIDC provider。在 Firebase Authentication 啟用 Identity Platform 並建立 provider ID `line`，依 LINE Login OIDC 設定填入 issuer、client ID 與 client secret，Callback URL 使用 Firebase 顯示的 handler URL，再貼到 LINE Developers。Channel Secret 只填 Firebase provider 設定，不能放前端或 GitHub。Firebase Spark 對 OIDC 有每日活躍使用者上限（官方文件列為 2 DAU），超過限制可能無法登入。

## 部署 Firestore 規則（可選 CLI）

已登入 Firebase CLI 的環境可執行：

```sh
firebase use daymark-20261030-ncu
firebase deploy --only firestore:rules
```

## 安全與設定

Firebase Web API key 是公開用戶端設定識別碼，會出現在網頁程式中；資料權限由 Authentication 與 Firestore Rules 控制。這不是 Gemini API key。請勿把 LINE Channel Secret 或 Gemini API key 放入前端或 GitHub。

## 本機預覽

直接開啟 `index.html` 可查看版面。登入與 Firestore 操作需由 HTTPS 網站或本機 HTTP server 開啟，並完成上述 Firebase Authentication 與 Firestore 設定。
