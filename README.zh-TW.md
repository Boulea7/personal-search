# Personal Search

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

只記得曾經聊過怎麼整理筆記？試著搜尋「筆記歸檔」，再展開符合的 ChatGPT 訊息，按時間順序閱讀整段對話。也可以切換到 Google 搜尋紀錄。每次只查一個來源，依餘弦相似度排序。若要更新索引，請重新匯入最新的匯出檔。

## 在本機搜尋 ChatGPT 訊息

請準備 Go 1.23.3 以上版本、Bash、Make、`curl`、`jq`，並啟動 Ollama。以下指令都在專案根目錄執行。預設模型無須 OpenAI 金鑰。

```sh
ollama pull nomic-embed-text:latest
```

請用 Apple `container`（第一組指令）或 Docker Compose（第二組指令）啟動 Qdrant。容器會對外開放連接埠 6333 和 6334，匯入私人資料前請先限制外部存取。

```sh
container system start
make qdrant-up
```

```sh
QDRANT_RUNTIME=docker make qdrant-up
```

首次執行 `doctor` 時，尚未建立 `chatgpt_messages` 集合屬正常情況。請換成含有 `conversations.json` 的匯出 ZIP 檔路徑，也可直接指定該 JSON 檔。

```sh
./chatgpt-conversation-search doctor
./chatgpt-conversation-search ingest /path/chatgpt-export.zip
./chatgpt-conversation-search status
./chatgpt-conversation-search server
```

核對目前目錄下的 `ingest_report.json` 和 `status` 顯示的筆數。讓伺服器繼續執行，開啟 <http://127.0.0.1:18080/>，或在另一個終端機搜尋。

```sh
./chatgpt-conversation-search search --author assistant --limit 5 "filing system"
./chatgpt-conversation-search search --from 2025-01-01 --to 2025-12-31 \
  --format yaml "notes organization"
```

預設輸出 JSON。用 `--thread_id` 限定對話，`--server` 指定伺服器網址。兩種來源的日期範圍都以 UTC 為準，含起訖當日。

## Google Search

可匯入含有 `Takeout/My Activity/Search/MyActivity.html` 的 Takeout ZIP 檔、單一 HTML 檔或[符合規格的 JSON](docs/google-search.md)。`--dry-run` 只檢查檔案，不連線到服務。第二行可加上 `--max_docs 20` 先匯入 20 筆。

```sh
go run ./cmd/ingest_google_search --archive /path/takeout.zip --dry-run
go run ./cmd/ingest_google_search --archive /path/takeout.zip
curl -fsS 'http://127.0.0.1:18080/status?source=google_search'
go run ./cmd/search_google_search --server http://127.0.0.1:18080 \
  --query "tools for organizing notes"
```

若無法從 ZIP 辨識帳號，或要單獨匯入 HTML，請用 `--account` 為各帳號指定固定識別碼。在網頁切換到 **Google Search** 即可查看帳號、原始網址和資料來源。[匯出格式](docs/google-takeout-shapes.md)

## HTTP API · MCP

`GET /health` 檢查 Qdrant 是否可用，`GET /status` 預設回傳 ChatGPT 訊息筆數。`GET /thread?thread_id=...` 依時間順序回傳最多 5,000 則訊息，並標示是否截斷。

```sh
curl -fsS http://127.0.0.1:18080/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"organizing notes","filters":{"source":["chatgpt"],"author":"assistant"},"limit":5}'
```

`results` 包含識別碼、分數、文字、時間、來源和中繼資料。查 Google 時請將 `filters.source` 改為 `["google_search"]` 並移除 `author`。請讓 MCP 用戶端從專案根目錄啟動以下 stdio 服務。

```sh
go run ./cmd/mcp_search --server http://127.0.0.1:18080
```

工具 `search_documents` 接受 `query`、`source`（預設 `chatgpt`，另可選 `google_search`）、`limit`、`from` 和 `to`。只有 ChatGPT 支援 `author` 和 `thread_id`。部署時請參閱 [API 指南](docs/api-deployment.md)，設定 `PERSONAL_SEARCH_API_TOKEN` 並限制外部存取 Qdrant 和 Ollama。

## 設定與索引限制

指令稿預設使用本機的 Ollama 和 Qdrant（`http://localhost:6333`）。直接執行 `go run ./cmd/server` 時，預設使用連接埠 8080、集合 `personal_docs` 和 OpenAI，需設定 `OPENAI_API_KEY` 及正數 `--dim`，文字和查詢會送至 OpenAI。Google 使用獨立的 `google_search` 集合，逐筆檢查模型相容性，資料越多就越費時。

重複匯入會更新相同紀錄，並保留新檔中缺少的紀錄。更換模型時請另建集合重新匯入。ChatGPT 逐則建立索引，略過系統訊息、空白內容和時間無效的紀錄。處理長文時 Ollama 取開頭 1,500 和結尾 500 個字元，Qdrant 保留正規化後的全文。目前僅支援向量搜尋。

執行 `go test ./...` 時，依賴外部服務的測試可能會略過。詳見[貢獻指南](CONTRIBUTING.md)、[解析規則](docs/chatgpt_export_source.md)、[完整設定](README.md)和[文件索引](docs/README.md)。
