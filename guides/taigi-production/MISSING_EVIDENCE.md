# 缺失的三份證據來源檔 — 補齊追蹤報告

日期：2026-12-09 22:23–22:26（台北時間）
**更新 22:34：三份原件已收到並核對完畢，核對結果與三筆待確認決議見 `VERIFICATION_3_PENDING.md`。本檔的「皆無」僅指補齊前的搜尋結果。**

---

## 1. 缺失檔案清單

| # | 檔案名稱 | 在 Canonical 術語表的引用次數 | 影響的術語 |
|---|---|---|---|
| 1 | `enhanced-taigi-translator-hanlo.md` | 43 筆 | TECH-009、REG-002（交叉引用）、FUNC-001～012（全部 12 筆）、CONV-001～024（全部 24 筆）、NATIVE-001～005（全部 5 筆） |
| 2 | `補充prompt_2026-2-26.md` | 9 筆 | REG-001～009（全部 9 筆） |
| 3 | `Taigi_Hanji-to-POJ_Converter_2026_3_12.md` | 1 筆 | CONV-008（交叉引用，與檔案 1 並列） |

合計：**62 筆核准術語中有 51 筆的證據欄指向這三份檔案**（REG-002 同時引用檔案 1 與 2，只計一次）。只有 11 筆不受影響：AI-001、AI-002、TECH-001～008（證據是 `taigi_ai_vocabulary_2026` 的儲存格＋Spec Rule 4.4），以及 BIO-001（證據是 QC 事故紀錄＋ChhoeTaigi 大辭典）。

### 各檔被引用的章節（從證據欄逐筆整理）

**檔案 1：`enhanced-taigi-translator-hanlo.md`**
- §3 MANDATORY RULES / §3 強制表：TECH-009、FUNC-001、FUNC-003、FUNC-004、CONV-001～024（其中 CONV-010～015、CONV-024 另註 §2.5 或 §2.8）
- §2.5：REG-002（目前→現此時）、CONV-010～015（會使、著愛、若是、m̄-koh、紲--落來、所致）
- §2.8：CONV-024（真／誠）、NATIVE-001～005（鬥相共、歡喜、媠、想講、知影）
- Hanlo Word Preferences 表：FUNC-001～012 全部；並與 §3 表衝突的兩處——FUNC-002（`kap` 是否可寫漢字「佮」）、CONV-008（`why` 是混寫 `是 án-chóaⁿ` 還是純漢字 `是按怎`）、CONV-016（`ài` 是否可寫漢字「愛」）

**檔案 2：`補充prompt_2026-2-26.md`**
- 無章節編號，9 筆 REG 術語只寫檔名：尾期、現此時、kap、bē-tàng、ē-kha、顛倒、內容內底、無相同、koh。檔名日期為 2026-02-26，推測是 2026 年 2 月 26 日的補充提示檔。

**檔案 3：`Taigi_Hanji-to-POJ_Converter_2026_3_12.md`**
- 只在 CONV-008 被引用一次：§2.3，支持 `是按怎`／`sī-án-chóaⁿ`。檔名日期為 2026-03-12。

---

## 2. 搜尋紀錄（都找了，結果都是「無」）

| 地方 | 方法 | 結果 |
|---|---|---|
| 本機工作區 `~/workspace` 與家目錄 | `find` 檔名（含 `*enhanced-taigi*`、`*補充prompt*`、`*Taigi_Hanji-to-POJ*`、`*taigi*translator*`） | 無任何命中 |
| 上傳區 `~/workspace/user/files/` | 列出全部檔案 | 只有 7 個附件，沒有這三份 |
| Google Drive（已連接帳號） | `name contains 'enhanced-taigi'`、`'Taigi'`、`'Hanlo'`、`'prompt'`、`fullText contains 'enhanced-taigi'`；另列出全部檔案 | 全部 0 筆；Drive 內目前只有 1 個檔案（桃園－成田機票試算表），沒有任何台語檔案 |
| Gmail（ychuang1980517@gmail.com） | 搜尋 `Taigi`、`enhanced-taigi-translator-hanlo` | 0 封（第一次查詢曾遇網路錯誤，重試後確認為 0） |
| Gmail（ychuang19800629@gmail.com） | 搜尋 `Taigi`、`enhanced-taigi` | 0 封 |
| Notion（彥傑的空間） | `notion-search` 搜尋 `Taigi` | 0 筆 |
| GitHub `ychuang1980517-bit/second-brain` | 列出根目錄 | 只有 CHANGELOG、QUEST、README、index、guides、notes，沒有這三份 |

**未搜尋、也搜不到的地方**：Claude 的 Project 檔案、ChatGPT 的 Gem／GPT 檔案、私人電腦本機資料夾（Muse 無法直接讀你私人電腦的檔案，只能透過你上傳或經瀏覽器開啟）。檔名與 BIO-001 證據欄寫的「Claude memory」對得上，這三份很可能原本就住在 Claude 那邊，是 Taigi Production 在 Claude 時期的提示檔，後來做成 Spec v2.0.0 與詞彙庫時，只把結論搬過來，原文檔沒有一起帶來。

---

## 3. 影響評估

- **生產本身不受阻**：62 筆術語的「結論」（用哪個 Hanlo、哪個 POJ、避免哪個華語詞）都完整寫在 `02_CANONICAL_TERMS` 裡，照表生產沒問題。缺的是「結論從哪來」的原始出處，無法獨立驗證。
- **真正受影響的是三筆待確認術語**：FUNC-002、CONV-008、CONV-016 的衝突都發生在檔案 1 的內部（§3 表 vs Hanlo Word Preferences 表），沒有原文檔就無法確認哪一邊是後來的修正、哪一邊是筆誤。
- **稽核與交接會受影響**：之後若有人問「為什麼 `現在` 要寫 `現此時` 而不是 `hiān-chāi`」，目前只能回答「Canonical 表這樣寫，原始檔案不在附件裡」，不能出示原文。

---

## 4. 補齊方法（二選一）

### 方法 A：上傳原件（最完整，建議優先）

把三份檔案像上次一樣直接拖進這個副聊天室上傳即可，我收到後會：
1. 逐筆核對 51 筆術語的證據欄與原文是否一致；
2. 確認 FUNC-002、CONV-008、CONV-016 三處衝突的原始寫法；
3. 把核對結果寫進這份報告，並更新 `ANALYSIS.md` 的缺口清單。

若檔名不同也沒關係，只要內容是同一份（例如 `enhanced-taigi-translator-hanlo.md` 的 §3、§2.5、§2.8、Hanlo Word Preferences 表都在裡面），我認內容不認檔名。

### 方法 B：授權重建版取代（不用找檔，改寫證據欄）

若原件真的找不到了，我可以把 51 筆的證據欄改寫為「工作簿內可驗證」的來源，不再引用缺失檔案：
- 每一筆改以辭典驗證取代：例如 `kap` 查 ChhoeTaigi 大辭典與 kautian 的例句、`是按怎` 查語法表與辭典、`ài` 查辭典與小王子語料；
- 三筆待確認術語由你直接定案（照 Canonical 表目前的決議走，或改走另一邊），定案後狀態改為 Approved；
- 重建版會明確標示「證據已重建，原始提示檔未附」，不假裝原件存在。

這個方法的好處是系統從此自給自足，缺點是原始提示檔的脈絡（例如為什麼當初這樣選）就永遠找不回來了。

---

## 5. 待你決定

1. 三份檔案你手邊有嗎？可能在 Claude 的 Project、ChatGPT 的 Gem、私人電腦的某個資料夾，或是當初做詞彙庫的那台電腦上？
2. 若有，直接上傳（方法 A）；若確定找不到了，告訴我走方法 B，我就開始重建證據欄。
