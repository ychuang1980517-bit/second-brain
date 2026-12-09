# FCC 免費 AI-CLI 團隊整合 — 修正版埠號（精華版）

> 狀態：精華摘要版，全文見 Notion，NotebookLM 來源 3。
> Notion：https://app.notion.com/p/4300788e64e581c99defe7814a9a84dd?pvs=204
> NotebookLM「第二大腦」來源 3：「FCC 免費 AI-CLI 團隊整合 — 修正版埠號」
> PARA：Resources｜Status：已整理｜日期：2026-12-08

## 結論

- FCC 當唯一入口。
- ECPA 或 magpie 擇一當上游池，不要兩個都開。
- CC-SWITCH 只做切換備援。

## 驗證過的埠號（不要用錯的）

| 工具 | 正確埠號 |
|---|---|
| FCC | 8082（http://127.0.0.1:8082/v1） |
| EasyCLIProxyAPI（ECPA） | 8317 |
| magpie | 3425 |
| CC-SWITCH 路由模式 | 15721 |

錯誤說法：magpie 8787、CC-SWITCH 11434 是錯的，11434 其實是 Ollama 預設埠。

## 做法

- CC-SWITCH 留直接模式（只改設定檔、不代理），不要開路由模式，以免與 FCC 打架。
- FCC 官方 repo 說法五家不一致，PyPI 掛 Alishahryar1 版；本機裝哪個 fork，以安裝腳本來源為準。
- 已安裝驗證的指令：fcc-server、fcc-claude、fcc-codex、fcc-pi、fcc-cline、fcc-hermes、fcc-grok、fcc-muse、fcc-aider、fcc-agy；另裝 CC-SWITCH、magpie、EasyCLIProxyAPI 三套。
