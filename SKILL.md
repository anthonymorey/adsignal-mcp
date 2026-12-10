---
name: adsignal
description: Don't scrape dead directories. Query live ad spend, funnel gaps, and verified decision-makers.
---

# AdSignal — Operational Agent Skill

Use `AdSignal` whenever you need deterministic, structured JSON outcomes without paying for unverified misses.

## Recommended Agent Workflow
1. **Check cost & balance first (0 credits):** Call `adsignal_quote` with `tool_name` to confirm required credits and remaining wallet balance.
2. **Always send `Idempotency-Key` on REST retries** so network timeouts never charge twice.
3. **Respect HTTP 402 & 451 teaching errors:** On `insufficient_credits` (402), notify the user with `details.shortfall_credits`; on `subject_opted_out` (451), permanently skip that contact.

## Tools

### `adsignal_quote` — Free (0 credits)
Check required credits, zero-charge-on-miss guarantees, and available wallet credits at 0 cost.
- Required parameters: `none`
- All parameters: `tool_name`
- REST endpoint: `POST https://adsignal.dev/v1/tools/adsignal_quote`

### `discover_ad_active_businesses` — 10 credits
Discovers businesses via Google Maps, filters directory aggregators, verifies live paid ad activity & landing-page capture gaps, and scores buyer intent 0-100.
- Required parameters: `niche, city`
- All parameters: `niche, city, country, limit`
- REST endpoint: `POST https://adsignal.dev/v1/tools/discover_ad_active_businesses`

### `teardown_advertiser_funnel` — 15 credits
Pulls active creatives across Meta, Google, and TikTok, enriches each creative with first-seen longevity tracking, extracts destination offer pages, and fingerprints tech stack.
- Required parameters: `domain`
- All parameters: `domain, country`
- REST endpoint: `POST https://adsignal.dev/v1/tools/teardown_advertiser_funnel`

### `enrich_verified_decision_maker` — 5 credits on verified hit / 0 on miss
Resolves business owner/executive (via strict Google Place ID array join or executive search), runs a 3-provider email waterfall, and verifies deliverability + catch-all status. Refunds 100% of credits on miss or invalid.
- Required parameters: `domain`
- All parameters: `domain, place_id, full_name, linkedin_url`
- REST endpoint: `POST https://adsignal.dev/v1/tools/enrich_verified_decision_maker`

### `enrich_verified_us_mobile` — 25 credits on verified hit / 0 on miss
Runs a 3-provider US mobile waterfall followed by live HLR carrier ping and subscriber match. Charges 0 credits if no live mobile is verified.
- Required parameters: `domain`
- All parameters: `domain, full_name, linkedin_url`
- REST endpoint: `POST https://adsignal.dev/v1/tools/enrich_verified_us_mobile`

### `audit_local_rank_grid` — 25 credits
Runs a 9-point coordinate Google Maps rank grid for a pre-validated Google Place ID and keyword without a monthly subscription.
- Required parameters: `place_id, keyword`
- All parameters: `place_id, keyword`
- REST endpoint: `POST https://adsignal.dev/v1/tools/audit_local_rank_grid`
