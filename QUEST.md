# second-brain 冒險任務：把 GitHub 指導手冊玩通關

> 這是 YEN 的 GitHub 實作闖關計畫，像 RPG 一樣一關一關打。
> 每一關都對照 `guides/ai-github-handbook.md` 的章節，驗收標準寫在關卡裡，通過才算破關。
> 規則：AI 開 PR，人合併 PR；壞掉先 revert，不要 force push 到 main；secret 絕對不進 repo。
> 版本：v1.0.0（2026-12-09）｜下一關從 Level 1 開始，Level 0 已破關。

## 通關地圖

| 關卡 | 名稱 | 對照手冊 | 核心技能 | 獎勵 |
|---|---|---|---|---|
| Level 0 | 新手村：開村 | §2.1 | 建 repo、README、公開設定 | 村子建成 |
| Level 1 | 第一把劍：分支與 Commit | §2.2、§1.2、§1.6 | GitHub Flow、分支、commit、push | 學會不直接改 main |
| Level 2 | 任務布告欄：Issue | §2.4 | 開 issue、label、milestone、連結 PR | 任務有編號可追蹤 |
| Level 3 | 組隊出發：Pull Request | §2.3、§3.3 | 開 PR、PR 範本、draft、squash merge | 第一個合併的 PR |
| Level 4 | 審查之眼：Code Review | §2.3、§3.2 | 審 PR、留言、Copilot review、revert | 看得出 AI 沒看懂的地方 |
| Level 5 | 守門人：CI | §2.5、§1.4、§1.7 | Actions workflow、Lint/Test/Build | CI 全綠才能合併 |
| Level 6 | 結界：分支保護與 Rulesets | §2.3、§2.8 | 保護 main、required checks、禁止 force push | main 永遠可部署 |
| Level 7 | 寶物守護：安全 | §2.8、§3.5 | 2FA、Secret Scanning、Push Protection、Dependabot | secret 不外洩 |
| Level 8 | 雲端工坊：Codespaces | §2.6、§1.8、§1.9 | Codespace、devcontainer.json、Prebuild | 換電腦也能馬上開發 |
| Level 9 | 刻碑：Release 與版本 | §2.9 | Tag、Release、Changelog、語意化版本 | v1.0.0 正式發布 |
| Level 10 | 魔王：CI/CD 自動化 | §2.5、§1.7、§3.3 | schedule、部署、Playwright、LLM as a Judge、自動合併 | 軟體工廠雛形 |
| Bonus | 出村歷練：開源貢獻 | §2.14 | Fork、上游同步、good first issue | 第一個上游 PR |

## 關卡細節

### Level 0 新手村：開村 — 已破關
- [x] 在 ychuang1980517-bit 開公開 repo `second-brain`，預設分支 main
- [x] README 寫用途：公開知識、公司資料不放進來
- [x] Muse 連結器讀取驗證通過，寫入驗證通過（README 更新提交 89916dc5）
- 驗收：打開 https://github.com/ychuang1980517-bit/second-brain 看得到 README、Public 標示

### Level 1 第一把劍：分支與 Commit
- [ ] 從 main 開分支 `quest/level-1-branch-practice`，不要直接改 main
- [ ] 在分支上改一個小地方，例如在 QUEST.md 勾掉一項已完成的待辦，寫清楚的 commit 訊息
- [ ] push 分支，確認 GitHub 上看得到分支
- 驗收：main 沒被直接改，分支上有一個小而完整的 commit
- 對照：手冊 §2.2 GitHub Flow、§1.6 commit 與 push、§1.2 本地與遠端

### Level 2 任務布告欄：Issue
- [ ] 開一個 issue，標題例如「Level 2：為 second-brain 加上 issue 範本」
- [ ] 寫清楚問題、預期、驗收標準，貼 label（例如 enhancement）
- [ ] 在之後的 PR 描述裡用關鍵字連結這個 issue，合併時自動關閉
- 驗收：issue 有編號、有 label、有驗收標準，不是只有一句話
- 對照：手冊 §2.4 Issues、§1.10 Day 4 Issue 與 Labels

### Level 3 組隊出發：Pull Request
- [ ] 在 Level 1 的分支上開 PR，base 是 main，head 是你的分支
- [ ] PR 寫標題、摘要（改了什麼、為什麼、怎麼驗證）、關聯 issue
- [ ] 先開 draft PR 練習，再改成 ready for review，最後用 Squash 合併
- 驗收：PR diff 很小、看得懂，合併後 issue 自動關閉，分支已刪除
- 對照：手冊 §2.3 PR 流程、§3.3 標準協作流程

### Level 4 審查之眼：Code Review
- [ ] 找一個 PR（可以是自己開的練習 PR），先看描述與測試，再看 diff，再看 CI
- [ ] 留至少一則審查留言，區分「一定要修」與「建議」，不確定的寫不確定
- [ ] 練習救回：故意在分支上改壞一個小地方，再用 revert 救回，不要 reset / force push
- 驗收：能說出這個 PR 能不能合併、還缺什麼；revert 後歷史還在
- 對照：手冊 §2.3 審查順序、§1.6 改壞怎麼救、§3.2 Review 分工

### Level 5 守門人：CI
- [ ] 在 `.github/workflows/` 加第一條 workflow，例如 `ci.yml`，跑 Lint / Test / Build（先從最簡單的檢查開始，例如檢查 Markdown 連結或跑一個小測試）
- [ ] 故意推一個會失敗的 commit，看 Actions log 找出第一個失敗點，在本機重現再修
- [ ] 修好後再推，確認 CI 全綠
- 驗收：PR 頁面看得到 CI 檢查，紅燈時知道是哪一關紅、不是亂猜
- 對照：手冊 §2.5 Actions CI/CD、§1.4 Gary Chen CI 影片、§1.7 kucw.io 實作

### Level 6 結界：分支保護與 Rulesets
- [ ] 為 main 設定分支保護或 Rulesets：要求 PR 才能合併、要求狀態檢查通過、禁止 force push 與刪除
- [ ] 試著直接推 main，確認被擋下來
- [ ] 再走一次 Level 3 的 PR 流程，確認保護規則沒有把正常 PR 卡死
- 驗收：直接推 main 會失敗，走 PR 可以合併
- 注意：同一分支多條規則只有一條生效，job 名稱不要重複，否則 PR 會卡住
- 對照：手冊 §2.3 Branch protection / Rulesets、§2.8

### Level 7 寶物守護：安全
- [ ] 確認 GitHub 帳號已開 2FA
- [ ] 開啟 Secret Scanning、Push Protection、Dependabot alerts（公開 repo 免費）
- [ ] 檢查 repo 裡沒有 `.env`、API Key、金鑰，並確認 `.gitignore` 有擋住它們
- [ ] 演練一次 secret 外洩處理：先到服務商撤銷 / 輪換，再清理程式碼（只刪檔案再 commit 是不夠的，secret 還在歷史裡）
- 驗收：Security 頁籤看得到四件套，push 一個假 secret 會被擋下
- 對照：手冊 §2.8 Security、§1.10 Day 20-25、§3.5 權限風險

### Level 8 雲端工坊：Codespaces
- [ ] 從 second-brain repo 開一個 Codespace，確認不用在本機裝環境就能看檔案、改檔案
- [ ] 加 `.devcontainer/devcontainer.json`，定義 image、擴充、post-create 指令
- [ ] 從一個 PR 直接開 Codespace，重現那個 PR 的狀態
- 驗收：新開的 Codespace 裡環境是一致的，用完記得停掉 / 刪除，不要燒掉免費額度（每月 120 core hours）
- 對照：手冊 §2.6 Codespaces、§1.8 官方頁、§1.9 Day 2-13

### Level 9 刻碑：Release 與版本
- [ ] 打 tag `v1.0.0`，寫 Release，說明這一版有什麼、改了什麼
- [ ] 用 GitHub 的自動產生發布說明起手，再人工補 Breaking changes 與升級注意事項
- [ ] 更新 CHANGELOG.md，記錄 v1.0.0
- 驗收：Releases 頁看得到 v1.0.0，tag 沒有被移動過
- 對照：手冊 §2.9 Release / Tag / Changelog

### Level 10 魔王：CI/CD 自動化
- [ ] 加一條定時 workflow（`schedule` + cron，例如每天固定時間跑一次），參考 kucw.io 爬蟲例子：checkout → 跑腳本 → 把結果 commit 回 repo
- [ ] 加部署：把文件站或靜態頁面用 GitHub Pages 發布
- [ ] 進階第二道防線：Playwright 或 LLM as a Judge，CI 只是底線，不是全部
- [ ] 只有在 verification skill、獨立驗證、revert 能力都齊全時，才考慮自動合併；否則人合併 PR
- 驗收：定時任務真的會跑、失敗會寄信通知，部署成功後看得到網站
- 對照：手冊 §2.5、§1.7、§1.4 進階關卡、§1.5 pstack、§3.3

### Bonus 出村歷練：開源貢獻
- [ ] 找一個喜歡的專案，先讀 CONTRIBUTING、授權，找 `good first issue`
- [ ] 先在 issue 問維護者再開 PR，Fork → clone 自己的 fork → 開分支改 → 推回 fork → 開 PR 回上游
- [ ] 保持 fork 與上游同步
- 驗收：第一個 PR 從文件、錯字或壞連結開始，不要第一個 PR 就重構架構
- 對照：手冊 §2.14 開源貢獻流程

## 第二部：第二大腦遷移闖關（把 Notion / NotebookLM 的內容搬上 GitHub）

> v1.0.0 只有指導手冊，是因為那是當時唯一做成 Markdown 全文的內容。其他第二大腦內容本來在 Notion（索引）與 NotebookLM（本體），GitHub 是後加的公開鏡像，所以要一項一項搬過來，不是整批倒進去。
> 搬運規則：每搬一項，都走一次完整的 GitHub 流程（Issue → 分支 → PR → CI → 合併），這樣遷移本身就是在練 GitHub。分類見 `index.md`，不要超過兩層。
> v1.1.0 已搬的項目見下表，標 [x] 的是已推入，標 [ ] 的是下一輪要搬的全文版。

### 遷移 M1：總目錄與分類 — 已完成（v1.1.0）
- [x] 定分類：`guides/`、`notes/second-brain/`、`notes/ai-cli/`、`notes/ai-tools/`、`notes/cross-machine/`、`inbox/`、`archives/`
- [x] 寫 `index.md`，列出全部 7 項內容、GitHub 路徑、Notion 連結、NotebookLM 來源編號、狀態
- [x] 更新 README 結構與 CHANGELOG
- 驗收：其他 AI 打開 `index.md` 就知道全部內容在哪裡、哪一項還只是精華版

### 遷移 M2：第二大腦方法論 — 全文已推（2026-12-09）
- [x] 推 `notes/second-brain/how-to-build-second-brain.md` 全文版，照 Notion 原文搬過來，含修正後的數字定位、Pocket 定位、PARA／Zettelkasten 張力、5 個原始來源
- [x] 已對照 Notion 全文，確認每一句都有來源，狀態已改成「全文已推」
- 驗收：精華版的每一句都能在 Notion 全文找到出處，沒有 Muse 自己加的數字

### 遷移 M3：免費 AI-CLI 團隊（FCC + herdr）— 全文已推（2026-12-09）
- [x] 推 `notes/ai-cli/fcc-team-integration.md` 全文版，照 Notion 原文搬過來：FCC 8082、ECPA 8317、magpie 3425、CC-SWITCH 直接模式
- [x] 推 `notes/ai-cli/herdr-multi-agent.md` 全文版：TUI v0.9.5、9 個 CLI 支援表、Aider 零支援
- [x] 推 `notes/ai-cli/herdr-roles-dispatch.md` 全文版：無內建角色、派工靠 lead 用 CLI，含提示詞模板與官方來源連結
- [x] 三篇皆已對照 Notion 全文搬過來，未改寫內容，狀態已改成「全文已推」
- 驗收：埠號、版本、支援表三項關鍵數字，與官方文件一致

### 遷移 M4：跨機整合與 AI 工具 — 全文已推
- [x] 推 `notes/cross-machine/tailscale-herdr-muse-chatgpt-antigravity.md` 全文（NotebookLM 來源 6）
- [x] 推 `notes/ai-tools/desktop-commander-mcp-gemini.md` 全文
- 驗收：兩篇全文的來源連結都在，錯誤說法（例如 Antigravity 每週次數、官方 Muse Bot）已標示為不可信

### 遷移 M5：指導手冊進 Notion 與 NotebookLM（反向同步）— 已完成（2026-12-09）
- [x] Notion 加一筆「AI 與人協作 GitHub 指導手冊」，寫摘要、11 章大綱、手冊連結，Status 已整理
- [x] NotebookLM 加手冊當第 7 個來源，驗證提問一次，確認它能引用手冊回答
- [x] `index.md` 第 7 項狀態改成 Notion 與 NotebookLM 都已打勾
- 驗收：三邊標題一致，Notion、NotebookLM、GitHub 都找得到同一份手冊

### 遷移 M6：以後每一則新知識
- [ ] 新東西先放 `inbox/`，寫一句「這對我有什麼用」
- [ ] AI 團隊交叉檢查 → Muse 開原文核對 → 列來源連結
- [ ] 同時寫入三處：Notion 一筆、NotebookLM 一個來源、GitHub 一個 Markdown 檔
- [ ] 走 PR 流程推上 GitHub，合併後在 `index.md` 加一行，在 CHANGELOG 記一筆
- [ ] 加新主題升 minor（v1.2.0、v1.3.0），只修錯字升 patch，大改結構才升 major
- 驗收：新知識在三處都找得到，標題一致，來源連結都能點開

## 版本規則：v1、v1.1、v2 怎麼分

- 每一次推上去都是一個 commit，不是版本。
- 版本是打 tag + 寫 Release 的時候才算數。
- `v1.0.0`：第一版，本次推的手冊 + 本闖關計畫。
- `v1.1.0`：明天加一個新主題（例如第二大腦的新筆記），內容增加、沒有打破舊結構，就是 minor 升一格。
- `v1.1.1`：只修錯字、修連結、修小錯誤，就是 patch 升一格。
- `v2.0.0`：只有大改結構、改目錄、改命名、舊連結失效這種 breaking change，才升 major。
- 所以明天加新內容，先推 commit，再打 tag `v1.1.0`、寫 Release，就算是第二版。

## 進行方式

- 一次只打一關，不要一次開十個分支。
- 每一關完成後，在下面打勾，並在 CHANGELOG.md 記一筆。
- 卡關先看 Actions log、PR diff、官方文件，不要為了讓 CI 變綠而刪測試。
- 手冊寫錯就修手冊，修完再推一版，這就是邊做邊實驗。
