# YouTube 重點摘要（Ollama 本地模型版）

本 n8n workflow 可透過 Webhook（支援一般 HTTP POST 請求或 LINE Bot Webhook）接收 YouTube 影片網址或 Video ID，自動擷取字幕（無官方字幕時自動切換至本機音訊轉錄微服務），透過本地 **Ollama** 模型平行產出**台灣繁體中文結構化重點摘要**與**整理後的完整逐字稿**，自動上傳轉換為 **Google Doc**，最後回傳結果至 Webhook 與 LINE。

- Workflow 檔案：[`youtube-summary-workflow.json`](./youtube-summary-workflow.json)（已完成去識別化）

---

## 一、Workflow 運作流程

1. **`Webhook`**：接收 `POST` 請求（支援直接傳入 `youtubeUrl` / `url` / `text` / `videoId`，或直接接收 LINE Messaging API Webhook 事件）。
2. **`Extract Video ID1`**：解析 11 碼 YouTube `videoId`（支援標準網址、短網址 `youtu.be`、`shorts`、`embed` 與純 ID），並擷取 LINE 的 `replyToken` 與 `lineUserId`。
3. **`Fetch YouTube Transcript1`**：
   - 透過 YouTube Innertube API 擷取影片 Metadata（標題、頻道、片長、上架日期）與官方字幕（語言優先順序：`zh-TW` → `zh-Hant` → `zh-Hans` → `zh` → `en` → `ja` → `ko`）。
   - 同時產出純文字逐字稿與每 15 秒分段的附時間戳逐字稿。
   - **自動備援**：若影片無可用字幕或抓取失敗，會自動呼叫本機音訊轉錄微服務（`POST http://host.docker.internal:8765/transcribe`）。
4. **平行 AI 處理（Ollama）**：
   - **`Summarize & Analyze Transcript1`**（接 `Ollama Chat Model`）：產出主題段落分析表格與結構化重點摘要（定義與背景、主要特徵、實作細節、優缺點）。
   - **`Polish Transcript`**（接 `Ollama Chat Model1`）：為原始逐字稿補上全形標點、清除口語贅字並加上層級標題，不刪減實質內容（若失敗會啟用內建智慧分段備援）。
5. **`Merge` → `Format Response1`**：合併兩個 LLM 結果與影片資訊，組裝 Markdown 內容及 Google Drive API `multipart/related` 上傳格式，並依 LINE 訊息字數上限自動切分。
6. **`Create Google Doc` → `Attach Google Doc Link`**：透過 Google Drive API v3 建立 Google 文件並取得連結，將連結置頂加入回覆訊息。
7. **`Respond to Webhook1` / `Has LINE ReplyToken?1` → `Send LINE Reply1`**：回傳完整 JSON 給 Webhook 呼叫端；若帶有 `replyToken` 則同步透過 LINE Reply API 傳送摘要與文件連結。

---

## 二、硬體需求建議

### 1. Ollama 推論主機（核心需求）
本 workflow 預設使用 **`qwen3.8-32k:latest`**（32K Context Window），且會**同時平行發送 2 個 LLM 請求**（摘要 + 逐字稿潤飾）：

| 項目 | 建議規格 | 說明 |
|---|---|---|
| **GPU VRAM / 統一記憶體** | **24 GB 以上**（最低 16 GB） | 32K Context Window 的 KV Cache 記憶體佔用較高；若使用 14B～32B 量化模型或開啟平行推論，建議 24 GB VRAM 或 Apple Silicon 32 GB+ 統一記憶體。若硬體較小，可改用 7B/8B 模型。 |
| **系統記憶體（RAM）** | **32 GB 以上** | 確保模型載入與長文本處理穩定不 OOM。 |
| **儲存空間** | **預留 20 GB 以上** | 供 Ollama 模型檔案與（選用）Whisper 模型／暫存音訊使用。 |
| **網路環境** | 區網穩定連線（1 Gbps） | n8n 主機與 Ollama 主機間需可直連 `11434` 埠。 |

### 2. 本機音訊轉錄微服務（選用，無字幕備援用）
- 若使用原設計的 **`mlx-whisper`**：需 **Apple Silicon（M1 / M2 / M3 / M4）Mac**，建議記憶體 16 GB 以上。
- 若部署於 **Windows / Linux + NVIDIA GPU**：可改用 `faster-whisper`（CUDA）實作相同 API 介面。

---

## 三、預先安裝的軟體、服務與函式庫

### 1. n8n 環境
- **n8n**：建議 `1.70+` 以上版本（需支援 `@n8n/n8n-nodes-langchain` AI 節點與 Code 節點內建 `this.helpers.httpRequest`）。
- **Code 節點依賴**：皆使用標準 JavaScript / Node.js 內建語法與 `Intl.DateTimeFormat`（`Asia/Taipei` 時區），**不需額外安裝 npm 套件**。

### 2. Ollama 服務與模型
- 安裝 [Ollama](https://ollama.com/)。
- 若 n8n 與 Ollama 不在同一台主機，請設定環境變數開放區網連線：
  ```bash
  OLLAMA_HOST=0.0.0.0:11434
  ```
- 預先下載或建立 32K Context 模型（預設名稱為 `qwen3.8-32k:latest`，或於 n8n 節點中改選其他已安裝模型）：
  ```bash
  ollama list
  # 若需自行設定 32K context，可使用 Modelfile 設定 PARAMETER num_ctx 32768
  ```

### 3. （選用）本機音訊轉錄微服務（Port `8765`）
僅在「影片沒有官方字幕」時觸發。若需啟用備援，請於宿主機預先安裝以下工具與 Python 套件：
- **系統工具**：
  - `ffmpeg`（音訊解碼與轉檔必備）
  - Python `3.10+`
- **Python 套件**：
  ```bash
  pip install yt-dlp mlx-whisper fastapi uvicorn
  # 若為非 Apple Silicon 環境，請將 mlx-whisper 替換為 faster-whisper
  ```
- **API 介面規範**：
  - Endpoint：`POST http://host.docker.internal:8765/transcribe`（逾時設定為 `300000` ms / 5 分鐘）
  - Request JSON：`{ "url": "<youtubeUrl>", "videoId": "<videoId>" }`
  - Response JSON 需包含：`plain_transcript`（必填），以及選填欄位 `timestamped_transcript`、`title`、`channel`、`upload_date`、`duration`、`language`。
- **Docker 網路設定（Linux 宿主機特別注意）**：
  - 若 n8n 執行於 Linux Docker，需在 `docker-compose.yml` 加入以下設定才能解析 `host.docker.internal`：
    ```yaml
    extra_hosts:
      - "host.docker.internal:host-gateway"
    ```

---

## 四、匯入後的必要設定（去識別化項目還原）

本備份檔已移除所有敏感資訊，匯入 n8n 後請依序補回下列設定：

1. **Webhook 節點（`Webhook`）**
   - 將 `Path` 由 `your-webhook-path` 修改為你自訂的路徑（儲存後 n8n 會自動產生新的 `webhookId`）。
2. **Google Drive 目標資料夾 ID（`Format Response1` 節點）**
   - 在程式碼中找到 `parents: ['YOUR_GOOGLE_DRIVE_FOLDER_ID']`，將 `YOUR_GOOGLE_DRIVE_FOLDER_ID` 替換為你的 Google Drive 資料夾 ID（資料夾網址 `/folders/` 後方的字串）。
3. **憑證（Credentials）重新綁定**
   - **`Ollama Chat Model` & `Ollama Chat Model1`**：建立或選擇 `Ollama API` 憑證，Base URL 填入 `http://<你的Ollama主機IP>:11434`。
   - **`Create Google Doc`**：建立或選擇 `Google Drive OAuth2 API` 憑證。
   - **`Send LINE Reply1`**：建立或選擇 `Header Auth` 憑證：
     - Name：`Authorization`
     - Value：`Bearer <你的 LINE Channel Access Token>`
4. **啟用／發佈 Workflow**
   - 匯入後預設為停用狀態（`active: false`），測試完成後再開啟並發佈。

---

## 五、使用注意事項與常見問題

1. **LINE `replyToken` 逾時限制（非常重要）**
   - LINE 官方的 `replyToken` 有效期限極短（通常需在數十秒內回覆，最長約 1 分鐘）。
   - 當影片較長、本地 Ollama 推論時間較久，或觸發本機 Whisper 語音轉錄時，**`Send LINE Reply1` 可能會因 `replyToken` 過期而失敗**。
   - **解法**：若常處理長影片，建議將 `Send LINE Reply1` 改為呼叫 LINE **Push Message API**（`https://api.line.me/v2/bot/message/push`），並使用 `Extract Video ID1` 已擷取的 `lineUserId` 作為 `to` 欄位。
2. **LINE 訊息數量與字數限制**
   - 單次 LINE 回覆最多 5 則訊息、每則上限 5,000 字元。`Format Response1` 已自動將摘要與逐字稿切分並安全截斷於 4,800 字元內；超長逐字稿會在第 5 則尾端提示截斷，完整內容請透過置頂的 **Google Doc 連結** 檢視。
3. **Ollama 平行處理與超時**
   - 兩個 LLM 節點會同時向 Ollama 發出請求，若 GPU 記憶體不足或未設定 `OLLAMA_NUM_PARALLEL`，第二個請求會排隊等待。節點已啟用 `retryOnFail`（間隔 3 秒），但長影片仍建議留意 Ollama 回應時間與 Context 長度（至少 32K）。
4. **Google Cloud OAuth2 權限**
   - 請確認 Google Cloud Console 專案已啟用 **Google Drive API**，且 OAuth 授權帳號對目標資料夾具備**編輯／寫入權限**；否則 `Create Google Doc` 會回傳 `403` 或 `404`。
5. **YouTube 字幕抓取限制**
   - `Fetch YouTube Transcript1` 透過模擬 Android Client 呼叫 YouTube Innertube API 抓取字幕；若遇到 YouTube 調整介面、影片需登入驗證或伺服器 IP 被限流，將自動切換至本機轉錄微服務。若你未架設 Port `8765` 轉錄服務，無字幕影片將會回傳錯誤。
