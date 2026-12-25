# Shorts campaign CPM calculator

A free, open calculator and methodology for **pay-per-view short-video campaigns** (clipping, UGC, AI creative) on YouTube Shorts, TikTok, Instagram Reels and X, plus a small **sourced dataset of public pricing models** of clipping platforms.

**Live calculator:** https://kirbudilov01.github.io/shorts-campaign-cpm-calculator/

It answers the questions brands and clippers ask before a campaign:

- How many verified views does a budget buy at a given CPM?
- What do brand-side and creator-side platform fees do to the *effective* cost per 1,000 views?
- How much do creators actually take home?
- How do fraud filtering, per-clip payout caps and minimum view thresholds change the numbers?

> Disclosure: maintained by the team behind [WANT2VIEW](https://want2view.com/), a pay-per-view short-video distribution network that appears in the dataset. Competitor data is copied from their own public pages with links, so you can check it. Corrections from anyone, including listed companies, are welcome.

## Forecast: views → link clicks → leads or sales

The page also estimates what verified views turn into: **clicks = views × click rate**, **conversions = clicks × conversion rate**, cost per click = spend ÷ clicks, cost per conversion = spend ÷ conversions, revenue = conversions × price. Low / base / high scenarios; the sliders set the base case and low/high keep the benchmark spread. **Every output is an estimate, not a guarantee.**

No public benchmark exists for clicks from organic YouTube Shorts to an external link. The base click rate is WANT2VIEW's own measured campaign (≈400,000 views → 55 tracked clicks, ≈0.014%), which is far below paid Shorts ad CTR (0.1–0.5% per impression). Conversion rates are landing-page and search benchmarks from warmer traffic; cold Shorts viewers usually convert lower.

| Step / niche | Low | Base | High | Backing |
|---|---|---|---|---|
| Views → link clicks (all niches) | 0.01% | 0.014% | 0.1% | Base = WANT2VIEW measured (≈400,000 views → 55 clicks). Low = judgment just below it. High = floor of paid Shorts ad CTR (0.1–0.5%, Focus Digital) — a paid, per-impression metric we have not reached organically. |
| SaaS / apps → sign-ups | 2.9% | 3.8% | 8.5% | Unbounce SaaS paid social / SaaS median / First Page Sage opt-in trial (organic) |
| Trading / finance education → leads | 2.6% | 3.9% | 8.3% | LocaliQ finance & insurance / Unbounce investing / Unbounce financial services |
| Online courses / coaching → leads | 4.9% | 8.4% | 18.3% | Unbounce tutoring / education median / online course pages |
| E-commerce → sales | 1.3% | 2.0% | 4.2% | Littledata (Shopify) / Contentsquare mobile / Unbounce ecommerce |
| Fitness / health → leads | 4.2% | 5.1% | 8.2% | Unbounce fitness & nutrition / healthcare / wellness |
| Real estate → leads | 1.9% | 3.7% | 5% | Base: LocaliQ real estate (paid search). Low/high: our judgment — thin data |
| Crypto → leads | 2% | 3.9% | 6% | No crypto-specific source; base reuses Unbounce investing. Low/high: our judgment — thin data |
| General → leads | 4.2% | 6.6% | 8.18% | Unbounce ecommerce / Unbounce all-industry median / LocaliQ all-industry |

Sources:

- WANT2VIEW, founder's X article “400K views, 55 clicks” — ~400,000 views of 1,000+ Shorts for a fintech app, 55 tracked link clicks (≈0.014%) — https://x.com/kirillfbc/status/2132787500137791542, 2026-12-15
- Focus Digital, average YouTube CTR benchmarks — Shorts ads CTR 0.1–0.5% (paid, per impression) — https://focus-digital.co/average-youtube-ctr-organic-paid-benchmarks-2025/, 2026-09-11
- Unbounce, Conversion Benchmark Report — landing-page median conversion by industry (464M+ visits, Jul 2023–Jul 2024) — https://unbounce.com/conversion-benchmark-report/, 2024
- LocaliQ, search advertising benchmarks — conversion rate by industry — https://localiq.com/blog/search-advertising-benchmarks/, 2026-06-01
- Shopify, ecommerce benchmarks (Littledata: average store conversion 1.3%) — https://www.shopify.com/blog/ecommerce-benchmarks, 2026-11
- Shopify, ecommerce conversion rate (Contentsquare: mobile 2%) — https://www.shopify.com/blog/ecommerce-conversion-rate, 2026-08-22
- First Page Sage, SaaS free trial conversion benchmarks (opt-in trial 8.5% organic) — https://firstpagesage.com/seo-blog/saas-free-trial-conversion-rate-benchmarks/, 2025-09-05

## Methodology

### Terms

| Term | Meaning |
|---|---|
| CPM | Price per 1,000 views. In clipping campaigns this is the rate paid for each 1,000 *verified* views. |
| Verified view | A view counted by the platform itself (official API, connected account or public view counter) and not excluded by the campaign's rules. |
| Brand-side fee | Platform fee the brand pays on top of creator payouts (or on deposits). |
| Creator-side fee | Share of creator earnings the platform keeps at payout or withdrawal. |
| Per-clip cap | Maximum a single clip can earn. Views after the cap are free for the brand. |
| Minimum view threshold | A clip below this view count earns nothing. Its views are free for the brand. |

### Formulas

```
payout_pool         = spend / (1 + brand_fee)
paid_views          = payout_pool / CPM * 1000
total_views         = paid_views / (1 - rejected_share - above_cap_share - below_threshold_share)
effective_brand_CPM = spend / paid_views * 1000
creator_take_home   = payout_pool * (1 - creator_fee)
platform_revenue    = spend - creator_take_home
```

The calculator assumes the brand fee is charged on top of payouts (the common case). If a platform charges a fee on deposits instead, the result is the same: a 9% fee on a $1,000 budget costs $1,090.

For a managed network that publishes one all-in rate (production, publishing and review included), set both fees to 0 and the CPM to the published rate. In that case "creators take home" is not meaningful: the network pays its own creators out of the rate.

### Worked examples

| Scenario | Spend | CPM | Brand fee | Creator fee | Paid views | Effective brand CPM | Creators take home |
|---|---|---|---|---|---|---|---|
| Marketplace A | $1,000 | $2.00 | 10% | 10% | 454,545 | $2.20 | $818 |
| Marketplace B | $1,000 | $2.00 | 20% | 5% | 416,667 | $2.40 | $792 |
| Marketplace C | $1,000 | $2.00 | 9% | 9% | 458,716 | $2.18 | $835 |
| Managed network, all-in | $1,000 | $1.00 | 0% | n/a | 1,000,000 | $1.00 | n/a |

The headline CPM is not the price. Compare offers on **effective cost per 1,000 verified views after all fees**, and on what is included (who makes the clips, who reviews them, who handles fraud).

### Fraud filtering, caps and thresholds

Views that a platform does not pay for are not lost to the brand: they are reach the brand got for free. With 5% of views rejected as flagged or off-brief and 10% sitting on clips below a minimum threshold, a campaign that pays for 454,545 views has generated about 534,759 views in total (454,545 / 0.85).

What platforms publicly say they do (see the dataset for sources):

- read views from the platform via official APIs or connected accounts instead of screenshots;
- score submissions for bot likelihood and hold or review flagged payouts;
- send clips far above an account's usual reach to a human reviewer;
- exclude views on posts that break the brief;
- remove views the platform itself removes later.

No method catches everything. Ask a provider which of these it does, and whether the brand can see every published video, its link and its counted views.

### What a budget minimum tells you

Public minimums range from $250 (self-serve marketplaces) to $10,000+ per month (managed page networks). A small test should still buy enough views to judge: at a $2 effective CPM, $300 buys about 150,000 paid views.

### Reference: average views per Short on real networks

How many videos does a view target need? Averages are low and skewed: a few clips take most of the views. Figures below are the maintainer's own Russian-language Shorts networks (not client campaigns), read from the YouTube Data API on 2026-12-25.

| Network | Views | Shorts | Channels | Average views per Short |
|---|---|---|---|---|
| Esoterica | 778,011 | 1,607 | 21 | 484 |
| Camping gear | 202,161 | 1,094 | 15 | 185 |
| Trading educator | 87,257 | 1,116 | 25 | 78 |
| Clipping for Whop / Content Rewards brands | 139,290 | 244 | 39 | 571 |

At ~100-600 average views per Short, 1,000,000 views takes thousands of published Shorts, or a few hits. Plan volume, not single posts.

## Dataset: public pricing models

[`data/pricing-models.csv`](data/pricing-models.csv) lists, per platform: model, brand rate, brand fee, creator fee, minimum budget, platforms named, how views are verified, source URL and the date checked.

| Platform | Model | Brand rate per 1,000 views | Brand fee | Creator fee | Minimum budget |
|---|---|---|---|---|---|
| [ClipAffiliates](https://www.clipaffiliates.com/blog/clipping-cpm-rates-2026) | Marketplace | Brand sets; own pages cite $1-$5 and $0.50-$3 | 9% on deposits | 9% on payouts | Not stated |
| [clip.inc](https://clip.inc/) | Marketplace | Brand sets $1-$6 | Not stated | Not stated | $250 |
| [Clipping.io](https://findclout.com/blog/clipping-io-pricing) | Agency | Not published | Not published | Not published | Not published |
| [Clipster](https://www.clipster.com/) | Marketplace | Brand sets | 20% | 5% on withdrawal | Not stated |
| [Content Rewards](https://contentrewards.com/faq) | Marketplace | Brand sets, plus max payout per clip | 10% of delivered work + processing | 10% on CPM campaigns | $1,000 |
| [FindClout](https://findclout.com/) | Managed page network | Quoted, CPM ceiling set before launch | One flat invoice | n/a | ~$10,000+/month |
| [Vyro](https://vyro.com/) | Marketplace | Brand sets, with budget cap | Not stated | Not stated | $1,000 |
| [WANT2VIEW](https://want2view.com/pricing/) | Managed network | $1 published, all-in | None on top | n/a | $300 minimum top-up; tests $300 / $1,000 |

All rows were checked against the linked public page on 2026-12-25. Prices change; the source page wins over this file.

## Run locally

It is one static HTML file with no dependencies. Open `index.html` in a browser.

## Contributing

Pull requests are welcome for new platforms or changed prices. Every number needs a public source URL in the `source` column; no affiliate links.

## License

Code: MIT. Data (`data/`) and text: CC0 1.0.

## Maintainer

[WANT2VIEW](https://want2view.com/) - short-video distribution bought by the view: brands pay $1 per 1,000 verified views (minimum top-up $300). Campaigns are run by WANT2VIEW's in-house team, including its own creators, together with outside clippers, editors, AI studios and UGC creators; volume is scaled by launching dedicated channels for each project. Founder: Kirill Budilov ([X](https://x.com/kirillfbc)). Contact: hello@want2view.com.
