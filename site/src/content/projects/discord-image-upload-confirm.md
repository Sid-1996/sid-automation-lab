---
slug: discord-image-upload-confirm
title: "Discord / Stoat 圖片轉網址擴充"
shortTitle: "Discord 圖片轉網址"
order: 8
version: "1.3.0"
releaseDate: "2026-12-16"
license: open
licenseLabel: "公開源碼 · MIT"
stack: ["JavaScript", "Chrome MV3", "Edge"]
techs: ["web"]
category: utility
categoryLabel: "日常工具"
summary: "在 Discord / Stoat 貼上或拖曳圖片時，先上傳到所選圖床換取網址再貼回輸入框——送出的是文字訊息不是附件，並附上傳前確認防誤傳。"
commercial: false
external: true
downloadUrl: "https://github.com/Sid-1996/discord-image-upload-confirm/releases"
downloadLabel: "前往 Releases 下載"
links:
  - label: "GitHub 原始碼"
    url: "https://github.com/Sid-1996/discord-image-upload-confirm"
    kind: repo
  - label: "專案網站與安裝指南"
    url: "https://sid-1996.github.io/discord-image-upload-confirm/"
    kind: demo
  - label: "所有版本（Releases）"
    url: "https://github.com/Sid-1996/discord-image-upload-confirm/releases"
    kind: release
features:
  - title: "圖片轉網址流程"
    detail: "把貼上／拖曳的圖片上傳到 Uguu、Catbox 或 ImgLink 換取公開網址，再把網址插入原本的訊息輸入框；Uguu 與 Catbox 免帳號，ImgLink 需自備 API Key。"
  - title: "只在指定範圍攔截"
    detail: "預設攔截清單是空的；可把目前頻道或整個伺服器加入清單，或切成全站攔截／完全停用，切換即時生效，不影響其他地方的原有行為。"
  - title: "上傳前確認防誤傳"
    detail: "確認視窗顯示縮圖可逐張勾選、焦點預設在「取消」，上傳期間可取消或跳過目前圖片，單張失敗可直接改用另一個圖床重試。"
  - title: "重複辨識與上傳紀錄"
    detail: "以本機分塊雜湊辨識相同圖片（可重用既有網址或重新上傳）；選項頁可搜尋、依圖床／日期篩選、複製、刪除與檢查連結，紀錄上限 200 筆。"
  - title: "五語系介面"
    detail: "繁體中文、简体中文、English、日本語、한국어，介面語言自動跟隨瀏覽器設定。"
requirements:
  - "Google Chrome 或 Microsoft Edge（MV3 擴充功能）"
  - "ImgLink 圖床需自行註冊並設定 API Key（Uguu／Catbox 免帳號）"
install:
  - "從 Releases 下載 ZIP 並解壓縮到一個資料夾"
  - "開啟 chrome://extensions（Edge：edge://extensions）並啟用「開發人員模式」"
  - "點「載入未封裝項目」選取該資料夾，重新整理 Discord / Stoat 分頁"
notes:
  - "圖片會傳送到你所選擇的第三方圖床，任何取得網址的人都可能檢視圖片；圖床刪檔或過期後，訊息裡只會剩下一條網址。"
  - "此工具改變的是傳遞路徑，不保證能避免平台審核或限制；本擴充與 Discord、Stoat、Uguu、Catbox、ImgLink 均無隸屬關係。"
  - "有新版本時只會提示、不自動下載更新，請自行下載新版 ZIP 重新載入。"
motif: "X"
screenshots:
  - src: "/images/discord-upload-popup.png"
    alt: "Discord 圖片轉網址擴充的工具列彈窗：攔截範圍模式切換"
    caption: "攔截範圍設定：只在清單中、整個平台或全部停用"
    width: 420
    height: 480
  - src: "/images/discord-upload-modal.png"
    alt: "Discord 圖片轉網址擴充的上傳前確認視窗：縮圖、勾選與圖床選擇"
    caption: "上傳前確認視窗：逐張勾選並選擇圖床"
    width: 867
    height: 730
---

Discord / Stoat 圖片轉網址擴充處理的是「貼圖片」這個動作的替代路徑：
在你加入清單的頻道貼上或拖曳圖片時，它先跳出確認視窗，確認後把圖片傳到所選圖床換取網址，
再把網址當成文字插回原本的訊息輸入框——你按 Enter 送出的是一則文字訊息，平台會把連結顯示成圖片預覽。

這條路徑的存在，是回應直接上傳附件時嚴格審核的實務問題（例如某些伺服器關閉附件上傳或權限不足）；
但連結本身仍可能被平台檢查，工具不會、也無法保證任何結果。

此專案有自己的專案網站與隱私權政策頁，擴充功能不經過本站；本站只做收錄與下載導引。
