# 02 · Calendly and the invite-as-ad model

**Research snapshot and source access date — December 30, 2026**

## Executive takeaway

A Calendly link lets someone try the receiving end of a scheduling tool while accomplishing something they already want to do. The host gets a meeting. The guest gets a choice of available times without needing an account. The distribution loop closes only when a guest becomes a host and shares a link with another person.

The strongest public evidence for the loop's importance is a **70% share of signups** reported by then-chief product officer Annie Pearl in February 2023. The denominator was everyone signing up. The interview leaves open how many people who received a link became active hosts and how many would have signed up anyway. [Interview at 25:21](https://www.youtube.com/watch?v=-tUIGpgmsZw&t=1521s) · [Transcript](https://ulisten.ai/channels/lennys-podcast/behind-the-scenes-of-calendlys-rapid-growth-annie-pearl-cpo_-tUIGpgmsZw/transcript)

“Invite-as-ad” is shorthand for the idea associated with [Suprava Sabat’s Instagram post](https://www.instagram.com/p/DhShrrzyj4U/) dated December 23, 2026. The post could not be independently retrieved on the access date. The account below relies on public product documentation and interviews. The proposed measurements and pilot are independent analysis.

## How the loop emerged

- **2013 — A customer discovered a working prototype.** Founder Tope Awotona recalls that the development firm showed the product to a prospective client. That education software company adopted it to schedule onboarding with schools. Some schools then used it for their own appointments, possibly IT support sessions. The founder was tentative about the second use case. The initial demonstration explains how a first host arrived. The schools switching roles illustrates how subsequent hosts could arrive. [Awotona on Masters of Scale, December 10, 2026](https://mastersofscale.com/how-calendly-built-a-3-billion-business-on-its-own-terms/)
- **Early pricing — Free use preceded the strategy.** In the same interview, Awotona describes a planned 14-day trial followed by mandatory payment. Billing was unfinished when money ran short. Seeing the product spread while free made him reconsider cutting off unpaid hosts. This is a retrospective account of a decision, with no controlled estimate of the effect of free access.
- **May 29, 2019 — The team described what it measured.** Product leader Oji Udezue discussed tracking invitations, acceptance and invitees becoming users separately. He also distinguished product distribution from network effects. His account gives no numeric viral coefficient or full counting rules. [Udezue’s edited interview](https://ojiudezue.medium.com/how-calendly-harnesses-plg-and-virality-for-growth-f55c2cd361b)
- **October 15, 2020 — Calendly reported broad reach.** The company said more than 10 million people worldwide used Calendly each month. The release also highlighted remote work and video integrations, both plausible contributors to demand. [Company announcement](https://calendly.com/newsroom/press-release/ranked-number-97-fastest-growing-company-in-north-america-on-deloittes-2020-technology-fast-500-for-second-consecutive-year)
- **February 26, 2023 — Individual adoption and sales coexisted.** Pearl described solo users bringing in teammates. Team leads sometimes contacted Calendly, and evidence of product use could also prompt a sales conversation about a wider rollout. Acquiring the first user and selling across an organization were distinct steps. [Lenny’s Podcast episode](https://www.lennysnewsletter.com/p/behind-the-scenes-of-calendlys-rapid)

## What the recipient experiences

1. **A host offers times.** The host sets availability and shares a booking link. The link can travel in an existing conversation. A copied link alone tells us little about who received or opened it. [Scheduling FAQ](https://calendly.com/help/scheduling-faq)
2. **A guest completes a real task.** The guest chooses an available slot and normally supplies a name and email address. A guest can book without a Calendly login and later use confirmation links to reschedule or cancel. This lets the guest judge the experience before deciding whether they want to host. [Booking form defaults](https://calendly.com/help/advanced-booking-form-features) · [Guest access](https://calendly.com/help/scheduling-faq)
3. **The guest may recognize a recurring problem of their own.** Someone who coordinates interviews, consultations or onboarding may see a use for the same workflow. Recognition of the vendor varies. Calendly offers branding removal and custom confirmation destinations, so a completed booking cannot automatically count as a recognizable brand impression. [Plan comparison](https://calendly.com/pricing)
4. **A new host can repeat the process.** At the snapshot date the free plan supports one event type, one calendar connection and one-on-one scheduling. A former guest can offer their own appointment without purchasing a seat. Paid features such as multiple calendars and automated reminders can become relevant later. [Calendly pricing](https://calendly.com/pricing)

Consider a hypothetical recruiter who sends a link to a candidate. The candidate books successfully but rarely organizes meetings. The host gained value and the chain ends. A hiring manager who receives the same link and later uses a personal scheduling page for interviews creates another generation of exposure. The difference is how often the recipient has reason to take the other role.

## What counts as growth

| Mechanism | Observable distinction |
| --- | --- |
| Product-led virality | The sender wants to schedule. The guest uses the product to book, then adopts it for a new audience. |
| Referral | Someone explicitly recommends the service or asks another person to join. A reward is optional. A booking alone establishes neither endorsement nor a recruitment request. |
| Paid acquisition | A business purchases placement or traffic. A host acquired through an ad can subsequently generate organic invitations. Credit for those steps can overlap. |
| Network effect | Existing users gain more utility as others join. Guest booking already works without membership, so link propagation by itself does not demonstrate that effect. |
| Account expansion | A team adds seats or adopts a shared contract. This can follow the first booking experience and involve a salesperson. |

**Read the published numbers separately.** The [2020 monthly reach figure](https://calendly.com/newsroom/press-release/ranked-number-97-fastest-growing-company-in-north-america-on-deloittes-2020-technology-fast-500-for-second-consecutive-year) gives no host/guest split or deduplication method. [Pearl’s 2023 figure](https://www.youtube.com/watch?v=-tUIGpgmsZw&t=1521s) describes signups attributed to the loop divided by all signups. The reporting period, attribution window and treatment of multiple touchpoints were undisclosed in that exchange. Multiplying those figures would mix years, populations and units. Neither supplies acquisition cost, revenue contribution or incremental lift.

For a fresh study, count **new active hosts per originating host**. Fix a cohort of active hosts, count distinct first-time guests who book with them over 30 days, then allow each guest 30 days to receive a first booking as a host from someone else. Divide these new hosts by the starting host count, including hosts who produced none. Assign overlapping guests once to their earliest eligible booking. Report time to first hosted booking and repeat hosting separately. This proposed measure misses guests who adopt without booking and can credit preexisting intent. It cannot establish causality alone.

## Transferable lessons and failure modes

- **Find workflows where participants switch roles.** A designer who comments on a shared proof might later send a proof to a client. A consumer receiving a shipping receipt may never need to run a shipping operation. Compare adoption by use case before optimizing link volume.
- **Make the first interaction useful on its own.** A full calendar, confusing time zones or unnecessary form fields can turn a demonstration into evidence against the product. Offer an alternative way to arrange time and avoid making signup part of booking.
- **Check for saturation.** Recurring appointments with the same people can increase usage while reaching few new potential hosts. Track unique guests, their first hosted bookings and subsequent retention.
- **Protect trust.** A bare scheduling link can shift work onto the recipient. Give context, allow a reply with alternative times and honor host branding choices. An address supplied for confirmation is no invitation to send marketing.

## Small validation experiment

**Question.** Does a discreet invitation to create a booking page after confirmation help guests become hosts? This tests one prompt. Both groups already experience the core workflow.

1. Pilot with a small group of consenting hosts and consenting first-time adult guests for two weeks. Use only naturally occurring bookings. Before assignment, explain the measurement and allow participation to be declined without affecting booking.
2. Randomly assign each eligible guest once, equally across groups, after booking succeeds. Keep the usual confirmation, calendar controls and branding identical. Add one optional “Create your own booking page” link below the controls in the treatment group. Leave the control unchanged.
3. Use a temporary first-party study identifier with permission. Record assignment, voluntary setup and first valid hosted booking within 30 days. Exclude self-tests. Collect no meeting content or contact lists, send no follow-ups and delete individual study records after aggregation.
4. **Primary outcome** is the fraction of all assigned guests in each arm who receive a booking from another person as a new host within 30 days. Report counts, absolute percentage-point difference and a 95% confidence interval. Treat clicks and setup as diagnostic measures. Check access to calendar controls, cancellations and complaints. Booking completion occurred before assignment and cannot measure the prompt’s effect.
5. **Decision rule.** Stop if the prompt obstructs confirmation or creates a privacy issue. Advance to a larger test only if the observed hosting rate improves without evidence of worse guest experience. A small pilot with sparse events or wide intervals is inconclusive. Set a minimum worthwhile lift and sample size before making any rollout decision.
