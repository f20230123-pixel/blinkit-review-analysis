# PRD: Instant approval for eligible returns (Blinkit)

Vikash Kushwaha · December 30, 2026

## Summary

Blinkit should approve low-risk return requests instantly, and give every other request a person's decision within 24 hours. The customer sends one set of photos, once.

This targets the largest problem area in 1,000 low-star Play Store reviews: a bad or missing item and no fix (36.9%). It worked if more in-window return requests are settled within 24 hours, without higher refund cost or misuse.

*This is an independent student project based on public reviews. It is not connected to Blinkit and uses no Blinkit internal data.*

## Problem and evidence

Customers who receive a bad item often can't get it returned, replaced or refunded, and their reviews have the highest one-star share of the three largest problem areas.

| Problem area | Reviews of 1,000 | One-star share |
|---|---|---|
| Bad or missing item, and no fix | 369 (36.9%) | 94% |
| Cost | 207 (20.7%) | 68% |
| Delivery | 181 (18.1%) | 82% |

- **Refused returns are the largest single theme**, with 155 reviews. In 88 of them, the second theme is a bad, missing or wrong item.
- **About 10 reviews clearly describe a broken promise:** a return or replacement was offered, then not honoured (for example R0155, R0284 and R0663).
- **Explaining a refusal is not enough.** In R0284, R0732, R0844 and R0962 the customer knew the reason and was still angry.
- **Proof is asked for even on cheap items.** In R0366 the customer was asked for a photo and a video for a ₹99 mouse.

**How the data was made:** 1,000 reviews were sampled at random from 3,392 usable 1–3 star reviews posted from Nov 30 to Dec 24, 2026. Gemini tagged them and matched hand labels on 38 of 50 (76%). The results describe unhappy customers who wrote a review, not all Blinkit customers.

## Who it is for

Customers who received a faulty, damaged or wrong item and ask for help within that item's return window.

**Goals**

- Keep the return promise shown to the customer
- Settle most in-window requests within 24 hours
- Ask for proof only once

**Not in this version**

- Missing items: there is nothing to return, and photos can't prove it
- Order cancellations
- Items sold as "no return"
- Quality checks during packing, which can follow later for risky items only

## Why this fix

Instant approval came second on RICE, and was chosen because it doesn't slow delivery.

| Fix | Reach (reviews) | Impact | Confidence | Effort (person-weeks) | Score |
|---|---|---|---|---|---|
| Packing checklist | 264 | 2 | 50% | 8 | 33 |
| **Auto-approve promised returns** | 65 | 3 | 50% | 6 | **16** |
| Open-box delivery for electric items | 40 | 3 | 50% | 6 | 10 |
| Guided photos, submitted once | 25 | 1 | 80% | 3 | 7 |
| Return rule shown before ordering | 25 | 0.5 | 50% | 1 | 6 |
| Choice after a second bad item | 9 | 3 | 50% | 3 | 4.5 |

The packing checklist scored highest, but RICE doesn't count the delay it adds to every order. Fast delivery is Blinkit's main promise, and late delivery is already the main complaint in 91 of the 1,000 reviews. The checklist's reach is also a maximum, because staff can't spot a sealed item that doesn't work.

Instant approval keeps the return promise and rebuilds trust without touching delivery time. Reach comes from the reviews; impact, confidence and effort are estimates.

## How it works

A request that passes every limit is approved at once. Failing a limit never means automatic refusal: a person checks it using the same photos.

```mermaid
flowchart LR
  A[Report the item<br/>and the problem] --> B[Guided photos,<br/>sent only once]
  B --> C{Passes every<br/>limit?}
  C -- yes --> D[Approved instantly:<br/>refund starts, then pickup]
  C -- no --> E[A person decides<br/>within 24 hours]
  E -- yes --> F[Approved:<br/>pickup, then refund starts]
  E -- no --> G[Refused,<br/>with a clear reason]
```

Once approved, the customer chooses a refund or a replacement.

![Mock screens of the main flow](mockups/return_flow.png)

### Limits for instant approval

| Limit | Rule | Misuse it catches |
|---|---|---|
| Return window | Within the item's own window | Using an item, then returning it |
| Price | Whole request below ₹500 | Caps the loss from a false claim, including several items claimed together |
| Past returns | Fewer than 3 in the last 30 days | Repeat claims |
| Serial number | Must match, if the item has one | Swapping in an old item |
| Photos | One guided set, submitted once | Claiming damage that isn't there |

Blinkit's [FAQ](https://blinkit.com/faq) (read on Dec 30, 2026) gives 24 hours for electronics, home and fashion items and 72 hours for groceries. Five reviews describe items sold with a 7-day replacement window (R0155, R0284, R0663, R0773 and R0962), so the item page's window is used when the two differ.

### Pickup rules

**A missing tag or box never cancels help for a faulty item.** In R0732 and R0906, returns were refused over a tag. Before submitting, the app lists what to keep ready: the item, its parts, and the tag and box if the customer still has them.

| What the rider finds | What happens |
|---|---|
| Right item, but tag or box missing | Collected as normal, with a note |
| Main part missing, such as a charger | Collected, then a person decides within 24 hours |
| Different item, or serial number doesn't match | Not collected; a person decides within 24 hours |
| Customer not available | Pickup is tried twice more, then a person decides |
| Food or hygiene item | No pickup needed |

- **Approved instantly:** the refund has already started and is not taken back. If the pickup fails a check, that customer's next requests go to a person.
- **Approved by a person:** the refund starts once the rider collects the right item, so costlier items are checked before money is paid. If no pickup is needed, it starts at approval.

## Requirements

1. Show the item's return window and time left on the order page.
2. Let the customer pick the item and the problem: faulty, damaged or wrong.
3. Show which photos to take, with an example of each.
4. Check all limits automatically and show the result on the same screen.
5. For a request sent to a person, show the time by which the customer will get an answer.
6. Give the reviewer the photos, order details and the limit that failed, so nothing is asked for twice.
7. Offer a refund or a replacement after approval, and book the pickup if one is needed.
8. Give a clear reason for any refusal, and one way to ask for a second look.
9. Let the team change the price and past-returns limits without an app update.

### Edge cases

| Case | Handling |
|---|---|
| Wrong item was sent | Photo is compared with the order; the serial number limit doesn't apply |
| Item has no serial number | That limit is skipped |
| Three or more returns because Blinkit sent bad items | A person decides; the customer is not refused for the count alone |
| Photo is unclear | The app asks for a retake before submission, not afterwards |
| Replacement is also bad | Customer can choose a refund straight away |
| Replacement is out of stock | Refund is offered |
| No decision after 24 hours | Request moves to the top of the queue, and the customer is told |
| Item also has a brand warranty | Blinkit handles it within the return window; the customer isn't sent to the brand, as in R0962 and R0979 |

## Metrics

**Main metric:** of all return requests made within the item's return window, the % settled within 24 hours of the request.

**Settled means both of these are true:**

1. The customer has a final decision, approved or refused.
2. If approved, the next step has started: the refund is started, or the replacement or pickup is booked.

"Request received" and "under review" don't count. Money reaching the customer's bank is not part of the definition, because the bank controls that time.

| Also tracked | Why |
|---|---|
| % of in-window requests refused | Fast refusals would also raise the main metric |
| Refund cost per 1,000 orders | Easy approvals could cost too much |
| % of pickups with a different item or mismatched serial number | Shows suspected misuse |

## A/B test

The test checks whether the new flow raises requests settled within 24 hours from 40% to 50%. The 40% starting point is a guess, to be replaced with Blinkit's real figure.

- **Groups:** customers are split at random, half on today's process and half on the new flow. Each customer stays in one group.
- **Counted:** each customer's first in-window request during the test.
- **Size:** about 390 requests per group (5% significance, 80% power).
- **Length:** at least 2 weeks, so weekdays and weekends are both covered, even if the size is reached sooner.

| Result | Decision |
|---|---|
| Main metric rises significantly, and all other measures stay within limits | Launch in stages |
| Main metric rises, but refund cost is up more than 10% or misuse rises | Lower the price limit and test again |
| Main metric rises, but refusals are up more than 2 percentage points | Review the refusals before any launch |
| No significant rise | Don't launch; find where requests are getting stuck |

The 10% and 2-point limits are assumptions. 390 per group is sized for the main metric only, so refund cost and misuse need watching for longer during the staged launch.

## Risks and assumptions

| Risk | Response |
|---|---|
| People learn the ₹500 limit and make false claims below it | Past-returns limit, pickup checks, and limits the team can change quickly |
| Many electronics may cost ₹500 or more, so few of them would get instant approval | They still get a decision in 24 hours; open-box delivery can follow later |
| Reviewers can't keep up with 24 hours | Start in one city and match staff to the number of requests |
| Pickups take riders away from deliveries | Collect during a later delivery nearby where possible |

**Assumptions, not Blinkit data:** the ₹500-per-request and 3-return limits, 24 hours for a decision, two more pickup tries, all impact, confidence and effort scores, the 40% starting point and the A/B decision limits.

### Open questions

- Does Blinkit record serial numbers when it packs an item?
- Which items get the 24-hour window in the FAQ, and which get 7 days?
