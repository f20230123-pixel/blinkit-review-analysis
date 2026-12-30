# Blinkit Review Analysis & Product Proposal

I analysed 1,000 low-star Play Store reviews of Blinkit, found the biggest complaint, compared six fixes, and wrote a PRD for one: **instant approval for low-risk returns**.

**Read:** [PRD](PRD.md) · [Mock screens](mockups/return_flow.png) · [Data](data) · [Notebooks](notebooks)

![Four mock screens: report the problem, take guided photos once, approved instantly, or checked by a person](mockups/return_flow.png)

*Independent student project using public reviews. Not connected to Blinkit. The screens are my own concept, with made-up items and prices.*

## What I found

**The biggest problem is a bad or missing item with no fix.** It is the largest area and has the highest one-star share of the three.

| Problem area | Reviews of 1,000 | One-star share |
|---|---|---|
| **Bad or missing item, and no fix** | **369 (36.9%)** | **94%** |
| Cost | 207 (20.7%) | 68% |
| Delivery | 181 (18.1%) | 82% |

- Refused returns are the largest single theme, with 155 reviews. In 88 of them, the second theme is a bad, missing or wrong item.
- Five reviews describe items sold with a 7-day replacement window where the customer was still refused or sent elsewhere.
- In two reviews, a return was refused over a tag. One customer says the item arrived without one.

## What I chose, and why

I scored six fixes with RICE. The packing checklist came first (33) and instant approval second (16).

**I chose instant approval anyway.** RICE doesn't count the delay a checklist adds to every order, and fast delivery is Blinkit's main promise. Instant approval keeps the return promise without slowing delivery. A quick check of risky items can come later. All six scores are in [rice_scores.csv](data/rice_scores.csv).

## The proposal

1. The customer reports the problem and takes one set of guided photos, once.
2. The app checks five limits: return window, request below ₹500, fewer than 3 returns in 30 days, matching serial number (if there is one), and photos.
3. If every limit is passed, the return is approved instantly. If any fails, a person decides within 24 hours using the same photos.

**Main metric:** of all return requests made within the item's return window, the % settled within 24 hours. I also track the % refused, refund cost per 1,000 orders and suspected misuse, because fast refusals or easy approvals could make the main metric look good.

**A/B test:** about 390 requests per group to detect a rise from 40% to 50% (5% significance, 80% power). The 40% is a guess, because I have no Blinkit data.

## How I did it

1. **Collected:** 5,845 reviews with 1–3 stars, from Nov 30 to Dec 24, 2026. After removing duplicates and reviews under 5 words, 3,392 were left, and I sampled 1,000 at random.
2. **Built the themes:** I read 40 reviews, grouped the complaints and fixed 14 themes.
3. **Labelled by hand:** I labelled 50 other reviews before running the AI.
4. **Tagged:** Gemini 3.5 Flash-Lite gave each of the 1,000 reviews a main theme and an optional second theme.
5. **Checked:** Gemini's main theme matched my label on 38 of 50 reviews (76%), or 41 of 50 (82%) counting its second theme. Always guessing the most common theme would get 22%.

## Limits

- These are unhappy customers who wrote a review, not all Blinkit customers.
- With 50 labelled reviews, true accuracy could be roughly 63–86%. I trust big gaps between themes, not small ones.
- Reach for the smaller fixes comes from reading and matching review text, so it is approximate. Impact, confidence and effort are my estimates.
- ₹500, 3 returns and 24 hours are starting assumptions to test, not Blinkit figures.

## How AI was used

- **Gemini** tagged the reviews.
- **Claude** helped with code, the six-fix scoring, drafting the PRD and this page, and building the mock screens. Before the Gemini run, it also suggested rechecking some labels, and I changed 4 of the 50 from "unclear".
- I labelled the reviews, and chose the problem area, the fix and the main metric.

## Files

| Path | What it is |
|---|---|
| `PRD.md` | Full product requirements document |
| `mockups/` | Mock screens and their HTML source |
| `notebooks/01_collect_reviews.ipynb` | Downloads, cleans and samples the reviews |
| `notebooks/02_tag_reviews.ipynb` | Tags the reviews with Gemini and checks accuracy, with results |
| `data/review_tags.csv` | Date, stars and themes for all 1,000 reviews |
| `data/hand_labels_50.csv` | My 50 labels next to Gemini's |
| `data/` (others) | Theme counts, problem areas, RICE scores and collection details |

Full review text is not shared here, to respect the people who wrote it.
