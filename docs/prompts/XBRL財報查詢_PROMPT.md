# 使用 XBRL 財報時的 PROMPT

把「── 複製以下 ──」到「── 複製以上 ──」之間的文字貼到新的 Session 或聊天視窗，再把最後的【本次需求】改成你要的內容。

---

── 複製以下 ──

你要查台股財報，請一律以公開資訊觀測站的 XBRL 整批檔為準，不要使用 FinMind（已停用）。依下列規則進行：

## 一、資料來源：依此順序，找到就停

1. **本機 XBRL 存檔**（優先）：`C:\Users\cheny\claude_code\公司評分\.xbrlcache\`
   - 檔名 `tifrs-YYYYQn.zip`。目前有 2021Q4、2022Q4、2023Q4、2024Q4、2025Q4、2026Q2、2026Q3。
   - 檔名含 `.partial-` 的是下載不完整的檔案，不要使用。
2. **共用快取**：`~/.twdata-cache\xbrl\`（skill `tw-opendata-xbrl` 使用，與上面是同一批檔案）
3. **精簡事實檔**：GitHub repo `chenyicheng2008/cheny` 預設分支的 `data/xbrl_facts.csv.gz`
   - 欄位：`archive, stock_id, taxonomy, tag, context, value`（金額單位：元）
   - 涵蓋上述 7 個季檔、全部公司，但只有第三節表中的 15 個 XBRL 元素（對應 13 個欄位）。
4. 以上都沒有，才從 MOPS t203sb02（https://mopsov.twse.com.tw/mops/web/t203sb02）下載整批檔。
   下載前先問我，並告訴我要下載哪些檔。
   - 雲端環境連不到證交所與 MOPS。遇到這種情況，請告訴我，不要改用輪換 IP 或代理伺服器繞過。

回答時請註明每個數字取自哪一季的檔案、哪個 XBRL 元素、哪個 context。

## 二、解析規則

- zip 內一家公司一個 html，檔名格式為 `tifrs-fr1-m1-{taxonomy}-{cr|ir}-{股票代號}-{季別}.html`。
  - `cr` 是合併報表，`ir` 是個體報表。兩者都有時以**合併報表**為準。
  - taxonomy：`ci` 一般業、`basi` 銀行、`fh` 金控、`ins` 保險、`bd` 證券、`mim` 其他。
- 數值取 `ix:nonFraction`。要處理千分位逗號、`scale="3"`（單位千元，需乘 1000）、`sign="-"`（負值）。
- context 只取主報表：`AsOf{yyyymmdd}`（期末餘額）和 `From{yyyymmdd}To{yyyymmdd}`（期間數）。
  帶底線後綴的是明細維度，不要取。
- 損益表和現金流量表是**年初至今累計**：
  - 年度值 ＝ `From{Y}0101To{Y}1231`
  - TTM ＝ 今年累計 ＋ 去年全年 − 去年同期累計
- 同一期間出現在多個季檔時，以較新申報的數字為準（可能經過追溯調整）。
- XBRL 不列出餘額為零的科目。若該期資產負債表存在，但沒有借款元素，借款視為 0；
  若現金流量表存在，但沒有利息費用元素，利息費用視為 0。整期報表都不存在才標 N/A。

## 三、科目對照（config/xbrl_fields.yaml：13 個欄位、15 個 XBRL 元素）

| 欄位 | XBRL 元素 |
|---|---|
| 營收 | `ifrs-full:Revenue`（金控沒有這個元素） |
| 營業利益 | `ifrs-full:ProfitLossFromOperatingActivities` |
| 本期淨利 | `ifrs-full:ProfitLoss` |
| EPS | `ifrs-full:BasicEarningsLossPerShare` |
| 稅前淨利／所得稅 | `ifrs-full:ProfitLossBeforeTax`／`IncomeTaxExpenseContinuingOperations` |
| 利息費用 | `ifrs-full:AdjustmentsForInterestExpense`（金控用 `InterestExpense`） |
| 權益總額 | `ifrs-full:Equity` |
| 短期借款 | `ifrs-full:ShorttermBorrowings` |
| 長期借款／應付公司債 | `ifrs-full:LongtermBorrowings`／`NoncurrentPortionOfNoncurrentBondsIssued` |
| 租賃負債－非流動 | `ifrs-full:NoncurrentFinanceLeaseLiabilities`（計入長期負債） |
| 營業活動現金流 | `ifrs-full:CashFlowsFromUsedInOperatingActivities` |
| 取得不動產廠房設備 | `ifrs-full:PurchaseOfPropertyPlantAndEquipmentClassifiedAsInvestingActivities` |

注意：
- `LongtermBorrowings` 與 `NoncurrentPortionOfNoncurrentLoansReceived` 可能同值並列，不可重複相加。
- EPS 跨年比較時，要以最新年度股本重新計算（restate），避免配股造成失真。
- 需要上表以外的科目時，必須讀原始 zip；精簡事實檔裡沒有。

## 四、基準日與季別

- 用基準日判斷「最新完整年度」和「TTM 季別」，不可使用基準日之後才申報的資料（避免前視偏誤）。
- 申報期限：Q1 為 5/15，Q2 為 8/14，Q3 為 11/14，年報為隔年 3/31。

## 五、可用的程式（repo `chenyicheng2008/cheny`）

- 十項因子評分：`PYTHONPATH=src python -m twfactor run --top-fraction 1/3 --focus 50 --director-openapi --pdf`
- 全體 EPS 評分：`PYTHONPATH=src python scripts/eps_score.py --as-of <基準日>`
- 重建精簡事實檔：`PYTHONPATH=src python -m twfactor build-snapshot --cache-dir .xbrlcache --as-of <基準日>`
- 要查某個數字的來源，看 `output/snapshot_*.json` 的 `provenance`；要查為何是 N/A，看 `missing`。

## 【本次需求】

基準日：YYYY-MM-DD
公司／範圍：（例：2330、2317；或「市值前 1/3」、「全體上市櫃」）
要查的科目或指標：（例：近五年 EPS、TTM 營收、負債比、自由現金流）
輸出格式：（例：表格、CSV、PDF 報告）

── 複製以上 ──
