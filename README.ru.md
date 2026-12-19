# Personal Search

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

Если помните, что обсуждали, как упорядочить заметки, попробуйте запрос «организация заметок». Personal Search ищет по смыслу в переписке с ChatGPT или истории поиска Google. За один запрос можно выбрать один источник. Результаты упорядочены по косинусному сходству. В браузере можно развернуть сообщение ChatGPT и прочитать переписку. Для обновления индекса импортируйте свежую выгрузку.

## Локальный поиск по переписке с ChatGPT

Понадобятся Go 1.23.3 или новее, Bash, Make, `curl`, `jq` и запущенный сервис Ollama. Выполняйте команды из корня репозитория. В стандартной конфигурации ключ OpenAI не нужен.

```sh
ollama pull nomic-embed-text:latest
```

Запустите Qdrant с помощью `container` от Apple (первый блок) или Docker Compose (второй блок). Контейнер публикует порты 6333 и 6334. Ограничьте доступ к ним извне до импорта личных данных.

```sh
container system start
make qdrant-up
```

```sh
QDRANT_RUNTIME=docker make qdrant-up
```

До первого импорта `doctor` может сообщить об отсутствии коллекции `chatgpt_messages`. Это нормально. Укажите путь к ZIP-архиву с `conversations.json` или к самому файлу JSON.

```sh
./chatgpt-conversation-search doctor
./chatgpt-conversation-search ingest /path/chatgpt-export.zip
./chatgpt-conversation-search status
./chatgpt-conversation-search server
```

Проверьте отчёт `ingest_report.json` в текущем каталоге и число записей в выводе `status`. Оставьте сервер запущенным и откройте <http://127.0.0.1:18080/> или выполните запрос в другом терминале.

```sh
./chatgpt-conversation-search search --author assistant --limit 5 "filing system"
./chatgpt-conversation-search search --from 2025-01-01 --to 2025-12-31 \
  --format yaml "notes organization"
```

По умолчанию клиент выводит JSON. Флаг `--thread_id` ограничивает поиск одной беседой, а `--server` задаёт адрес сервера. Для обоих источников даты считаются по UTC, обе границы включены.

## Google Search

Подойдёт ZIP из Google Takeout с файлом `Takeout/My Activity/Search/MyActivity.html`, отдельный HTML или [JSON установленного формата](docs/google-search.md). Флаг `--dry-run` проверяет архив без обращения к сервисам. Добавьте `--max_docs 20` ко второй команде, чтобы сначала загрузить 20 записей.

```sh
go run ./cmd/ingest_google_search --archive /path/takeout.zip --dry-run
go run ./cmd/ingest_google_search --archive /path/takeout.zip
curl -fsS 'http://127.0.0.1:18080/status?source=google_search'
go run ./cmd/search_google_search --server http://127.0.0.1:18080 \
  --query "tools for organizing notes"
```

Если аккаунт нельзя определить по ZIP или вы импортируете HTML отдельно, укажите постоянный идентификатор аккаунта через `--account`. Выберите **Google Search** в браузере, чтобы увидеть аккаунт, исходную ссылку и сведения о происхождении записи. [Форматы выгрузки](docs/google-takeout-shapes.md)

## HTTP API · MCP

`GET /health` проверяет доступность Qdrant. `GET /status` по умолчанию возвращает число сообщений ChatGPT. `GET /thread?thread_id=...` выдаёт до 5 000 сообщений в хронологическом порядке и указывает, был ли ответ сокращён.

```sh
curl -fsS http://127.0.0.1:18080/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"organizing notes","filters":{"source":["chatgpt"],"author":"assistant"},"limit":5}'
```

Каждый элемент массива `results` содержит идентификатор, оценку сходства, текст, время, источник и метаданные. Для Google задайте `filters.source` равным `["google_search"]` и уберите `author`. Настройте MCP-клиент на запуск stdio-сервера из корня репозитория.

```sh
go run ./cmd/mcp_search --server http://127.0.0.1:18080
```

Инструмент `search_documents` принимает `query`, `source` (`chatgpt` по умолчанию или `google_search`), `limit`, `from` и `to`. Параметры `author` и `thread_id` доступны только для ChatGPT. При [развёртывании API](docs/api-deployment.md) задайте `PERSONAL_SEARCH_API_TOKEN` и ограничьте внешний доступ к Qdrant и Ollama.

## Настройки и ограничения

Скрипт использует локальные Ollama и Qdrant (`http://localhost:6333`). При прямом запуске `go run ./cmd/server` по умолчанию используются порт 8080, коллекция `personal_docs` и OpenAI. Для OpenAI нужны `OPENAI_API_KEY` и положительное значение `--dim`. Тексты и запросы передаются в OpenAI. Для Google каждая запись отдельной коллекции `google_search` проверяется на совместимость с моделью. Время проверки растёт с размером коллекции.

Повторный импорт обновляет совпавшие записи и сохраняет те, которых нет в новой выгрузке. При смене модели импортируйте данные в новую коллекцию. Сообщения ChatGPT индексируются отдельно. Системные и пустые сообщения, а также записи без корректного времени пропускаются. Для длинных текстов Ollama использует первые 1 500 и последние 500 символов. Qdrant хранит нормализованный текст целиком. Доступен только векторный поиск.

Запустите `go test ./...`. Некоторые тесты пропускаются, если нужные сервисы недоступны. [Руководство для разработчиков](CONTRIBUTING.md) · [Правила разбора](docs/chatgpt_export_source.md) · [Все настройки](README.md) · [Документация](docs/README.md)
