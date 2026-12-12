# 第二大腦總目錄

> 版本：v1.5.0（2026-12-12）｜本頁是第二大腦的入口，其他 AI 先讀這頁與 `SCHEMA.md`、`purpose.md`，再點進各檔案。
> 本 repo 的純 Markdown + git 是唯一知識真相；Notion「第二大腦知識庫」是索引鏡像，NotebookLM「第二大腦」是查詢鏡像，同步方向固定 GitHub → 鏡像，不反向回寫。內容授權 CC BY-SA 4.0（見 `LICENSE`）。

## 知識分類

分類用兩層：第一層是 PARA，第二層是主題。不要超過兩層，30 秒內要找得到。

| 資料夾 | PARA | 主題 | 說明 |
|---|---|---|---|
| `guides/` | Resources | 指導手冊 | 可以照著做的長篇手冊，例如 GitHub 協作手冊 |
| `guides/taigi-production/` | Resources | Taigi Production 台語文專業產品 | 台語文輸出規則、詞彙庫文字版、解析與校對報告 |
| `notes/second-brain/` | Resources | 第二大腦方法論 | 怎麼做第二大腦、PARA、Zettelkasten、查證規則 |
| `notes/ai-cli/` | Resources | 免費 AI-CLI 團隊 | FCC、CC-SWITCH、magpie、ECPA、herdr |
| `notes/ai-tools/` | Resources | AI 工具解析 | 單一工具的深入查證，例如 Desktop Commander + MCP |
| `notes/cross-machine/` | Resources | 跨機整合 | Tailscale、Herdr、Muse、ChatGPT、Antigravity 跨裝置 |
| `inbox/` | Inbox | 收件匣 | 新知識先放這裡，24 小時內分類，不要直接放進 notes |
| `archives/` | Archives | 檔案庫 | 被取代的舊版、已過時但值得留存的內容 |

未來新主題的放法：先問「這是方法、手冊、工具，還是跨機整合？」再放進對應資料夾；都不像就先放 `inbox/`，分類後再移走。不要為了分類而新開一個資料夾，超過兩層就太細了。

## 全部內容對照表

| # | 標題 | GitHub 路徑 | Notion | NotebookLM 來源 | 狀態 |
|---|---|---|---|---|---|
| 1 | 如何建立個人第二大腦知識庫 — 六家 AI 共識整理 | `notes/second-brain/how-to-build-second-brain.md` | 有 | 來源 2（修正版） | 全文已推（2026-12-09） |
| 2 | FCC 免費 AI-CLI 團隊整合 — 修正版埠號 | `notes/ai-cli/fcc-team-integration.md` | 有 | 來源 3 | 全文已推（2026-12-09） |
| 3 | herdr 多 Agent 編排 — 修正版（TUI 優先） | `notes/ai-cli/herdr-multi-agent.md` | 有 | 來源 4 | 全文已推（2026-12-09） |
| 4 | herdr 角色與自動派工 — 修正版 | `notes/ai-cli/herdr-roles-dispatch.md` | 有 | 來源 5 | 全文已推（2026-12-09） |
| 5 | Tailscale + Herdr + Muse + ChatGPT / Antigravity 跨機整合 — 五家 AI 交叉檢查修正版 | `notes/cross-machine/tailscale-herdr-muse-chatgpt-antigravity.md` | 有 | 來源 6 | 全文已推 |
| 6 | Desktop Commander + MCP 讓 Gemini 存取本機 | `notes/ai-tools/desktop-commander-mcp-gemini.md` | 無（研究報告） | 無 | 全文已推 |
| 7 | AI 與人協作 GitHub 指導手冊 | `guides/ai-github-handbook.md` | 有 | 來源 7 | 全文已推，三邊已同步（2026-12-09） |
| 8 | Taigi Production 台語文專業產品 | `guides/taigi-production/README.md` | 無 | 無 | 全文已推（2026-12-10） |
| 9 | SkillOps 三技能精簡對照表：skill-creator-advanced、skill-evolution、skill-optimizer | `notes/ai-tools/skillops-suite-comparison.md` | 無 | 無 | 全文已推，2026-12-11 補 skill-evolution 新版 2026.8.15 |
| 10 | MCP、Skill 與工具討論摘要：已完成、未完待續與萃取知識 | `notes/ai-tools/mcp-skill-tools-summary.md` | 無 | 無 | 全文已推（2026-12-12），26 領自訂 SKILL 另公開在 muse-custom-skills repo |

註：NotebookLM 來源 1 是最初的簡介（捕捉、整理、提煉、表達、PARA），沒有獨立的 Notion 頁面，本目錄不另立檔案，它的內容已併入第 1 項。

## 新知識加入流程

1. **收件匣**：新東西先放 `inbox/`，寫一句「這對我有什麼用」。
2. **AI 團隊交叉檢查**：值得的先問五家 AI，再由 Muse 對原文核對，列來源連結。
3. **寫入真相層**：GitHub 加一個 Markdown 檔（依 `SCHEMA.md` frontmatter 與 wikilinks 規範），再同步鏡像（Notion 加一筆、NotebookLM 加一個來源），標題一致；鏡像修改不回寫，進知識層須走查核與 PR。
4. **走 PR 流程**：GitHub 那邊不要直接推 main，開分支、開 PR、等 CI、合併，詳見 `QUEST.md`。
5. **版本**：加新主題是 v1.1.0、v1.2.0 這樣升 minor；只修錯字是 patch；大改結構才是 v2.0.0。

## 不放進來的東西

- 公司資料、公司內部文件、客戶資料，一律不放。
- `.env`、API Key、金鑰、密碼，一律不放。
- 沒有來源連結、沒有經過原文核對的 AI 回答，不放。
