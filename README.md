# 📈 LINE 智能財經大腦 (AI Stock Assistant)

這是一個基於 FastAPI、LINE Messaging API 與 Llama-3 (Groq) 打造的全自動雲端股票分析機器人。本專案從零開始建置，經歷了從本地端腳本到雲端 24 小時服務的架構演進，並克服了免費雲端主機的各項限制。

## ✨ 核心亮點功能

1. **即時股票健檢 (查詢 [股票代號])**
   - 整合 yfinance 抓取美股/台股即時股價、本益比、營收成長率。
   - 透過 **Groq AI (Llama-3)** 將複雜財報數據轉化為白話文投資建議。
   - 支援台股上市 (.TW) 與上櫃 (.TWO) 後綴。

2. **全自動雙時段排程廣播**
   - **09:00 盤中監控**：即時掃描追蹤清單，偵測價量異常、突破/跌破關鍵價位，以及突發重大外電新聞。
   - **18:30 盤後報告**：自動結算當日籌碼變化（外資/投信買賣超）、營收創高警示，以及處置股追蹤預警。

3. **跨平台多人派發**
   - 除了 LINE Flex Message 精美卡片推播，還支援將盤後報告整理並透過 Email 自動發送給多個註冊信箱。

## ⚙️ 技術堆疊 (Tech Stack)

- **Backend**: Python 3, FastAPI, Uvicorn
- **AI Engine**: Groq API (Llama-3-8b-instant)
- **Database**: PostgreSQL (Neon Serverless) / SQLAlchemy ORM
- **Automation**: APScheduler (時區校正為 Asia/Taipei)
- **Messaging**: LINE Messaging API SDK
- **Data Source**: yfinance, feedparser (Yahoo Finance RSS)
- **Deployment**: Render Web Service + UptimeRobot (防休眠機制)

## 📂 專案架構 (Modular Design)

專案採用高度模組化設計，分為七大核心元件：
- main.py: FastAPI 進入點、LINE Webhook 處理與背景任務分發。
- ot_logic.py: 處理使用者指令路由、產生 Flex Message JSON 版面。
- data_fetcher.py: 負責對外 API 請求（yfinance 爬蟲、新聞 RSS、Groq AI 對話）。
- monitor_logic.py: 存放盤中/盤後監控的判斷邏輯與 AI 觸發條件設定。
- database.py: SQLAlchemy 資料庫連線與 ORM 模型設定 (包含 SSL 斷線重連機制)。
- scheduler_task.py: APScheduler 背景排程迴圈，定時觸發盤中與盤後任務。
- email_sender.py: SMTP 郵件發送模組。
- 
equirements.txt: 雲端主機環境建置相依套件清單。

## ⚠️ 資安與部署聲明

為確保資安，本專案實施嚴格的 .env 環境變數隔離。所有 API Keys (包含 LINE Token、Groq API Key、資料庫連線字串、Email 密碼) 皆存放於雲端主機的環境變數後台。
## 👤 開發方式與個人貢獻（Development & Contributions）

本專案採用 **Human-AI Collaboration（人機協作開發）** 模式，由本人負責功能需求、實際使用測試與成果回饋，並透過 Google Antigravity AI 協助完成程式開發、系統整合及技術問題修正。

### 個人負責工作（My Contributions）

- **功能需求規劃：** 根據實際股票資訊查詢與追蹤需求，提出個股分析、AI 財經解說、盤中異常監控、分級警示及盤後自動報告等功能構想。
- **使用情境與功能測試：** 透過 LINE 實際操作系統，確認股票查詢、資訊呈現、監控提醒及自動通知等功能是否符合預期。
- **問題回報與修正協作：** 當系統出現功能異常、連線問題或執行錯誤時，提供錯誤截圖及問題描述，由 Antigravity 分析並修正。
- **系統功能迭代：** 依據實際使用結果，持續提出功能新增、操作流程改善及修改需求，並測試 AI 修改後的成果。
- **部署與運作問題回饋：** 在專案開發過程中，針對資料保存、雲端服務連線、相依套件及主機休眠等問題，透過操作結果與錯誤資訊協助 AI 進行修正。

### AI 協作部分（AI-Assisted Development）

使用 **Google Antigravity** 作為主要 AI 開發工具，協助完成：

- Python 程式撰寫與修改。
- LINE Messaging API、Groq AI 等服務整合。
- SQLite／Neon PostgreSQL 資料庫相關實作。
- Render 雲端部署與環境設定。
- 程式錯誤分析、技術問題排除及功能修正。

### 專案成果與學習收穫

透過本專案，累積了將實際需求轉化為應用程式功能的經驗，並了解 AI 輔助軟體開發的流程。

從功能構想、實際操作測試到問題回報與持續改善，體驗了完整應用系統的開發與迭代過程，也進一步認識 API 整合、資料庫、雲端部署與自動化服務等技術的實際應用。
---
*Developed with Human-AI Collaboration.*
