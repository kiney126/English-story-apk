StoryBridge 英漢雙語故事館 — Android APK 打包專案（含原生離線語音朗讀）
======================================================================

本專案已將離線版 HTML 與 Android 原生 TextToSpeech (TTS) 引擎橋接完成：
- 安裝後完全無需上網即可閱讀故事、查單字、用生字本與翻轉生字卡。
- 點擊「▶ 朗讀」或單句 🔊 會直接呼叫手機內建的 Android 英語語音引擎，解決一般 WebView 無法發聲的問題。

【方法一：免安裝軟件，用 GitHub 雲端自動產生 APK（最簡單）】
1. 登入 GitHub（免費帳號即可），建立一個新的 Repository（可設為 Private）。
2. 將本 ZIP 壓縮檔解壓縮後的全部檔案（包含 .github 資料夾）上傳到該 Repository。
3. 點擊上方的「Actions」分頁，等待約 1–2 分鐘讓「Build Android APK」跑完出現綠色勾號。
4. 點進去該次執行紀錄，在最下方「Artifacts」點擊下載 `StoryBridge-APK`，解壓後裡面的 `app-debug.apk` 傳到 Android 手機安裝即可。

【方法二：用電腦 Android Studio 本機打包】
1. 解壓縮本 ZIP，用 Android Studio 選擇「Open」開啟資料夾。
2. 等待 Gradle 同步完成後，點上方選單 Build -> Build Bundle(s) / APK(s) -> Build APK(s)。
3. 完成後即可在 `app/build/outputs/apk/debug/app-debug.apk` 取得安裝檔。

【手機離線語音小貼士】
如手機未下載英語離線語音包，可在 Android「設定」>「系統」>「語言與輸入」>「文字轉語音輸出」下載英文（美國）離線語音。
