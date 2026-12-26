# AI Cost Calculator

**Will this AI pay for itself?** Enter a task you'd hand to AI and see what it costs each month, what it saves, and when you break even.

**[Try the calculator](https://kara-giacose.github.io/ai-cost-calculator/)**

## Why it's useful

AI pricing is listed per million tokens, which makes it hard to tell what a real project will cost. This page turns token prices into a monthly budget, then adds the costs people often forget: setup, hosting, and someone to check the AI's work.

## A worked example

A store gets 10,000 customer messages a month. These are example numbers, not a real company's.

| Monthly item | Amount |
|---|---|
| Input tokens: 15 million at $3 per million | $45 |
| Output tokens: 4 million at $15 per million | $60 |
| Hosting | $100 |
| Human checking: 20 hours at $50 | $1,000 |
| **Total cost** | **$1,205** |

Each message takes a person 4 minutes at $25 an hour, and setup costs $6,000 once.

| Case | Messages AI fully handles | Saved per month | Left after costs | Pays for itself in | After 12 months |
|---|---|---|---|---|---|
| Worst | 10% | $1,667 | $462 | 13.0 months | -$460 |
| Expected | 40% | $6,667 | $5,462 | 1.1 months | $59,540 |
| Best | 60% | $10,000 | $8,795 | under 1 month | $99,540 |

**The takeaway:** in this example, tokens are only 9% of the monthly cost. How often the AI finishes the job matters far more.

## Worst, expected, and best case

The share of tasks AI can finish on its own is usually the biggest guess, so the calculator asks for three and shows the results side by side. Only that share changes between cases. Costs such as setup and human checking stay the same, so raise them yourself to test a tougher worst case.

A chart shows the running total for each case over 24 months. Every line starts below zero by the setup cost, and the AI has paid for itself once the line crosses the break-even mark.

## How the math works

- **Token cost** = tasks × tokens per task ÷ 1,000,000 × price per million
- **Total cost** = token cost + hosting + human checking
- **Savings** = tasks × share AI fully handles × minutes per task ÷ 60 × hourly cost
- **Left over** = savings − total cost
- **Payback in months** = setup cost ÷ left over
- **Break-even rate** = total cost ÷ savings if AI handled every task

## Where prices come from

Each time the page opens, it loads current prices from [LiteLLM's public price list](https://github.com/BerriAI/litellm), which is kept up to date by its community. No account or API key is needed. If the list can't load, the page uses prices saved on December 25, 2026, and says so. You can also type in your own.

## Limits

- Results are estimates, not financial advice. Confirm prices on the AI company's own pricing page.
- Discounts, long-prompt surcharges, and built-in tool fees aren't included.
- Back-and-forth chats cost more than the calculator shows unless you raise the input tokens, because earlier messages are sent again.
- Time saved becomes money only if it's put to good use.

## How it was made

One HTML file, with no installation needed. Built with help from Claude.
