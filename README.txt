AI Crypto Trading Pro — GitHub Pages 第一版
================================================

檔案
- index.html：APP 主程式
- manifest.webmanifest：iPhone 主畫面安裝資訊
- sw.js：同源靜態檔案快取
- README.txt：本說明

功能
- BTCUSDT、ETHUSDT 個別行情與 15m / 30m / 1H 分析
- Bitget USDT 永續合約全市場 ticker 初篩
- 依 24 小時 USDT 成交額篩選前 25 個高流動性候選，再抓取三週期 K 線分析
- 顯示最高評分的最多 5 個 LONG / SHORT 訊號（70 分門檻）
- ATR × 1.5 停損距離、TP1 = 1R、TP2 依風險報酬比
- WAIT 時仍計算做多及做空兩套假設性停損與停利參考價
- 本機訊號紀錄與 CSV 匯出
- 每 60 秒更新 BTC/ETH；每 5 分鐘重新掃描候選幣

重要限制
1. 本版只掃描全市場 ticker，再分析成交額前 25 名且成交額至少 5,000,000 USDT 的候選幣；並非對每一個合約都抓取三套 K 線。這樣可降低 iPhone 瀏覽器 API 請求量。
2. 訊號分數是規則符合程度，不是勝率或獲利機率。策略尚未完成歷史回測。
3. 使用公開 API，不需要 Bitget API Key；不會自動下單。
4. 瀏覽器頁面關閉後不會持續掃描；沒有背景推播。
5. 訊號紀錄存在目前瀏覽器 localStorage，清除網站資料或更換設備可能遺失。
6. 建議透過 GitHub Pages HTTPS 網站使用，不要只用 iPhone「檔案」App 直接開啟 HTML，否則部分瀏覽器功能可能受限。

部署
1. 將四個檔案放在 GitHub 專案根目錄。
2. 確認 GitHub Pages 指向正確分支及根目錄。
3. 等待部署完成後，用 Safari 開啟 GitHub Pages 網址。
4. Safari 分享按鈕 → 加入主畫面。

資料來源：Bitget 公開市場 API 文件
https://www.bitget.com/docs/catalog/classic-contract-market/classic-contract-market
