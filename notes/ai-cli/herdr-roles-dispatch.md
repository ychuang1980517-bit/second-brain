# herdr 角色與自動派工 — 修正版（精華版）

> 狀態：精華摘要版，全文見 Notion，NotebookLM 來源 5。
> Notion：https://app.notion.com/p/4310788e64e581eda370c78a3cd82fa5?pvs=204
> NotebookLM「第二大腦」來源 5：「herdr 角色與自動派工 — 修正版（無內建角色，派工靠 lead 用 CLI）」
> PARA：Resources｜Status：已整理｜日期：2026-12-09

## 結論

herdr 本身無內建角色與自動派工。lead、orchestrator、coder、reviewer 只是使用者給窗格／Agent 取的名字。

派工要靠 lead Agent 用 herdr CLI（agent list／prompt／wait／read）去指揮其他窗格，需先裝 herdr skill 教 lead 怎麼用 CLI。

## 要記住的三點

- agent start 須先有窗格，integration 為選用，lead 須在 HERDR_ENV=1 下。
- `herdr agent start --kind` 會繞過 FCC 代理，須在窗格直接跑 `fcc-` 指令。
- Perplexity 質疑 `herdr integration install` 與 `npx skills add` 無官方出處是錯的，兩條指令都有官方出處。

## 官方來源

- https://herdr.dev/docs/integrations
- https://herdr.dev/tui/docs/0.9.4/agent-skill/
- https://raw.githubusercontent.com/herdrdev/herdr/refs/tags/v0.9.5/skills/herdr/SKILL.md
- https://herdr.dev/tui/docs/agent-automation/
