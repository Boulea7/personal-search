# Personal Search

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

「ノートの整理方法を相談したはず」といった記憶を手がかりに、ChatGPT のメッセージや Google の検索履歴を探せます。検索対象は一度に 1 種類で、結果はコサイン類似度順に並びます。ChatGPT ではメッセージを展開して前後のやり取りも読めます。履歴を更新するには最新のエクスポートを取り込みます。

## 手元の環境で ChatGPT の履歴を検索する

Go 1.23.3 以降、Bash、Make、`curl`、`jq` を用意し、Ollama を起動します。以下のコマンドはリポジトリのルートで実行します。標準構成では OpenAI の API キーは不要です。

```sh
ollama pull nomic-embed-text:latest
```

Apple の `container`（上段）か Docker Compose（下段）のどちらかで Qdrant を起動します。コンテナはポート 6333 と 6334 を公開するため、個人データを取り込む前に外部からのアクセスを制限してください。

```sh
container system start
make qdrant-up
```

```sh
QDRANT_RUNTIME=docker make qdrant-up
```

初回の `doctor` で `chatgpt_messages` が見つからなくても問題ありません。パスには `conversations.json` を含む ZIP ファイルか、JSON ファイル自体を指定します。

```sh
./chatgpt-conversation-search doctor
./chatgpt-conversation-search ingest /path/chatgpt-export.zip
./chatgpt-conversation-search status
./chatgpt-conversation-search server
```

作業ディレクトリの `ingest_report.json` と `status` の件数を確認します。サーバーを起動したまま <http://127.0.0.1:18080/> を開くか、別の端末から検索します。

```sh
./chatgpt-conversation-search search --author assistant --limit 5 "filing system"
./chatgpt-conversation-search search --from 2025-01-01 --to 2025-12-31 \
  --format yaml "notes organization"
```

標準の出力形式は JSON です。`--thread_id` で会話を絞り込み、`--server` で接続先を指定できます。どちらの履歴でも日付は UTC 基準で、開始日と終了日を含みます。

## Google Search

`Takeout/My Activity/Search/MyActivity.html` を含む Takeout の ZIP、単独の HTML、または[所定の形式の JSON](docs/google-search.md) を使います。`--dry-run` は各サービスに接続せずファイルを検証します。まず 20 件だけ取り込むには 2 行目に `--max_docs 20` を追加します。

```sh
go run ./cmd/ingest_google_search --archive /path/takeout.zip --dry-run
go run ./cmd/ingest_google_search --archive /path/takeout.zip
curl -fsS 'http://127.0.0.1:18080/status?source=google_search'
go run ./cmd/search_google_search --server http://127.0.0.1:18080 \
  --query "tools for organizing notes"
```

ZIP からアカウントを判別できない場合や HTML 単体の場合は、`--account` でアカウントごとに固定の識別子を指定します。画面で **Google Search** を選ぶと、アカウントや元の URL、データの出所を確認できます。[エクスポート形式](docs/google-takeout-shapes.md)

## HTTP API · MCP

`GET /health` で Qdrant への接続を確認できます。`GET /status` は既定で ChatGPT の件数を返します。`GET /thread?thread_id=...` は時系列順のメッセージを最大 5,000 件返し、続きが省略されたかどうかも示します。

```sh
curl -fsS http://127.0.0.1:18080/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"organizing notes","filters":{"source":["chatgpt"],"author":"assistant"},"limit":5}'
```

`results` には ID、スコア、本文、日時、ソース、メタデータが入ります。Google の履歴を検索する場合は `filters.source` を `["google_search"]` に変更し、`author` を外します。MCP クライアントから次の stdio サーバーをリポジトリのルートで起動します。

```sh
go run ./cmd/mcp_search --server http://127.0.0.1:18080
```

`search_documents` は `query`、`source`（既定の `chatgpt` または `google_search`）、`limit`、`from`、`to` を受け取ります。`author` と `thread_id` は ChatGPT 専用です。[API のデプロイ手順](docs/api-deployment.md)に従って `PERSONAL_SEARCH_API_TOKEN` を設定し、Qdrant と Ollama への外部アクセスを制限してください。

## 設定と制限

スクリプトはローカルの Ollama と Qdrant（`http://localhost:6333`）を使います。`go run ./cmd/server` を直接実行した場合の既定値はポート 8080、コレクション `personal_docs`、プロバイダー OpenAI です。OpenAI には `OPENAI_API_KEY` と正の `--dim` が必要で、本文と検索文が外部に送信されます。Google は専用の `google_search` 内の全件についてモデルの互換性を確認するため、件数に応じて時間がかかります。

同じレコードは再取り込みで更新され、新しいファイルに含まれないレコードも残ります。モデルを変えるときは別のコレクションに取り込み直してください。ChatGPT はメッセージ単位で索引を作り、システムメッセージ、空の本文、日時が無効なものを除きます。長文の場合、Ollama は先頭 1,500 文字と末尾 500 文字を使い、Qdrant は正規化済みの全文を保持します。検索はベクトル検索のみです。

`go test ./...` でテストできます。必要なサービスが使えないと一部のテストはスキップされます。[開発ガイド](CONTRIBUTING.md) · [解析仕様](docs/chatgpt_export_source.md) · [設定一覧](README.md) · [ドキュメント一覧](docs/README.md)
