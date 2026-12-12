# 決策日誌（log.md）

只記重大決策，低頻人工寫。操作紀錄見 `logs/YYYY-MM.md`，正式結構與版本變更見 `CHANGELOG.md`。只追加不改舊筆；寫錯追加更正並連回原筆。

## [2026-12-12] decision | 長久架構定案（v1.5.0）

- 純 Markdown + git 為唯一知識真相；Notion 為索引鏡像、NotebookLM 為查詢鏡像，同步單向 GitHub → 鏡像，不反向回寫。
- 資料夾不搬（guides/、notes/ 兩層 PARA 保留），知識類型 type 放 frontmatter；加 aliases（只收有來源書寫變體）；舊頁現在分批補 frontmatter/wikilinks（價值優先＋lint），不等九月。
- frontmatter 規範見 SCHEMA.md：reviewed 非布林、stale_after 只給快變事實、lang 用 BCP 47、不加 confidence。
- 內容授權 CC BY-SA 4.0（第三方引用內容依其原授權，見 LICENSE）。
- 12 份主筆記寫入 33 條 wikilinks（gbrain 圖譜實測 33 條全數擷取）。
- 依據：長久架構研究（29+1 專案分級）與 AI 團隊 Consult 諮詢，YEN 2026-12-12 拍板。
