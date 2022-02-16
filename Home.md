Welcome to the kingbot wiki!

# 0.0

The **kingbot** Proof-of-concept started early October 2021 and within a month it was moving the _Break-even_ on the XTB exchange by:

1. grouping multi-order positions into "families",
2. listening for _Take-profit_ events,
3. moving the _Stop-loss_ for all orders in the family to slightly better than the entry.

We began trading with real money in December, the worst month.

# 1.0

Kingbot 1.0 is a rewrite of the code switching the execution engine from [Node.js](https://nodejs.org/) to [Deno](https://deno.land/). It started in December 2021. The plan is to have it in production come the spring with the following features:

* monitor [Telegram](https://telegram.org/) for _signals_,
* create orders on the exchange,
* move the Break-even.

With these features the bot can theoretically run fully-automatic.
