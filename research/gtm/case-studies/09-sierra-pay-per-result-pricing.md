# 09 · Sierra and the price of a resolved support issue

**Public research snapshot • All research sources accessed December 30, 2026**

## Executive takeaway

Sierra gives a support leader a concrete purchasing question. What is it worth to have the agent finish this job on its own? The sales argument works best when both sides can independently verify completion. A customer leaving a chat may mean the answer worked, the customer gave up, or the customer switched to the phone. Only the first is a good candidate for a resolution fee.

“Pay per result” is shorthand for the idea associated with [Suprava Sabat’s Instagram post](https://www.instagram.com/p/DhShrrzyj4U/). The carousel could not be independently inspected here. The evidence below comes from Sierra, a founder interview and customer announcements. None establishes that pricing caused adoption, savings or customer satisfaction.

## How the offer developed

- **February 13, 2024.** [Sierra’s launch announcement](https://sierra.ai/blog/introducing-sierra) described agents already helping WeightWatchers members with tasks including membership management. The product could do work that a support team could count. The announcement gives operating results, without establishing what WeightWatchers paid.
- **December 10, 2024.** [Sierra’s pricing explainer](https://sierra.ai/blog/outcome-based-pricing-for-ai-agents) described agreeing on the qualifying outcome up front. Examples included a resolved conversation, a retained membership and an additional sale. It also described blended arrangements for tasks such as greeting and routing. This is a publication date, not evidence of the first contract.
- **September 11, 2025.** In [The Verge’s interview with cofounder Bret Taylor](https://www.theverge.com/decoder-podcast-with-nilay-patel/773904/sierra-ceo-bret-taylor-ai-agents-openai-bubble-interview), Taylor described the common support arrangement. The agent earns a fee for solving the caller’s or chat user’s issue autonomously. A transfer to a person is free under that arrangement.
- **June 3, 2026.** [Sierra’s retrospective](https://sierra.ai/blog/outcomemaxxing) acknowledged the extra work in contracting, accounting and operations. It identified two conditions for a good fit. The agent must have enough autonomy to finish the task, and both sides must be able to attribute the result to it.
- **December 7, 2026.** [Sierra’s executive guide](https://sierra.ai/learn/ai-for-cx) reaffirmed that the parties agree on criteria before launch and that **most** human escalations carry no charge. This qualification matters when reading the founder’s example.

## What triggers a bill?

The [public product overview](https://sierra.ai/product) and pricing materials describe a model. I found no standard public dollar rate, universal minimum spend, mandatory reopen window or automatic credit schedule in those materials. Third-party estimates are unsuitable as a Sierra quote. A buyer needs the actual order form and worked examples covering exceptions.

| Commercial unit | What increments the count | Consequence for one issue that takes two chats and a phone call |
| --- | --- | --- |
| Per incoming ticket | Each ticket created, regardless of success | One if all contacts share a ticket, potentially three if logged separately |
| Per conversation | Each metered interaction | Potentially three even if the issue remains open. Sierra cites routing as a possible use |
| Per autonomous resolution | Completion under the agreed criteria | Under a one-fee-per-issue rule, at most one. If a person must finish the job, normally zero resolution fees |
| Other agreed outcome | A specific event such as a retained membership | A chat ending is insufficient evidence that the member stayed |

The counts illustrate contract choices. A fee per *resolved* ticket could implement outcome pricing if resolution has a meaningful test. The word “ticket” alone says little about who bears the cost of failure.

**Example billing rule for a buyer to propose.** For a plan change, require permission, a successful update in the account system and an accurate confirmation of the new terms. Link contacts across channels by issue. Hold the fee provisionally for seven days and reverse it for a same-issue correction or human completion. An unrelated request should leave the fee intact. A request to talk to a person should always be honored. This is an illustrative rule. [Sierra’s technical support guide](https://sierra.ai/learn/ai-technical-support) recommends treating prompt repeat contact about the same problem as evidence of nonresolution, but that recommendation does not establish an invoice policy.

## What the reported numbers measure

| Source and date | Reported observation | What remains unknown |
| --- | --- | --- |
| [WeightWatchers at launch](https://sierra.ai/blog/introducing-sierra), February 13, 2024, and [customer story](https://sierra.ai/customers/weightwatchers) | Launch materials reported almost 70% of sessions handled and 4.6/5 customer satisfaction. The story describes nearly 70% first-week containment, meaning cases handled without a person, and satisfaction above 4.5/5. | These are related company accounts. Neither provides survey response rates, cross-channel reopen counts or invoice reconciliation. |
| [Singtel partnership announcement](https://sierra.ai/customers/singtel), March 4, 2026 | Shirley handled over 70,000 cases in six weeks. Separately, 73% of mobile and home troubleshooting cases were resolved without a customer care officer. | The troubleshooting subset’s size is unstated. Multiplying 73% by all 70,000 cases would use the wrong denominator. Neither number yields billed volume. |

## Who pays for mistakes?

The following is economic analysis of a pure resolution fee. Actual liability, service credits and remediation obligations depend on the agreement.

- **Vendor.** Failed attempts still consume model calls, tools and engineering support. A more expensive model can improve resolution yet reduce contribution if the added fees fail to cover the extra work. Blended charges can shift some cost back to the buyer.
- **Buyer.** Even a free escalation consumes staff time. The remaining queue may have harder cases, and fewer routine contacts may free capacity without reducing payroll. A mistaken change may require a refund, manual repair and trust recovery. Waiving a fee alone does not cover those costs.
- **End customer.** Repeating a story, waiting or struggling to cancel imposes real costs that the invoice misses. A retention incentive can reward friction. Preserve easy cancellation and human access, and monitor complaints and later reversals.

**Illustrative economics, with no Sierra price assumptions.** Suppose 1,000 eligible issues produce 600 accepted outcomes at a hypothetical $2 each. The vendor earns $1,200. At $0.90 in variable cost per attempted issue, $300 remains before fixed costs. At 400 accepted outcomes with unchanged costs, that becomes a $100 loss. The buyer’s lower second invoice may coincide with 200 more issues requiring staff. A low bill alone cannot establish savings.

For a comparable cohort, divide **all vendor charges + allocated setup and oversight + residual human work + correction costs** by **unique issues correctly resolved by any route**. Compare with the same calculation for the previous process. Report unresolved share alongside cost so abandoned cases stay visible.

## Transferable sales and measurement lessons

1. Start with one task whose completion leaves a reliable record. Bring a sample invoice and failed examples to the sales discussion. Have finance and support independently classify the same cases before agreeing on price.
2. Separate the win for the customer from the event that earns a fee. An appropriate escalation is good service. A “saved” membership may have renewed anyway. Use a comparison group to estimate incremental retention before assigning value to saves.
3. Agree on duplicate handling, reversals, incomplete evidence, dispute ownership and spending alerts. Track case mix and channel changes so an easier queue cannot masquerade as an improvement. Keep a usage option for useful work with shared credit.

## Small validation experiment

**Hypothesis.** Two reviewers can reproduce an outcome invoice for a narrow workflow while correctly excluding failures. This is a proposed test, not a reported Sierra pilot.

- Create 100 synthetic plan-change histories in a sandbox with mock account records. Include 50 valid completions, 20 handoffs, 10 abandoned chats, 10 failed updates and 10 apparent successes later corrected within seven days. Include cross-channel duplicates within those histories. No real accounts, customer contact, money movement or charges.
- Give two reviewers the same written rule and evidence, withholding the scenario labels. Ask each to produce a mock invoice. Compare both with the known account histories and with a simple count of incoming tickets.
- Require at least 95 of 100 matching reviewer decisions, zero false charges among the 50 ineligible histories, at least 48 of 50 valid completions recognized by each reviewer, and every requested handoff honored. Stop on any unauthorized change or suppressed escalation. Revise ambiguous rules and repeat with fresh cases.
- Stress-test buyer cost and vendor contribution at lower completion rates and higher retry costs. Passing establishes that the rule can be audited on these examples. Real demand, willingness to pay, error rates and savings remain untested.
