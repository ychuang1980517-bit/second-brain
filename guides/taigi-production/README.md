# Taigi Production 台語文專業產品

這是 Taigi Production 的規則、解析與校對報告，2026-12-10 推入第二大腦。
目標：產出忠實、自然、可直接使用的台語文（Hanlo，漢字為主），讓其他 AI 也能照同一套規則輸出台語文。

## 輸出規則摘要

- **輸出用台語文 Hanlo，漢字為主**；功能詞、助詞、語法標記用 POJ 白話字，**不用台羅**。
- **只做 Eng → Taigi**，不直接做 Mandarin → Taigi。華文直轉容易帶華語思維，產生華式台語文。
- 華文原文：簡單的先在內部轉英文意思再翻台語，並加註是華文來源；較難的先用 Claude、ChatGPT、Gemini 翻英文，Muse 再統整萃取後翻台語。
- 優先順序：意思 → 語用適切 → 自然台語表達 → 文法 → 術語證據 → 正字法 → 格式。
- 術語以詞彙庫 `02_CANONICAL_TERMS` 為準（62 筆全 Approved，見本目錄外的本地詞彙庫說明）。
- 查證優先本地詞彙庫，再走 ChhoeTaigi → 教育部《臺灣台語常用詞辭典》。不編造漢字、不憑聲音猜漢字。
- 蟑螂的正確台語是虼蚻 `ka-choa̍h`，不可直讀華文音。

## 檔案清單

| 檔案 | 說明 |
| --- | --- |
| `Taigi_Production_Specification_v2.0.0_Stable.md` | 產品規範 v2.0.0 Stable，11 章 48 條，最高權威 |
| `Taigi_Production_Runtime_instructions.md` | 執行期指令 10 節 |
| `ANALYSIS.md` | 產品詳細解析，含運作規則與缺口 |
| `VERIFICATION_3_PENDING.md` | 三筆術語核對與決議（`kap`、是按怎、`ài`） |
| `MISSING_EVIDENCE.md` | 缺失證據檔追蹤報告（已補齊） |
| `BATCH_INTAKE.md` | 批量校對收件方式（200 份文件用 ZIP 分批） |
| `dress-paper-taigi.md` | 範例成品：服飾論文台語全文（10 章，參考文獻 39 條） |
| `dress-paper-terms-verification.md` | 範例查證報告：7 個高風險詞的辭典查證 |
| `UTF-8_BOM.csv` | 台語俗語索引 6,136 筆，**只有條目、無正文** |
| `upload.csv` | 俗語故事索引 550 筆，**只有條目、無正文** |
| `formosa-betrayed/INVENTORY.md` | 《Formosa Betrayed》校對清單與計畫 |
| `formosa-betrayed/PROGRESS.md` | 《Formosa Betrayed》全冊校對進度 |
| `formosa-betrayed/reports/REPORT_*.md`（27 份） | 《Formosa Betrayed》各章校對報告、總報告、統一報告 |

## 什麼沒推上來、為什麼、去哪裡拿

以下東西**刻意不在公開 repo**，版權或格式原因，完整版在本地交接包（`Taigi_Production_Handover_2026-12-10.zip`，2026-12-10 製作）：

- **完整詞彙庫 xlsx**（303,635 筆辭典）：二進位檔，GitHub 連結器只支援 UTF-8 文字推送，推不上去。
- **《Formosa Betrayed》校對好正文 209 份、英文全文、原文 PDF**：Kerr 1965／1992 版權書的全本翻譯，不宜公開。
- **《Sió Ông-Chú》小王子 PDF**：Manlajo 2018 版權譯本，只作文體語料。
- **俗語小故事全文**（《台灣俗語鹹酸甜》1–3 冊，550 篇）：出版書內容，公開 repo 只放索引。
