# D-Mart Retail Sales Analysis (Excel)

An end-to-end Excel analysis of 15,345 retail orders from a D-Mart style dataset. The workbook covers data cleaning checks, calculated columns, summary formulas, pivot tables, an interactive dashboard (slicers and timeline), data validation, sparklines, a sales forecast, and practice sheets for date and text functions.

**File:** `Dataset_Dmart.xlsx`
**Tools:** Microsoft Excel (Dynamic Arrays, PivotTables, Slicers, Timeline, Sparklines, Forecast Sheet)

> Requires Excel 365 / 2021 or newer. Column M uses a dynamic array (spill) formula, and `FORECAST.ETS` needs Excel 2016+.

---

## Dataset (`Sheet1`)

15,345 rows, 12 raw columns plus 1 calculated column. Orders run from **1 Jan 2023 to 31 Dec 2024**. There are no missing values and no duplicate order IDs.

| Column | Description |
|---|---|
| `order_id` | Unique order ID (ORD100000 to ORD115344) |
| `region` | East, West, North, South |
| `category` | Clothing, Electronics, Grocery, Home Care, Personal Care |
| `sales` | Gross sales amount per order (before discount) |
| `discount` | Discount rate (0 to 0.50) |
| `quantity` | Units in the order (1 to 9) |
| `order_date` | Date the order was placed |
| `delivery_date` | Date the order was delivered |
| `customer_type` | New, Regular, Member |
| `payment_mode` | UPI, Cash, Card |
| `profit` | Profit per order |
| `city` | Bangalore, Chennai, Delhi, Hyderabad, Mumbai, Pune |
| `Net Revenue` | **Calculated column** (column M, see below) |

---

## Workbook Map

| Sheet | What it contains |
|---|---|
| `Sheet1` | Raw data, Net Revenue column, SUMIF / COUNTIF summary block (columns N to O) |
| `DASHBOARD` | KPI cards, 3 charts, region and category slicers, order-date timeline |
| `Region wise sales` | PivotTable: sales by region, plus column chart |
| `Category wise Sales` | PivotTable: sales by category, plus bar chart |
| `Month wise sales` | PivotTable: sales by month (grouped from `order_date`), plus line chart |
| `Forecast` | 13 days of random sample data (`RAND()`) with a line chart |
| `Forecast created` | Excel Forecast Sheet output (table, `FORECAST.ETS`, confidence bounds, chart) |
| `Sparkline` | Line, win/loss and column sparklines |
| `Data Validation` | Input rules (text length, whole number range, dropdown list) |
| `FUNCTIONS` | Discount calculation, multiplication table, date function demos |
| `DATE FUNCTIONS` | `TODAY`, `NOW`, `MONTH`, `DAY`, `WEEKDAY`, `WORKDAY` |
| `TEXT FUNCTIONS` | `LEN`, `LEFT`, `RIGHT`, `MID`, `FIND`, `SEARCH`, `UPPER`, `LOWER`, `IFERROR` |
| `Sheet4` | Empty |

---

## Formulas Used

All ranges refer to the data in rows 2 to 15346.

### 1. Net Revenue (`Sheet1!M2`)

Dynamic array formula that spills down the whole column:

```excel
=D2:D15346-(D2:D15346*E2:E15346)
```

Net Revenue = Sales - (Sales x Discount), which is the same as Sales x (1 - Discount).

### 2. Total Sales and Total Net Revenue (`Sheet1!N24`, `O24`)

```excel
=SUM(D2:D15346)
=SUM(M2#)
```

`M2#` is the spill-range reference. In the file it is stored as `ANCHORARRAY(M2)`.

### 3. Sales by Region (`Sheet1!N5`, `O5`, `N7`, `O7`)

```excel
=SUMIF($B$2:$B$15346,"North",$D$2:$D$15346)
=SUMIF($B$2:$B$15346,"East",$D$2:$D$15346)
=SUMIF($B$2:$B$15346,"West",$D$2:$D$15346)
=SUMIF($B$2:$B$15346,"South",$D$2:$D$15346)
```

### 4. Sum of Sales per Region, cell-referenced (`Sheet1!O18:O21`)

```excel
=SUMIF($B$2:$B$15346,N18,$D$2:$D$15346)
```

Here `N18:N21` hold the region names (East, West, North, South). The criteria point to the cell, so one formula can be filled down.

### 5. Total Orders per Region (`Sheet1!O11:O14`)

```excel
=COUNTIF($B$2:$B$15346,N11)
```

### 6. Discounted Price and Total Price (`FUNCTIONS` sheet)

```excel
=B2*C2          ' Total Price = Quantity x Price Each
=D2*$H$2        ' Discounted Price, H2 holds the discount rate (20%)
```

`$H$2` is an absolute reference, so the discount cell stays fixed when the formula is filled down.

> Note: `D2*$H$2` returns the **discount amount** (20% of the total), not the price after discount. To get the price after discount, use `=D2*(1-$H$2)`.

### 7. Multiplication Table (`FUNCTIONS!F8:O17`)

```excel
=$E8*F$7
```

This is a mixed-reference formula. `$E8` locks the column (row headers) and `F$7` locks the row (column headers), so one formula fills the whole 10 x 10 grid.

### 8. Date Functions (`DATE FUNCTIONS` and `FUNCTIONS!R7:R12`)

| Formula | Purpose |
|---|---|
| `=TODAY()` | Current date |
| `=NOW()` | Current date and time |
| `=MONTH(A2)` | Month number (1 to 12) |
| `=DAY(A2)` | Day of month |
| `=WEEKDAY(A2)` | Day of week number (Sunday = 1, so Friday = 6) |
| `=WORKDAY(A2,10,11)` | Date 10 working days (Mon to Fri) after the start date |

In `WORKDAY(A2,10,11)` the third argument is the optional **holidays** list. Here it is the number `11` (a date serial), not a real holiday, so it has no practical effect. `TODAY` and `NOW` are volatile and update every time the file is opened or recalculated.

### 9. Text Functions (`TEXT FUNCTIONS`, sample text in `B4`)

| Formula | Result / Purpose |
|---|---|
| `=LEN(B4)` | Character count (235) |
| `=LEFT(B4,5)` | First 5 characters ("Lorem") |
| `=RIGHT(B4,7)` | Last 7 characters ("ebitis!") |
| `=MID(B4,5,10)` | 10 characters starting at position 5 |
| `=FIND("D",B4)` | Position of "D", **case-sensitive** (128) |
| `=SEARCH("D",B4)` | Position of "d" or "D", **not case-sensitive** (13) |
| `=UPPER(B4)` | Converts to upper case |
| `=LOWER(B11)` | Converts to lower case |
| `=IFERROR(FIND("$",D3),0)` | Returns 0 if the lookup errors |
| `=IFERROR(FIND("!",D3),"FOUND")` | Returns "FOUND" if the lookup errors |

`D3` is an empty cell on that sheet, so both `IFERROR` examples return their fallback value (0 and "FOUND").

### 10. Forecasting (`Forecast` and `Forecast created`)

Sample data on `Forecast`:

```excel
=ROUND(RAND()*1000,0)
```

This generates a random whole number from 0 to 1000 on every recalculation. `Forecast created` holds a pasted copy of one set of those numbers, which is why the two sheets differ.

Forecast and confidence interval (`Forecast created!C15:E18`):

```excel
=FORECAST.ETS(A15,$B$2:$B$14,$A$2:$A$14,1,1)
=C15-FORECAST.ETS.CONFINT(A15,$B$2:$B$14,$A$2:$A$14,0.95,1,1)    ' Lower bound
=C15+FORECAST.ETS.CONFINT(A15,$B$2:$B$14,$A$2:$A$14,0.95,1,1)    ' Upper bound
```

This is exponential triple smoothing (ETS). It forecasts 24 Dec to 27 Dec 2026 using the 11 to 23 Dec values, with a 95% confidence interval, seasonality on automatic (1) and missing points interpolated (1).

---

## Other Excel Features Used

### PivotTables (source: `Sheet1!A1:L15346`)
- **Region wise sales:** Rows = `region`, Values = Sum of `sales`
- **Category wise Sales:** Rows = `category`, Values = Sum of `sales`
- **Month wise sales:** Rows = `order_date` grouped by Months, Values = Sum of `sales`. Months are combined across 2023 and 2024.

### Dashboard (`DASHBOARD`)
- Title: **D-MART RETAIL BUSINESS DASHBOARD**
- KPI cards: Total Sales and Total Net Revenue. These are typed into text boxes, not linked to cells, so update them by hand if the data changes.
- Charts: Region wise Sales (column), Category wise Sales (bar), Month wise Sales (line)
- Slicers: `region` and `category`, connected to all three PivotTables
- Timeline: `order_date`, connected to the Month wise PivotTable

### Data Validation (`Data Validation`)
| Range | Rule |
|---|---|
| `A2:A11` (Name) | Text length greater than 1, with an input prompt |
| `B2:B11` (Marks) | Whole number between 0 and 100 |
| `C2:C11` (Age) | Whole number between 18 and 60, **warning** style error alert |
| `D2:D11` (Location) | Dropdown list from `Sheet1!$L$23:$L$29` |

The dropdown reads city names straight from raw data rows, so some cities appear more than once in the list. A deduplicated city list would fix this.

### Sparklines (`Sparkline`)
Three groups for Rounds 1 to 5 per player: Line (column G), Win/Loss (column H), Column (column I).

---

## Key Results

All numbers below are from the workbook and were cross-checked against the raw data.

| Metric | Value |
|---|---|
| Total Sales | 39,262,877.52 |
| Total Net Revenue | 29,388,622.50 |
| Net Revenue as % of Sales | 74.85% |

| Region | Sales | Orders |
|---|---|---|
| North | 10,143,913.33 | 3,924 |
| South | 9,851,779.19 | 3,853 |
| West | 9,748,863.06 | 3,790 |
| East | 9,518,321.94 | 3,778 |

| Category | Sales |
|---|---|
| Electronics | 8,017,582.88 |
| Home Care | 7,929,346.70 |
| Personal Care | 7,920,394.43 |
| Grocery | 7,718,903.77 |
| Clothing | 7,676,649.74 |

Month-wise (2023 and 2024 combined): the highest month is **January (3,472,097.64)**, followed by July (3,448,395.38). The lowest is **April (3,115,485.09)**.

---

## Extra Formulas Useful for This Analysis

These are **not in the workbook**. They are additional formulas for the same dataset. Each was tested against the data and returns the value shown.

| Purpose | Formula | Result |
|---|---|---|
| Profit margin | `=SUM(K2:K15346)/SUM(D2:D15346)` | 17.50% |
| Average order value | `=AVERAGE(D2:D15346)` | 2,558.68 |
| Average discount | `=AVERAGE(E2:E15346)` | 25.04% |
| Average delivery time (days) | `=AVERAGE(H2:H15346)-AVERAGE(G2:G15346)` | 4.02 |
| Total discount given | `=SUM(D2:D15346)-SUM(M2#)` | 9,874,255.02 |
| Net Revenue, one region | `=SUMPRODUCT(($B$2:$B$15346="North")*$D$2:$D$15346*(1-$E$2:$E$15346))` | 7,612,235.60 |
| Sales by region and category | `=SUMIFS($D$2:$D$15346,$B$2:$B$15346,"North",$C$2:$C$15346,"Electronics")` | 1,958,761.39 |
| Order count by region and category | `=COUNTIFS($B$2:$B$15346,"North",$C$2:$C$15346,"Electronics")` | 759 |
| Sales for one month | `=SUMPRODUCT((MONTH($G$2:$G$15346)=1)*$D$2:$D$15346)` | 3,472,097.64 |
| Sales for one year | `=SUMPRODUCT((YEAR($G$2:$G$15346)=2023)*$D$2:$D$15346)` | 19,456,181.08 |

---

## How to Use

1. Download `Dataset_Dmart.xlsx` and open it in Excel 365 or 2021+.
2. Go to the `DASHBOARD` sheet and use the region and category slicers or the order-date timeline to filter.
3. Right-click any PivotTable and choose **Refresh** after changing the data.
4. Note that `Forecast` is random by design and changes on each recalculation.

## Author

Vedhas Shinde
