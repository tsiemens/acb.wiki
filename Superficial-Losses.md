In general, superficial losses occur when selling at a loss within 30 days of a purchase of the same stock or an identical property, unless you do not hold any of that share at the end of the period.

For more detailed information, here are a few resources:
- [Income Tax Act](https://laws-lois.justice.gc.ca/eng/acts/I-3.3/section-54.html)
- [Identical Properties](https://www.canada.ca/en/revenue-agency/services/tax/individuals/topics/about-your-tax-return/tax-return/completing-a-tax-return/personal-income/line-12700-capital-gains/shares-funds-other-units/identical-properties.html)
- [www.adjustedcostbase.ca/blog/what-is-the-superficial-loss-rule](https://www.adjustedcostbase.ca/blog/what-is-the-superficial-loss-rule/)

Depending on how many shares you buy, or how many you have remaining, you may also only suffer a "partial" superficial loss, which is also automatically determined, and shown as a fraction of your sold shares.

Some information on partial claims can be found here:
[www.adjustedcostbase.ca/blog/applying-the-superficial-loss-rule-for-a-partial-disposition-of-shares](https://www.adjustedcostbase.ca/blog/applying-the-superficial-loss-rule-for-a-partial-disposition-of-shares/)

# Superficial Losses and Multiple Affiliates/Registered Accounts
Purchases of the same security by other affiliated persons or in your registered accounts can produce superficial losses. If all re-purchased shares are in a registered account, then the loss of the sold shares is permanently forfeited.

In "basic" cases where all repurchased shares within the superficial loss period (30 days before and after the sale) are by a single affiliate (all shares were purchased by your unregistered accounts OR your registered accounts OR some other affiliated person), the acb program will automatically generate an ACB adjustment, increasing your cost basis and deferring or forfeiting the loss.

However, in cases where you have repurchased shares within the superficial loss period in several affiliates, acb will produce an error, requesting that the superficial loss be manually specified (it will suggest what it is, to help you out), as well as manually allocate the adjusted-cost basis yourself in the correct affiliate(s).

# Manually Specifying Superficial Losses
As of the release following v0.22.08 (version number TBD), you can manually specify/override superficial losses and ACB adjustments. This may be required in some scenarios involving multiple affiliates, or you may encounter scenarios where your tax advisor suggests some less-obvious adjustments.

To do this, your transaction CSV file will need an additional column titled `"superficial loss"`. For your losing Sell transaction, add a **negative** loss value in this column **in CAD**. This value will be subtracted from your capital gain (loss). If you add this value, the acb program will then skip automatic generation of an adjusted-cost basis adjustment for this superficial loss, and rely on you to specify this yourself.

This ACB adjustment will look like this, with the total adjustment being shares * amount/share. Typically it should be equal to your superficial loss.

security | trade date | settlement date | action | shares | amount/share | currency | exchange rate | commission | affiliate | memo | superficial loss
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
FOO | 2019-04-08 | 2019-04-10 | SfLA | 1 | 123.45 |   |   |   |   |   |  

Note that the currency for SfLA entries are **always** in CAD

For the sake of sanity/safety, the acb program will verify that this value is equal to the actual calculated superficial loss, and emit an error if they do not match. This is useful in scenarios where you are not making changes to the superficial loss, but need to make specific ACB adjustments with that deferred loss.

If you need to disable the check, such as when the detected superficial loss value is not correct for whatever reason, you can terminate your superficial loss value in the Sell transaction with an exclamation mark. eg. `"-123.45!"`.

# Caveats / Things To Watch Out For
## Identical Properties
As mentioned above, disposition of an "identical property", such as ETFs tracking the exact same index, or an ETF which only owns a single other fund or stock, can cause superficial losses in one property when repurchasing in the other.

The acb program cannot detect these currently, so it is up to you to manually add your superficial losses and ACB adjustments into your transactions. This is not possible (at least not nicely) in versions v0.22.08 and earlier.