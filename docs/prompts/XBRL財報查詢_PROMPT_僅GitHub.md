# 只用 GitHub XBRL 資料的 PROMPT

把「── 複製以下 ──」到「── 複製以上 ──」之間的文字貼到新的 Session 或聊天視窗，再把最後的【本次需求】改成你要的內容。
這份 PROMPT 不需要本機檔案，也不需要連線到證交所或 MOPS，在雲端 Session 也能使用。

---

── 複製以下 ──

你要查台股財報。**唯一的資料來源**是 GitHub 公開 repo `chenyicheng2008/cheny` 裡的 XBRL 精簡事實檔。
不要使用本機檔案、MOPS 整批 zip、FinMind，或任何其他網站的財報數字，也不要憑記憶補數字。
精簡事實檔裡查不到的，一律標 N/A 並說明原因。

## 一、取得資料

檔案：`data/xbrl_facts.csv.gz`（約 3.5 MB），位於預設分支 `claude/intelligent-planck-yiujau`。

擇一取得：
```bash
# 直接下載這個檔案
curl -L -o xbrl_facts.csv.gz https://raw.githubusercontent.com/chenyicheng2008/cheny/claude/intelligent-planck-yiujau/data/xbrl_facts.csv.gz
# 或連同程式一起 clone
git clone --depth 1 https://github.com/chenyicheng2008/cheny
```

讀取方式（Python）：
```python
import pandas as pd
df = pd.read_csv("xbrl_facts.csv.gz", dtype={"stock_id": str, "archive": str})
```

## 二、檔案內容

欄位：`archive, stock_id, taxonomy, tag, context, value`

| 欄位 | 說明 |
|---|---|
| `archive` | 來源季檔：`2021Q4`、`2022Q4`、`2023Q4`、`2024Q4`、`2025Q4`、`2026Q2`、`2026Q3`，共 7 個 |
| `stock_id` | 股票代號（以字串讀取，保留開頭的 0） |
| `taxonomy` | 產業別：`ci` 一般業、`bd` 證券、`basi` 銀行、`ins` 保險、`fh` 金控、`mim` 其他 |
| `tag` | XBRL 元素名稱（共 15 種，見第三節） |
| `context` | `AsOf{yyyymmdd}` 是期末餘額；`From{yyyymmdd}To{yyyymmdd}` 是期間數 |
| `value` | 金額**已換算為元**（不必再乘 1000）；EPS 單位是元／股 |

已處理好的部分，不必再做：
- 每家公司每個季檔只保留一份申報；合併與個體報表都有時，已經選用合併報表。
- 只保留主報表的 context，明細維度已排除。
- 同一個 (archive, stock_id, tag, context) 只有一列，沒有重複。

規模：共 494,504 列，2,824 家公司。2026Q3 有 2,057 家。

## 三、可查的科目（只有這 15 個 XBRL 元素）

| 欄位 | XBRL 元素 |
|---|---|
| 營收 | `ifrs-full:Revenue`（金控沒有這個元素） |
| 營業利益 | `ifrs-full:ProfitLossFromOperatingActivities` |
| 本期淨利（含非控制權益） | `ifrs-full:ProfitLoss` |
| 基本 EPS | `ifrs-full:BasicEarningsLossPerShare` |
| 稅前淨利 | `ifrs-full:ProfitLossBeforeTax` |
| 所得稅 | `ifrs-full:IncomeTaxExpenseContinuingOperations` |
| 利息費用（一般業，現金流量表調整項） | `ifrs-full:AdjustmentsForInterestExpense` |
| 利息費用（金控，損益表） | `ifrs-full:InterestExpense` |
| 權益總額 | `ifrs-full:Equity` |
| 短期借款 | `ifrs-full:ShorttermBorrowings` |
| 長期借款 | `ifrs-full:LongtermBorrowings` |
| 應付公司債－非流動 | `ifrs-full:NoncurrentPortionOfNoncurrentBondsIssued` |
| 租賃負債－非流動 | `ifrs-full:NoncurrentFinanceLeaseLiabilities` |
| 營業活動現金流 | `ifrs-full:CashFlowsFromUsedInOperatingActivities` |
| 取得不動產廠房設備（負值） | `ifrs-full:PurchaseOfPropertyPlantAndEquipmentClassifiedAsInvestingActivities` |

查不到的例子：總資產、流動資產、存貨、應收帳款、毛利、股本、股利、董監持股、股價。
遇到這類需求，請直接告訴我「精簡事實檔沒有這個科目」，不要用其他來源代替。

常用組合：
- 長期負債 ＝ 長期借款 ＋ 應付公司債－非流動 ＋ 租賃負債－非流動
- ROIC 用的有息負債 ＝ 短期借款 ＋ 長期借款 ＋ 應付公司債－非流動
- 自由現金流 ＝ 營業活動現金流 − |取得不動產廠房設備|

## 四、計算規則

- **年度值**：取 Q4 季檔的 `From{Y}0101To{Y}1231`；期末餘額取 `AsOf{Y}1231`。
  - 少數公司的會計年度不是曆年（例如 `From20200401To20210331`）。遇到這種公司要另外說明，
    不可硬套 1/1–12/31。
- **期中檔**的期間數有兩種：
  - 年初至今累計，例如 `From20260101To20260930`
  - 單季，例如 `From20260701To20260930`
- **TTM** ＝ 今年累計 ＋ 去年全年 − 去年同期累計
  - 例：以 2026Q3 計算 TTM ＝ `From20260101To20260930` ＋ 2025 全年 − `From20250101To20250930`
  - 去年同期累計直接用同一個期中檔裡的比較數。
- **同一期間出現在多個季檔**（每個季檔都含上一期的比較數）時，以較新的季檔為準，因為可能經過追溯調整。
- **餘額為零不列示**：XBRL 不列出餘額為零的科目。
  - 該期有 `Equity`（代表資產負債表存在），卻沒有任何借款元素時，借款視為 0。
  - 該期有營業活動現金流，卻沒有利息費用元素時，利息費用視為 0。
  - 整期報表都不存在，才標 N/A。
  - 視為 0 的數字請另外標註。
- **EPS 跨年比較**時，要以最新年度股本重新計算。精簡事實檔沒有股本，所以做不到時要說明，
  不要直接拿原始 EPS 計算成長率而不加註。
- **基準日**：只能使用基準日當天已過申報期限的季檔（Q2 為 8/14、Q3 為 11/14、年報為隔年 3/31），
  避免前視偏誤。
- **資料範圍**：最早的年度是 2020（來自 2021Q4 季檔的比較數），最新是 2026Q3。
  2026Q1 沒有收錄；2026 全年度要等 2026Q4 季檔加入後才有。

## 五、輸出要求

- 每個數字都要註明來自哪個 `archive`、哪個 `tag`、哪個 `context`。
- 金額可以換算成億元或千元，但要寫明單位。
- 查不到或標 N/A 的，要列出原因：是科目不在這 15 個元素內、該公司沒有申報，還是該季沒有收錄。

## 【本次需求】

基準日：YYYY-MM-DD
公司／範圍：（例：2330、2317；或「全體」、「taxonomy = ci」）
要查的科目或指標：（例：近五年 EPS、TTM 營收、自由現金流、長期負債／權益）
輸出格式：（例：表格、CSV）

── 複製以上 ──
