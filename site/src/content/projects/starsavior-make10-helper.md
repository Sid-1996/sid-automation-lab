---
slug: starsavior-make10-helper
title: "《Star Savior》數字10消除提示器"
shortTitle: "Star Savior 10消除提示器"
order: 7
version: "1.0.0"
releaseDate: "2026-09-17"
license: open
licenseLabel: "公開源碼 · MIT"
stack: ["python 3.13", "pyqt6", "opencv", "WGC 後台抓圖"]
techs: ["python"]
category: puzzle
categoryLabel: "益智遊戲輔助"
summary: "只讀畫面、不操作遊戲的視覺提示器：模板比對辨識 10×15 棋盤，用彩色編號框出前 N 組「湊滿 10」的消除建議拖曳路徑。"
commercial: false
external: false
downloadUrl: "https://github.com/Sid-1996/starsavior-make10-helper/releases/download/v1.0.0/StarSaviorHelper.exe"
downloadLabel: "下載 StarSaviorHelper.exe"
links:
  - label: "GitHub 原始碼"
    url: "https://github.com/Sid-1996/starsavior-make10-helper"
    kind: repo
  - label: "所有版本（Releases）"
    url: "https://github.com/Sid-1996/starsavior-make10-helper/releases"
    kind: release
features:
  - title: "只提示、不操作"
    detail: "透明 Overlay 只顯示框線與編號、不接收滑鼠也不搶焦點；拖曳起終點由玩家自己操作，監控總開關 F8 也只控制提示流程，不送出任何輸入。"
  - title: "框選一次、自動對齊"
    detail: "首次使用拖曳框住 10×15 棋盤後自動對齊實際邊界，位置以視窗相對比例儲存；搬窗或換解析度不用重框，啟動時自動吸附校正。"
  - title: "連續偵測、跳過動畫"
    detail: "每 300ms 比對畫面，連續 3 幀穩定且與基準不同才重新辨識；消除動畫的過渡幀自動跳過，棋盤沒變時維持原本提示（Hint Lock）。"
  - title: "彩色編號多組提示"
    detail: "一次顯示前 N 組（1~10，預設 5）合法消除矩形，各組不同顏色加編號徽章，1 號首選亮綠粗框；同一組數字的重複框只留最小一個。"
  - title: "後台抓圖照常工作"
    detail: "優先以 Windows 後台抓圖取得被遮擋的遊戲畫面，不可用時退回前景模式；遊戲最小化自動等待、關閉自動停止。"
requirements:
  - "Windows 10 1803 以上 64-bit（後台抓圖需求；舊系統退回前景模式，遊戲需保持可見）"
  - "安裝版免 Python 環境；原始碼開發需 Python 3.13（uv 管理）"
install:
  - "下載 StarSaviorHelper.exe（約 88 MB，Windows 免安裝綠色版）"
  - "開啟遊戲（視窗標題 StarSavior）後再開本工具"
  - "首次使用依引導框選棋盤，按 F8 開始監控"
notes:
  - "本工具只讀取遊戲畫面並顯示提示，不修改遊戲、不送出任何滑鼠／鍵盤操作；請遵守遊戲服務條款，使用風險自負。"
  - "遊戲若改版換了數字字體，辨識可能出現 UNKNOWN，需以新截圖重建模板。"
  - "設定檔（settings.json）與日誌會留在 exe 旁邊，刪掉 exe 即乾淨移除。"
motif: "IX"
screenshots:
  - src: "/images/starsavior-demo-early.webp"
    alt: "Star Savior 10消除提示器開局滿盤：彩色編號框標示前幾組消除矩形"
    caption: "開局滿盤提示：1 號綠框為首選建議"
    width: 1536
    height: 860
  - src: "/images/starsavior-demo-mid.webp"
    alt: "Star Savior 10消除提示器中盤：消除留下的空格被跨越，提示自動跟著新盤面走"
    caption: "中盤提示：留下的空格可跨越，提示跟隨新盤面"
    width: 1536
    height: 863
---

《Star Savior》數字 10 消除提示器是本站「只看不碰」原則的另一個實作：
它以模板比對辨識 10×15 棋盤，純函式求解器列出所有合法消除矩形，提示選擇器挑出前 N 組後以透明 Overlay 顯示建議路徑，
整個管線（ROI → 辨識 → 求解 → 提示）分層可測，Solver 與暴力參考實作在整合測試中互相驗證。

抓圖與座標是這類工具的常見難點：它優先使用 WGC 後台抓圖讓被蓋住的遊戲也能分析，
設定檔只存視窗相對比例，搬窗或換解析度不用重框；座標全程使用實體螢幕像素，避免 DPI 縮放造成錯位。
