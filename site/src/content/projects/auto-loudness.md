---
slug: auto-loudness
title: "Auto Loudness 自動響度標準化"
shortTitle: "Auto Loudness"
order: 6
version: "3.4.1"
releaseDate: "2026-12-19"
license: open
licenseLabel: "公開源碼 · MIT"
stack: ["JavaScript", "Chrome MV3", "Web Audio API", "BS.1770 LUFS"]
techs: ["web"]
category: utility
categoryLabel: "日常工具"
summary: "Chrome / Edge 影音響度自動校準：以 BS.1770 量測內容響度，影片開頭校準後鎖定增益，並從你的調整習慣學習合適的音量。"
commercial: false
external: true
downloadUrl: "https://github.com/Sid-1996/auto-loudness/releases/download/v3.4.1/auto-loudness-3.4.1.zip"
downloadLabel: "下載 v3.4.1 zip"
links:
  - label: "GitHub 原始碼"
    url: "https://github.com/Sid-1996/auto-loudness"
    kind: repo
  - label: "專案網站"
    url: "https://sid-1996.github.io/auto-loudness/"
    kind: demo
  - label: "所有版本（Releases）"
    url: "https://github.com/Sid-1996/auto-loudness/releases"
    kind: release
features:
  - title: "開頭校準、之後鎖定"
    detail: "新影片先用開頭約 3 秒的量測決定增益（取有效區塊中位數，片頭短促音效不會主導），鎖定後不再隨音量起伏漂移；只有可關閉的「護欄」會在內容突然大聲很多時往下壓。"
  - title: "BS.1770 響度量測"
    detail: "依 ITU BS.1770 標準做 K 加權與門檻量測（LUFS），算出內容本身有多大聲，而不是把所有聲音一律放大或壓小。"
  - title: "越用越貼合"
    detail: "從你手動調整音量的行為學習偏好（全站／場景／時段／網站各層偏移），並在彈窗透明顯示基準與計算依據；學習資料只存在你的瀏覽器。"
  - title: "場景與裝置分開記住"
    detail: "依人聲教學／音樂／遊戲動作／短影音給不同增益上限；耳機與喇叭各自記住目標響度，插拔輸出裝置時在播放頁提醒一鍵切換。"
  - title: "資料只留在本機"
    detail: "設定、學習資料與影片記憶只存 chrome.storage.local；除主動啟用的 LLM 場景分類與版本檢查外不連網，沒有廣告與付費功能。"
requirements:
  - "Google Chrome 111 以上（Edge 等 Chromium 系瀏覽器亦可）"
  - "開發者模式載入未封裝擴充功能（無建置流程）"
install:
  - "下載 auto-loudness-3.4.1.zip 並解壓縮（資料夾內要直接看得到 manifest.json）"
  - "開啟 chrome://extensions 並啟用右上角「開發人員模式」"
  - "點「載入未封裝項目」選該資料夾，重新整理影片頁面開始播放"
notes:
  - "本擴充沒有 update_url，不會自動更新；有新版本時請自行下載新版 zip 重新載入。"
  - "DRM 串流（如 Netflix）通常會略過接管；跨來源且無 CORS 的媒體無法量測。"
  - "輸出裝置（耳機／喇叭）瀏覽器無法自動判定，插拔後需在彈窗確認一次。"
motif: "VIII"
screenshots:
  - src: "/images/auto-loudness-popup-dark.png"
    alt: "Auto Loudness 工具列彈窗深色模式：即時響度、目標響度、增益與學習進度"
    caption: "工具列彈窗（深色模式）：即時響度、目標、增益與學習進度"
    width: 340
    height: 1426
---

Auto Loudness 是 Chrome / Edge 的 Manifest V3 擴充功能，處理的是「每支影片響度都不同、要一直手動調音量」這件日常小事：
它以 BS.1770 響度量測算出內容本身的 LUFS，在影片開頭校準增益、之後鎖定，不讓增益隨著對白與音樂起伏而抽動。

技術上刻意不做框架依賴：響度計算與學習權重等純邏輯集中在 `core.js` 並附 Node 單元測試；
與 B 站播放器內建響度正規化搶接管同一個 `<video>` 的衝突，則由 MAIN world 的 `mainworld.js` 以靜音替代節點化解，
讓播放器照常換片、聲音仍由本擴充輸出。

此專案有自己的專案網站與隱私權政策頁；本站只做收錄與下載導引，擴充功能本身不經過本站。
