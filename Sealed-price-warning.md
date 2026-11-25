# The warning on sealed prices

On the sealed pages of Arbitrage, Reverse and Global, some prices are drawn in red. Hovering over one says:

> CAUTION - This price looks a bit off, the contents of this product have a very uneven distribution, and simulation or data may be wrong (IQR: ...)

## What it means

BAN simulates opening each product, thousands of times, and adds up what the cards inside are worth at TCG Low prices. The **IQR** (interquartile range) is the width, in dollars, of the middle half of those openings: a quarter of them are worth less than its bottom, a quarter more than its top.

A price is marked when that width is over **$150**. In a product like that, one opening can be worth hundreds of dollars more than the next, so an expected value says little about any one opening, and a mistake in the product's contents or in one expensive card's price moves it a lot.

The warning is about the product's simulated contents. It is not a claim that the store's price is wrong, and large products, such as a case, have a wide range simply because they hold more.

## Where it shows

* On **Global**, *only Stable* is on by default for sealed and hides these products. Turning it off shows them, marked.
* On **Arbitrage** and **Reverse**, they are always listed and marked.

## Where it does not

**TCG Median Sales**, the section of Arbitrage that compares a store with what a product recently sold for on TCGplayer, never carries it. The price there is the median of real sales, so how evenly a product's contents simulate has no bearing on it. Any other sealed section for the same product still carries the warning.
