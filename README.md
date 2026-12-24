# Equity research: Apple Inc. (AAPL)

What is an Apple share worth? Three methods in an Excel model built from formulas, and a written report. Student work from 2025; the company figures are those of the report and are not updated.

| Method | Weight | Model | Report |
|---|---|---|---|
| Discounted cash flow | 30% | $150 | $155 |
| Peer P/E | 40% | $174 | $185 |
| Historical P/E | 30% | $165 | $165 |
| **Target price** | | **$164** | **$170** |

**The result.** All three values are below the share price of $190. The report says hold. The model agrees if a target up to 15% below the price still counts as hold; with a limit of 10% it says sell, for the report's target as well.

**What it depends on.**
- 80% of the DCF value is terminal value. The price of $190 would need 4.2% growth forever, instead of 3%.
- The choice of peers moves the target from $158 (median of three) to $191 (average of five, including Nvidia at 70 times earnings).

## Using it

Open [Apple_Equity_Research_Model.xlsx](Apple_Equity_Research_Model.xlsx). All assumptions are on the sheet Inputs, with their origin. Every blue number can be changed.

| Sheet | Content |
|---|---|
| Inputs | Company figures, assumptions, weights |
| Financial Overview | Figures of the report and ratios |
| DCF | Five years of cash flow, terminal value, comparison with the report |
| DCF Sensitivity | Share price by cost of capital and growth |
| Comparable Multiples | Five peers to switch on and off |
| Valuation Summary | Target price and recommendation |
| Dashboard, Checks | Two charts; nine checks of the model against itself |

## Why model and report differ

- **DCF:** the [report](Equity_Research_Report.pdf) adds a rounded terminal value of $2,000B. Calculated from its own assumptions and discounted, it is $1,893B.
- **Peers:** the report does not say how it got to $185. That price equals 30 times earnings, Apple's own multiple; the three peers of the first workbook average 28 times.
- **Not stated in the report:** the weights and the historical P/E of 26.8. Both are derived from its results.

Not investment advice.
