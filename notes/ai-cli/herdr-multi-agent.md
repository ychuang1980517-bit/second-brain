# herdr 多 Agent 編排 — 修正版（TUI 優先）（精華版）

> 狀態：精華摘要版，全文見 Notion，NotebookLM 來源 4。
> Notion：https://app.notion.com/p/4300788e64e5817fb250c33ac1500d78?pvs=204
> NotebookLM「第二大腦」來源 4：「herdr 多 Agent 編排 — 修正版（TUI 優先）」
> PARA：Resources｜Status：已整理｜日期：2026-12-08

## 結論

- herdr TUI 與桌面版不是都跑在 herdr-core 上，只有桌面版使用 herdr-core，TUI 有自己的伺服器，兩軌不共用 Agent。
- 建議先裝 TUI v0.9.5。

## 9 個 fcc- CLI 的 TUI 支援（2026-12-09 對官方文件核對）

- 支援表內有：Claude、Codex、Pi、Hermes、Grok、Agy，共 6 個。
- Cline：有偵測到，但測試比較少。
- Muse：不在支援表，但在 CLI 文件的 kind 清單內，可開可偵測、無原生 session 還原整合，須實測。
- Aider：支援表與 kind 清單都沒有，是唯一零支援，只能當一般終端機跑、無狀態顯示。

不支援的 agent 仍可正常跑，只是無豐富狀態。

## 版本（2026-12-09）

- herdr TUI v0.9.5、桌面版 0.1.21、herdr-core 0.1.23。
