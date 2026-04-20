Non-cash distributions are distributions, typically from ETFs, which are not issued as a cash dividend. They will often alter your ACB, but can also incur automatic capital gains.

Generally speaking, you will find Return of Capital on your `T3 Summary of Investment Income and Expense` issued by your broker. This may also have other distributions (which are actually favourable to your ACB, and could cancel out the RoC), but might not, and you may need to refer to the distributions info sheet for that year from your ETF provider.

# Entry Specification
Add a transaction entry in your CSV with one of the action names below, in addition to the symbol name, dates, and either an `amount/share` or `total amount` (always positive values) in your CSV. Do not provide the number of shares here, as it is automatically grabbed.

**Note:** Because distributions are generally universal events, you should not need to specify the `affiliate`. Specifying using `amount/share` will apply it universally to all your (non-registered) affiliates. Providing the distribution with `total amount` will apply *ONLY* to the 'Default' affiliate. *If you specify an affiliate*, the distribution will honour it, regardless of how you specified the amount.

# Supported Distribution Types

## Return of Capital
Return of Capital will **decrease** your ACB, which results in a higher capital gain when you sell. As a result, the CRA will be more interested in these. Conveniently, they usually end up on your T3, so you're less likely to miss them. However, they sometimes come coupled with other reinvested distributions which can partially or entirely cancel them out.

CSV action: `RoC`

## Reinvested Capital Gains Distributions
These are non-cash distributions which both **increases** your ACB, and incurs a taxable capital gain (which generally should show up on your T-Slip).

CSV action: `RiCGDist`

## Reinvested Dividends
These are non-cash distributions which only **increase** your ACB.

CSV action: `RiDiv`


## Capital Gains Dividend
These are non-cash distributions which **do not** impact your ACB, but incur a capital gain, which should end up on your T-Slip. These are therefore not essential to track on your ACB spreadsheet, but you may for completeness (the capital gain will be added to your total tally).

CSV action: `CGDiv`

# References and Resources
- [CRA Capital Dividends](https://www.canada.ca/en/revenue-agency/services/tax/technical-information/income-tax/income-tax-folios-index/series-3-property-investments-savings-plans/series-3-property-investments-savings-plan-folio-2-dividends/income-tax-folio-s3-f2-c1-capital-dividends.html)
- [acb.ca article: Reinvested Dividends](https://www.adjustedcostbase.ca/blog/calculating-adjusted-cost-base-with-reinvested-distributions-dividend-reinvestment-plans-drips/)
- [acb.ca article: Phantom Distributions](https://www.adjustedcostbase.ca/blog/phantom-distributions-and-their-effect-on-adjusted-cost-base/)
- [acb.ca article: Tax Breakdown Service for ETF’s and Trusts from CDSInnovations.ca](https://www.adjustedcostbase.ca/blog/tax-breakdown-service-for-etfs-and-trusts-from-cdsinnovations-ca/)
- [taxbase article: Fund Distributions](https://taxbase.ca/articles/fund-distributions-tax-adjusted-cost-base)