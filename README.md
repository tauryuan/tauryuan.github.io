# tauryuan.github.io

GitHub Pages 根網域，主要用來放 **App Links / Universal Links 的驗證檔**，讓掃描分享網址時有裝 App 就直接開啟。
每個 App 的網頁放在自己的 repo（例如 `class-schedule` → https://tauryuan.github.io/class-schedule/），
新增 App 時在這兩個檔案各加一筆即可。

| 檔案 | 說明 |
| --- | --- |
| `.well-known/assetlinks.json` | Android。`sha256_cert_fingerprints` 要放**簽章金鑰**的 SHA-256。目前只有本機 debug 金鑰；上架 Google Play 後，到 Play Console →「應用程式完整性」複製「應用程式簽署金鑰」的 SHA-256 加進陣列。 |
| `.well-known/apple-app-site-association` | iOS。appIDs 是「Team ID.Bundle ID」（Team ID：D95Z87M9F7）。 |
| `.nojekyll` | 必要：沒有它 GitHub Pages 不會提供 `.well-known` 這種點開頭的資料夾。 |

驗證：
- Android：`adb shell pm get-app-links com.tauryuan.classschedule`（應顯示 `verified`）
- iOS：https://app-site-association.cdn-apple.com/a/v1/tauryuan.github.io
