# Docs Index

Read in this order:

1. [README.md](../README.md)
   Operator entrypoint. Fastest path.
2. [chatgpt_search_mvp.md](chatgpt_search_mvp.md)
   Actual current ChatGPT workflow.
3. [chatgpt_export_source.md](chatgpt_export_source.md)
   Canonical source/adapter behavior.
4. [ChatGPT.md](ChatGPT.md)
   Higher-level adapter + search contract.
5. [chatgpt_search_mvp_test_plan.md](chatgpt_search_mvp_test_plan.md)
   Coverage and acceptance bar.

6. [google-search.md](google-search.md)
   Google archive ingestion, UI/MCP source selection, compatibility checks and live verification limits.

7. [google-takeout-shapes.md](google-takeout-shapes.md)
   Primary-source export fields/formats; Takeout envelope and HTML limitations.

8. [API deployment](api-deployment.md)
9. [Contributing](../CONTRIBUTING.md)

Reference/archival:
- [PRD.md](PRD.md)
- [implementation.md](implementation.md)
- [chatgpt_conversations_json_format.md](chatgpt_conversations_json_format.md)

Current authority:
- operator workflow: `README.md` + `docs/chatgpt_search_mvp.md`
- source parsing behavior: `docs/chatgpt_export_source.md`
- live implementation: `cmd/`, `internal/`, tests
