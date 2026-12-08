# Excel vs. Graphify

| Method | Tokens per question | Answer |
|---|---:|---|
| Direct Excel | 47958 | Full. Returned the verified top five and their rates. |
| Two Graphify queries | 50735 | Partial. The queries ran, but their outputs lacked the country-level figures needed to calculate the ranking. |
| One-time build of both graphs | Unreported | Both cost.json files mark token usage as unreported. |

The measured difference (Excel minus Graphify) was -2777 tokens. If Graphify saves tokens per question, divide the one-time build cost by the per-question savings to find the break-even point. The build cost is unknown, so an exact break-even cannot be calculated. If Graphify uses at least as many tokens per question as Excel, there is no token break-even with a positive build cost.

For this ranking, I would use direct Excel because it returned all five verified rates. I would consider building a graph for repeated questions if its queries retrieve the numerical evidence needed to answer them. I would record the build cost and check answer completeness before using token savings to choose a method.
