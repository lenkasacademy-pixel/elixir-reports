# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 3 December 2026, 9:10 am IST.
  Self-contained: the figures are baked into the file, so it needs no network and no connector.
  Campaign rail, per-ad tables, day-by-day, age bands, and the GST-inclusive billing line.
  Defaults to the campaigns that are active; a switch shows all twelve.

## Status as of 3 December 2026

**The account has spent four times over since the last snapshot.** Lifetime media spend is
**₹6,73,240.95** against ₹1,61,870.20 on 29 September, for **26,227 registrations** against
3,741 and 57,208 installs. A registration now costs **₹25.67** over the account's whole life,
against ₹43.27 at the last cut — everything bought since September has been far cheaper than
everything before it.

**Three new campaigns, all named `Qualified Leads`, opened in November** and two of them are
the only things still running:

| Campaign | `CID` | Opened | Spend | Regs | Each | Status |
|---|---|---|---|---|---|---|
| `Qualified Leads \| Campaign` | 9 | 6 Nov | ₹99,899.68 | 3,217 | ₹31.05 | ACTIVE, ₹8,000/day |
| `Qualified Leads \|instagram reel` | 10 | 21 Nov | ₹4,053.72 | 32 | ₹126.68 | PAUSED |
| `Qualified Leads \| cost cap 30` | 11 | 23 Nov | ₹71,299.16 | 2,975 | ₹23.97 | ACTIVE, ₹8,000/day |

The cost-capped campaign is the cheapest thing on the account and is holding just under the
₹30 cap it was given. The Instagram-reel one cost five times the account average and was
stopped after nine days.

`India | MBBS Students - Doctors | App Downloads | signups` (`CID` 5), which carried the
account through October, **stopped on 15 November** after ₹4,25,427.74 and 18,968
registrations at ₹22.43. It is paused, as is every older campaign.

**14 November booked 13 installs and 31 registrations on no spend and no impressions** — late
attribution from the days before it. The account-level daily pull omits that day entirely, so
it has no account row to reconcile against; it is kept because dropping it would lose real
events.

### A creative was swapped without a rename — and this one cannot be split

On **25 November at 8:12 am** the ad `AI-04 Reel 4` (`120250608613900482`, in the
Instagram-reel campaign) had its creative replaced — `Ad updated`, old
`1655525292780496` → new `1459320393060762` — **with no name change**. Its ₹2,447.51 therefore
covers two different videos: **₹311.24 across 21–24 Nov** on the first, **₹2,136.27 from 25 Nov**
on the second.

The September 2026 rule below says to split such an ad into two rows. **Do not do that here.**
`hAd` builds each ad's identity as `` `${campaignIndex}|${name}` ``, so two rows with the same
name in the same campaign would collide on one id. The September split worked only because the
rename gave the two creatives different names. With the name unchanged there is no safe key,
so the row stays whole and the swap is called out in the masthead note instead. If this ad ever
matters more than ₹2,447.51, rename one of the creatives at Meta first, then split.

**No ad was renamed between 28 Sep and 3 Dec** — checked across the whole window in
`ads_account_get_activity_logs` (`event_category: "ad"`), which returns at most ~300 entries
per call, so it has to be walked in slices.

**"The last 10 days"** sits at the top of the all-campaigns view. It rolls `DAILY`
up across whichever campaigns are in scope and shows spend, impressions, CPM, CTR,
clicks, installs, cost per install, registrations and cost per registration, newest
first, with a window total. `DAY_WINDOW` at the top of the rollup controls the length.

Two things it does deliberately:

- **CPM and CTR are re-derived** from each day's own spend, impressions and clicks
  rather than averaged from the per-campaign values. Averaging two campaigns' CPMs
  gives a number that is not any real cost.
- **Reach is not shown at all.** Meta de-duplicates people, so a day's reach is not
  the sum of its campaigns' reach. Per-campaign reach stays on each campaign's tab.
  This is the same rule the campaign and age tables already follow for their totals.

Two more rules, both about not letting a bad day set a number:

- **The window total covers the settled days only.** `SNAP_DAY` keeps its own row,
  labelled *part day so far*, but it is out of the total and every rate beside it,
  and the total row says how many settled days it covers and which day it dropped.
  Meta revises the last two days all day; without this the window's cost per
  registration moved between one rebuild and the next.
- **The "cheapest day" footnote ignores days that barely spent.** A throttled or
  near-dead day still books registrations earned by the days before it, so its cost
  per registration is both meaningless and unbeatable. Only days carrying at least
  half the window's average settled spend are eligible. Before this guard the
  footnote named 21 Sep at Rs 17.88 — a suppressed-delivery day that took Rs 733 on
  13,898 impressions against the Rs 3,000-4,000 either side of it — which is not a
  bar any normal day can clear.

**"Why the cost per registration moved"** sits on each campaign. Cost per registration is
exactly CPM divided by registrations per 1,000 impressions, so the card plots all three on
one day axis: a rise is either dearer impressions or a weaker response, and the shapes say
which. Under it, a creative-by-creative split compares two equal windows of settled days
(the part-day is excluded from both) and labels each ad — *impressions costlier* is a price
problem, *response fading* is the one a new creative fixes.

That split reads `ADAY`, ad-level day rows for the campaigns that are still running, indexed
by `ANAME`. **`ADAY` has to be refreshed alongside `DAILY`** or the split silently goes stale
while the charts above it move.

A second live campaign, **India | MBBS Students - influencers** (`120249585873390482`),
opened on 24 Sep 2026 on its own ₹3,000/day budget alongside the original ₹3,000/day
campaign. Account spend roughly doubled that day — that is a deliberate second campaign,
not a budget change on the first. It runs the same three influencer creatives, and so far
only `Influencer - 11sep` has any real delivery in it.

**Budgets were cut on 27 Sep 2026 at 7:36 am** — both campaigns went from ₹3,000/day to
₹1,000/day (activity log, Power Editor, actor Abhijeet Lenka), so the account cap fell
from ₹6,000/day to ₹2,000/day. **The first day under the cap was the cheapest normal day
in a fortnight**: 27 Sep settled at ₹1,939.44 for 64 registrations, ₹30.30 each, against
₹41.74 on the 26th at three times the spend. **28 Sep is not a fair comparison**: it
spent only ₹709.48 (31 registrations, ₹22.89 each) because delivery thinned all day and
all but stopped from 3 pm to 9 pm (₹2.74 across those six hours, hourly breakdown). It
resumed in the 9 pm hour, right after ₹30,000 was added to the prepaid balance at 9:32 pm
(activity log, "Money added to balance"). Watch the balance: a stall like that looks
like a cheap day in the tables. At 7:34 am the influencer ad set `120249585873460482`
also moved from "Automatically bid for actions" to "Optimize bid for actions" with a
**₹19.00 bid cap**. Anything from 27 Sep onward is a different regime; do not read it
against the ₹6,000/day days. `influencer - hasaan` was switched off in the main campaign
at 9:25 pm on 26 Sep and is now PAUSED in `ADS`.

The page carries `noindex, nofollow` so it stays out of search results.

A live version of the same report — one that queries Meta each time it is opened — is kept
as a private Claude artifact rather than here.

## A rename can hide a creative swap — check the activity log

**This bit the report on 23 Sep 2026.** Two ads were renamed at Meta and the
refresh carried their whole history forward under the new names. It was not a
rename: the *creative was replaced on the same ad id*, so Meta reported
`v4 — Ecg`'s 837 installs and 313 registrations under
`influencer direct video ad — Rheumatoid Arthritis`, a video that had produced
**nothing**. The client spotted it, not the reconciliation — every total still
balanced, because the numbers were real, just attached to the wrong creative.

The tell is in `ads_account_get_activity_logs` (`event_category: "ad"`), which
records all three events together:

    Ad updated        old_value ["2154354885490353"] -> new_value ["956543453540710"]
    Ad name updated   "v4 - Ecg" -> "influencer direct video ad - Rheumatoid Arthritis"
    Ad status updated Inactive -> Pending Process -> Pending Review -> Active

A pure rename never triggers Pending Review. **If a name changed, pull the
activity log before carrying history forward.** If the creative changed too,
split the ad into two rows at the swap date:

- the retired creative keeps everything up to the day before, status `REPLACED`
- the new creative starts from the swap day, with its own ranged pull for reach

and **append** the new names to `ANAME` while restoring the old names at their
original indexes — every historical `ADAY` row still points at the creative that
actually ran.

## An unfiltered ad listing silently drops ARCHIVED and DELETED ads

**This bit the 3 December refresh.** An ad-level pull filtered only by `campaign.id` came back
missing `v5 - I am a med student` — the single biggest ad on the account — because it is
archived. The day rows for 28–29 Sep summed to ₹277.00 against the campaign's ₹689.49 and the
error looked like a data gap, not a dropped ad.

Always pass the status filter as well:

    {"field":"effective_status","operator":"IN",
     "value":["ACTIVE","PAUSED","DELETED","ARCHIVED","IN_PROCESS","WITH_ISSUES",
              "CAMPAIGN_PAUSED","ADSET_PAUSED","DISAPPROVED","PENDING_REVIEW"]}

The `sum(ADAY) == DAILY` assertion is what catches it. Keep that assertion.

## Campaigns not in the report

`India | Influencer Videos | App Registrations` (`120249585723440482`) is on the
account, PAUSED, and has **never delivered**: Meta returns no spend, impression or
result fields for it at all. So it is deliberately left out of `CID` and `CAMP`. Add it
the day it spends, **appended to the end of `CID`** so no historical row re-labels itself.

That is exactly how the three November campaigns were added: `CID` indexes 0–8 are untouched
and 9, 10, 11 are new. The builder asserts `CID[:9] == ` the old list and that no campaign
name has changed under an existing index, because either would silently re-label every
historical `CAMP`, `ADS`, `DAILY`, `AGE` and `ADAY` row.

## What reconciled on 3 December 2026

- **Campaign lifetime totals vs the account's own lifetime** — exact on spend
  (₹6,73,240.95), impressions (16,233,041), installs (57,208) and registrations (26,227).
- **Campaign day rows vs `level: "ad_account"` daily totals** — exact on spend, impressions,
  clicks, installs and registrations for **all 63 settled days** from 29 Sep to 1 Dec.
- **Each campaign's `DAILY` and `AGE` rows vs its `CAMP` row** — exact for all ten settled
  campaigns.
- **`sum(ADAY) == DAILY`** — exact on spend and impressions for all 60 settled campaign-days
  that `ADAY` covers.
- `ADS` is re-sorted by spend descending and the sort is asserted; `ANAME` grew 8 → 24 by
  appending only.

Four things did **not** reconcile exactly, none of them an error:

1. **The two ACTIVE campaigns drift by a few rupees** between any two reads — ₹4.43 on
   `CID` 9 and ₹19.37 on `CID` 11 between the lifetime pull and the daily pull taken a minute
   later. Expected, and the reason `SNAP_DAY` exists.
2. **2–3 December move between pulls** (₹0.29 and ₹21.51). 3 Dec is `SNAP_DAY` and is excluded
   from every total; 2 Dec is still inside Meta's ~48h revision window.
3. **Four single-unit conversion gaps** where Meta reports an install or a registration at
   campaign level and attributes it to no particular ad (28 Sep, and 25–26 Nov on `CID` 9).
   The same thing the `Unknown` age band does.
4. **28 Sep on `CID` 5 was re-settled** from ₹686.75 to ₹689.49 after the last snapshot — the
   one published `DAILY` row this refresh changes.

### A pre-existing quirk, left alone

`ADS` identifies each ad as `` `${campaignIndex}|${name}` ``, and **campaign 6
(`India | MBBS Students | App Downloads | ios`) has five pairs of identically-named ads in two
different ad sets** — `Test 3`, `Test - 2`, `Test 4`, `Test 5` and `Creative 1` each appear
twice, once `CAMPAIGN_PAUSED` and once `ADSET_PAUSED`. Those ten rows collide on five ids.

This is **not new** — the same five pairs are in the published file and always have been. The
campaign is dead (₹1,331.18 lifetime, no installs, no registrations), so nothing on the page
depends on telling them apart, and merging or renaming them would rewrite published history to
fix a display detail nobody reads. Left as is, and recorded here so the next refresh does not
mistake it for a new bug. It is also the reason the `AI-04 Reel 4` creative swap above could
not be split into two rows.
