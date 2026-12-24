# Equity research: Apple Inc. (AAPL)

What is an Apple share worth? Three methods in an Excel model built from formulas, and a [three-page report](Equity_Research_Report.pdf). Student work; prices and company figures are those of June 2025.

| Method | Weight | Now | June 2025 |
|---|---|---|---|
| Discounted cash flow | 30% | $150 | $155 |
| Peer P/E | 40% | $174 | $185 |
| Historical P/E | 30% | $165 | $165 |
| **Target price** | | **$164** | **$170** |

**The result.** All three values are below the share price of $190. The recommendation is hold, as long as a target up to 15% below the price counts as hold. With a limit of 10% it would be sell.

**What it depends on.**
- 80% of the DCF value is terminal value. The price of $190 would need 4.2% growth forever, instead of 3%.
- The choice of peers moves the target from $158 (median of three) to $191 (average of five, including Nvidia at 70 times earnings).

## Using it

Open [Apple_Equity_Research_Model.xlsx](Apple_Equity_Research_Model.xlsx). All assumptions are on the sheet Inputs, with their origin. Every blue number can be changed.

| Sheet | Content |
|---|---|
| Inputs | Company figures, assumptions, weights |
| Financial Overview | Company figures and ratios |
| DCF | Five years of cash flow, terminal value, comparison with the first version |
| DCF Sensitivity | Share price by cost of capital and growth |
| Comparable Multiples | Five peers to switch on and off |
| Valuation Summary | Target price and recommendation |
| Dashboard, Checks | Two charts; nine checks of the model against itself |

## What changed since the first version

The [first version](https://github.com/Jaskaraniit/Equity-Research-Model-/blob/0b5e42c8cf8e5b2c5484470f943ad5d33f9ff7b6/Equity_Research_Report.pdf) of June 2025 had a target of $170.

- **DCF:** it added a rounded terminal value of $2,000B. Calculated from the same assumptions and discounted, it is $1,893B.
- **Peers:** its $185 equals 30 times earnings, which is Apple's own multiple. The three peers used average 28 times.
- **Assumptions without a source:** the weights and the historical P/E of 26.8. Both are derived from the results of the first version, which did not state them.

Not investment advice.
