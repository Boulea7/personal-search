# Personal Search

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

用自己的话找回 ChatGPT 对话或 Google 搜索记录。比如只记得聊过怎么整理笔记，可以搜“笔记归档”，再展开命中的消息读上下文。每次只查一个来源，按余弦相似度排序。数据来自导出文件，更新时需重新导入。

## 在本机搜索 ChatGPT 消息

准备 Go 1.23.3 或更高版本、Bash、Make、`curl`、`jq` 和正在运行的 Ollama。以下命令都在仓库根目录执行。默认模型无需 OpenAI 密钥。

```sh
ollama pull nomic-embed-text:latest
```

用 Apple `container`（第一段）或 Docker Compose（第二段）启动 Qdrant，二选一。容器会发布 6333 和 6334 端口，导入私人数据前请限制外部访问。

```sh
container system start
make qdrant-up
```

```sh
QDRANT_RUNTIME=docker make qdrant-up
```

首次运行 `doctor` 时，`chatgpt_messages` 集合尚不存在是正常的。把路径换成包含 `conversations.json` 的导出 ZIP，也可以直接传入该 JSON 文件。

```sh
./chatgpt-conversation-search doctor
./chatgpt-conversation-search ingest /path/chatgpt-export.zip
./chatgpt-conversation-search status
./chatgpt-conversation-search server
```

检查当前目录的 `ingest_report.json` 和 `status` 显示的记录数。保持服务运行，打开 <http://127.0.0.1:18080/>，或在另一个终端搜索。

```sh
./chatgpt-conversation-search search --author assistant --limit 5 "filing system"
./chatgpt-conversation-search search --from 2025-01-01 --to 2025-12-31 \
  --format yaml "notes organization"
```

默认输出 JSON。用 `--thread_id` 限定对话，`--server` 指定服务地址。两个来源的日期筛选都按 UTC 计算，包含首尾两天。

## Google Search

支持包含 `Takeout/My Activity/Search/MyActivity.html` 的 Takeout ZIP、单独的 HTML 或[符合约定的 JSON](docs/google-search.md)。`--dry-run` 只校验文件，不访问服务。第二条命令可加 `--max_docs 20` 先试导 20 条。

```sh
go run ./cmd/ingest_google_search --archive /path/takeout.zip --dry-run
go run ./cmd/ingest_google_search --archive /path/takeout.zip
curl -fsS 'http://127.0.0.1:18080/status?source=google_search'
go run ./cmd/search_google_search --server http://127.0.0.1:18080 \
  --query "tools for organizing notes"
```

ZIP 无法推断账号或单独导入 HTML 时，用 `--account` 给每个账号指定固定标识。网页切换到 **Google Search** 可查看账号、原始网址和来源信息。[导出格式说明](docs/google-takeout-shapes.md)

## HTTP API · MCP

`GET /health` 检查 Qdrant，`GET /status` 默认返回 ChatGPT 记录数。`GET /thread?thread_id=...` 按时间返回最多 5,000 条消息，并标明是否截断。

```sh
curl -fsS http://127.0.0.1:18080/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"organizing notes","filters":{"source":["chatgpt"],"author":"assistant"},"limit":5}'
```

`results` 包含 ID、分数、正文、时间、来源和元数据。查 Google 时把 `filters.source` 改成 `["google_search"]` 并移除 `author`。让 MCP 客户端在仓库根目录启动以下 stdio 服务。

```sh
go run ./cmd/mcp_search --server http://127.0.0.1:18080
```

工具 `search_documents` 接收 `query`、`source`（默认 `chatgpt`，也可选 `google_search`）、`limit`、`from` 和 `to`。仅 ChatGPT 支持 `author` 和 `thread_id`。部署时参阅 [API 指南](docs/api-deployment.md)，设置 `PERSONAL_SEARCH_API_TOKEN` 并限制 Qdrant 和 Ollama 的访问范围。

## 配置与索引限制

脚本默认用本机 Ollama 和 Qdrant（`http://localhost:6333`）。直接运行 `go run ./cmd/server` 时，默认端口为 8080，集合为 `personal_docs`，默认使用 OpenAI，需要 `OPENAI_API_KEY` 和正数 `--dim`，会把文本和查询发送到 OpenAI。Google 使用独立的 `google_search` 集合，逐条检查模型兼容性，数据量越大检查越慢。

同一条记录重复导入会覆盖更新，新导出中缺失的记录仍保留。更换模型时请新建集合重新导入。ChatGPT 按消息索引，跳过系统消息、空内容和时间无效的记录。Ollama 处理长文本时取前 1,500 和后 500 个字符，Qdrant 保留规范化后的全文。当前仅支持向量搜索。

运行 `go test ./...`，留意依赖外部服务的测试可能跳过。详见[贡献指南](CONTRIBUTING.md)、[解析规则](docs/chatgpt_export_source.md)、[完整配置](README.md)和[文档索引](docs/README.md)。
