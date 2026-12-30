# 10 · Exa and the expansion rep model

**Executive takeaway.** Exa’s revenue chief describes a sales job that continues after a developer starts using the search API. A seller can help improve an existing workload, find another team with a similar need and negotiate capacity once demand is predictable. Exa’s hiring materials assign this work jointly to technical staff and account executives. The strongest evidence supports **expansion as a responsibility**. A dedicated expansion-only sales force, an automatic usage threshold for routing leads and a measured lift from those reps remain unverified.

**Claim and scope.** The starting point is the expansion-rep characterization associated with [Suprava Sabat’s December 23, 2026 Instagram post](https://www.instagram.com/p/DhShrrzyj4U/). The slide itself was inaccessible during research, so this is a question tested against independent public materials, without attributing exact wording to the author. All sources below were consulted on December 30, 2026. Prices and job descriptions are snapshots.

## How the opportunity developed

| Date | What the public record establishes | Why it matters |
| --- | --- | --- |
| Early 2023 | In a [May 2026 retrospective](https://exa.ai/blog/announcing-series-c), co-founder Will Bryk dates the search API announcement to early 2023. | Developers could integrate search into applications. Each application's own growth could generate more requests. |
| January 2024 | [Bryk announced the rename from Metaphor to Exa](https://exa.ai/blog/announcing-exa) and introduced highlights for extracting relevant passages. He described customers building paper assistants, lead research bots and education tools. | These are distinct uses for one underlying service. The list alone tells us nothing about how many uses any one customer adopted. |
| May 2026 | [Exa reported](https://exa.ai/blog/announcing-series-c) more than 5,000 companies using the product. | This counts companies using Exa. The announcement provides no split between paying customers and free users. |
| October 2026 | [Bryk reported](https://exa.ai/blog/100m-run-rate) more than $100 million in annualized revenue. The [Account Executive posting](https://jobs.ashbyhq.com/exa/93317180-34e0-45ff-84a3-d5bca4d7f7ae) also places the milestone of two billion searches per month in October. | Annualized revenue extrapolates a current pace. Exa does not specify the calculation window or how much was contractually guaranteed. Searches measure activity and can include requests at different prices. Neither figure isolates sales impact. |
| October 27, 2026 | [Chief Revenue Officer Marcus Holm explained the approach on GTMnow](https://gtmnow.com/gtm-211-search-for-ai-agents-exa-marcus-holm/) at 10:29–11:37 and 15:29–17:01. | This is direct testimony about seller responsibilities and incentives. It dates the public explanation, leaving the rollout date unknown. |

## What a seller can actually do

1. **Let the developer evaluate search.** [Exa’s pricing](https://exa.ai/pricing) gives Starter accounts $10 in free credits each month. At the listed Lite rate of $4 per 1,000 requests, that covers up to 2,500 Lite searches. Developer accounts use prepaid credits without a minimum spend. A working prototype can therefore precede a procurement conversation.
2. **Understand the workload.** Holm describes looking at adoption patterns, suggesting ways to optimize queries and connecting users with relevant examples from other teams. A seller might help reduce the number of calls needed per successful task. That could lower the bill immediately and still make production deployment worthwhile.
3. **Help with implementation.** Exa’s [Forward Deployed Engineer, NYC](https://jobs.ashbyhq.com/exa/c542d672-691c-46c1-9741-856d66f2c2ea) posting pairs engineers with account executives to identify additional teams, products and commitments. The [FDE Lead, NYC](https://jobs.ashbyhq.com/exa/c53331ce-f70f-420f-ab42-08c6428ead93/) posting lists weekly measures including time to production, consumption growth, retention and expansion revenue. The [Account Executive](https://jobs.ashbyhq.com/exa/93317180-34e0-45ff-84a3-d5bca4d7f7ae) brief also emphasizes entering new verticals. Hiring descriptions show intended duties, with no assurance that every territory operates identically. The Ashby pages require JavaScript, so these details rely on indexed copies of Exa’s postings.
4. **Offer a commitment when it solves a customer problem.** In the [interview](https://gtmnow.com/gtm-211-search-for-ai-agents-exa-marcus-holm/), Holm describes different commission rates for initial business, pay-as-you-go consumption and committed revenue. He favors predictable commitments and continued seller involvement. [Enterprise pricing](https://exa.ai/pricing) offers volume discounts, custom rate limits and service agreements. Public sources supply neither a commission schedule nor the proportion of customers that commit.

**Where usage signals fit.** The [Revenue Insights Manager posting](https://jobs.ashbyhq.com/exa/e6932b63-4df5-4cd9-85f1-db5079219d34/) calls for analysis of usage growth, contraction and revenue concentration by cohort. That supports using consumption data to understand accounts. It leaves open whether a seller receives an alert, how accounts are prioritized and whether a human reviews signals before contact.

## Two ways an account can grow

**Documented product example.** [Exa’s Aaru case study](https://exa.ai/customers/aaru) describes Search for retrieving evidence and Snapshot for limiting evidence to a historical cutoff when testing simulations. Aaru had spent roughly 300 engineering hours in January 2026 building a cutoff solution. The case reports a fivefold reduction in language-model spending within the filtering step with Snapshot. That saving concerns one component of Aaru’s pipeline. The story does not establish purchase order, account revenue or who suggested the second product.

**Illustrative counterexample.** Suppose a customer’s app grows from 100,000 to 200,000 billable Lite searches monthly. At list prices before credits or discounts, spending goes from $400 to $800 with no seller involvement. Alternatively, a second team could double its completed tasks while better caching keeps total requests flat. Revenue alone would credit the first event and miss the customer value in the second.

The most plausible alternative to a specialist-rep explanation is **organic workload growth alongside joint technical and commercial support**. Exa could benefit from rising demand for agents even if its sales process never changed. To separate the effects, compare similar eligible accounts with and without an incremental offer of help. Simply comparing contacted customers with everyone else would favor sellers if they select accounts already growing fastest.

## What to borrow and where it fails

- **Agree on a useful outcome first.** Track successful tasks, latency and cost per success. A sudden increase in calls can reflect retries, a benchmark or a bug. Resolve incidents before considering commercial follow-up.
- **Give the customer one coordinated point of contact.** Let an engineer validate the integration and an account executive explain terms. Duplicate outreach across teams can undermine trust.
- **Separate consumption, commitments and retention.** Track actual billed usage separately from contracted minimums. Net dollar retention compares revenue from the same starting customer cohort at the end and start of a period, including expansion, contraction and churn. Exclude new customers and use comparable windows. No Exa retention rate or seller-attributable expansion percentage was established here.
- **Check the economics.** An engineer-intensive deployment may cost more than the incremental gross profit. Customers with irregular workloads may be better served by flexible pricing.

## Small validation experiment

This proposed pilot tests the value of offering implementation help. It requires no change to sales staffing.

1. Recruit 40 consenting organizations with a live integration, four weeks of steady activity and an interest in testing a second workload. Exclude active incidents. Use only approved account-level counts and customer-selected goals. Collect no raw queries or personal usage histories.
2. Pair accounts by baseline volume and recent growth. Randomly offer one in each pair a single optional 30-minute technical review now. Offer the other the review after six weeks. Keep normal support, prices and safety notices identical. Permit opt-out at any time.
3. Before assignment, define a second workload with each participant and record its cost and quality targets. Count success when the customer confirms the workload is live and meets those targets in both weeks five and six. Compare the share of **all assigned accounts** succeeding in each group, including those that decline the review. Report counts, percentage-point difference and uncertainty.
4. Track staff time, cost per successful task, unexpected bills and complaints. Pause for any privacy incident or unexpected charge attributable to the pilot. A reasonable advance criterion for a larger test is at least three extra successful launches among the 20 offered early help, no increase in median cost per successful task and no unresolved harms. This is a proposed screening rule, not an Exa benchmark. With 20 accounts per arm, a few outcomes can reverse the result. Verify persistence and incremental gross profit in a larger trial before hiring.
