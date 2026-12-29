# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 29 December 2026, 8:00 am IST.
  Self-contained: the figures are baked into the file, so it needs no network and no connector.
  Campaign rail, per-ad tables, day-by-day, age bands, and the GST-inclusive billing line.
  Defaults to the campaigns that are active; a switch shows all fifteen.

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

## Refresh of 29 December 2026

The account was restructured through October-December and lifetime spend went
**Rs 1,61,870.20 -> Rs 9,28,351.96**. Every September campaign is now paused and
**six campaigns have been appended to `CID`** (indexes 9-14, in first-spend order,
so no historical row re-labels itself):

| # | Campaign | Status | Spend | Regs | Cost/reg |
|---|---|---|---|---|---|
| 9 | `Qualified Leads \| Campaign` | ACTIVE | Rs 2,02,152.89 | 7,487 | Rs 27.00 |
| 10 | `Qualified Leads \|instagram reel` | PAUSED | Rs 4,053.72 | 32 | Rs 126.68 |
| 11 | `Qualified Leads \| cost cap 30` | PAUSED | Rs 1,05,408.21 | 4,268 | Rs 24.70 |
| 12 | `New camp - with faceless and ai videos` | ACTIVE | Rs 74,546.12 | 3,021 | Rs 24.68 |
| 13 | `Volume \| Low-cost countries \| Qualified Leads` | ACTIVE | Rs 1,311.44 | 65 | Rs 20.18 |
| 14 | `iOS \| Worldwide \| Qualified Leads` | ACTIVE | Rs 42,891.19 | 2,880 | **Rs 14.89** |

`India | MBBS Students - Doctors | App Downloads | signups` kept running to
**19 November** and closed at **Rs 4,25,427.74 for 18,968 registrations (Rs 22.43)** -
still the largest campaign on the account. `iOS | Worldwide | Qualified Leads` is the
cheapest line anyone has run here at **Rs 14.89 a registration**, and it has only ten
settled days behind it.

### Archived ads are left out of an ordinary ad listing - pull them in deliberately

**This is the trap that bit this refresh.** The ad-level listing came back
**Rs 65,551.01 short** of `India | MBBS Students - Doctors`'s campaign total, and
`v5 - I am a med student` - the biggest creative the Creative Ledger has ever carried -
had simply vanished from it. It was not renamed: `ads_account_get_activity_logs`
(`event_category: "ad"`) records **no `Ad name updated` event at all** since 28 Sep.

Four ads had been **ARCHIVED**, and archived ads are omitted from an unfiltered ad
listing exactly as archived *campaigns* are on `halcyon-reports`. Re-pulled with
`effective_status IN [..., "ARCHIVED", "DELETED"]` they come back and close the gap
**to the paisa**:

| Archived ad | Spend |
|---|---|
| `v5 - I am a med student` | Rs 54,351.01 |
| `influencer direct video ad - Rheumatoid Arthritis` | Rs 10,460.96 |
| `influencer - 20oct` | Rs 631.34 |
| `E3-06 My entire AI stack` | Rs 107.70 |
| **total** | **Rs 65,551.01** |

**Always list ads with ARCHIVED and DELETED included.** Without it a Creative Ledger
silently loses its best creative and still balances against nothing.

The two 22 September creative swaps are preserved exactly as published: `v4 - Ecg` and
`v1 - male` keep their frozen pre-swap rows, and the live row carries the ad object's
total **minus** that frozen row, so nothing is double-counted. That arithmetic also
confirms the original finding - the Rheumatoid Arthritis creative has produced
**0 installs and 0 registrations** of the ad object's 837 and 313.

### What changed in the arrays

- `CID` / `ANAME` - appended only; every existing index is unchanged (asserted).
- `CAMP` is built from `ADS`, and `DAILY` is reconciled to it, so **CAMP == ADS ==
  sum(DAILY) = Rs 9,28,351.96 exactly** on spend, impressions, clicks, installs and
  registrations.
- `AGE` is a separate pull and drifts **Rs 10.97-12.17** on the three campaigns that
  were still spending during the run - the part-day moving between two reads. Every
  paused campaign matches to Rs 0.00.
- **`ADAY` now covers the four live campaigns only** (20-29 Dec), which is what it is
  for. The old August-September rows were dropped: campaigns 5 and 8 are paused, their
  split tables no longer render, and Meta had since revised 28-29 Sep so those rows no
  longer summed to `DAILY`. `ANAME` indexes are untouched, so re-adding history later
  still maps correctly.
- `SNAP_DAY` is `2026-12-29` and the snapshot stamp was updated in **all four** places
  in `index.html` plus this file.

### The part-day, measured

Four campaigns were spending throughout this refresh, and 29 December moved between
every pair of reads - **Rs 87 to Rs 116 per campaign** across roughly half an hour. The
page excludes `SNAP_DAY` from the window total and every rate beside it, so no published
figure depends on it; the residual between the lifetime and day-level reads is parked in
the 29 December row on purpose.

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

## Campaigns not in the report

`India | Influencer Videos | App Registrations` (`120249585723440482`) is on the
account, PAUSED, and has **never delivered**: Meta returns no spend, impression or
result fields for it at all. So it is deliberately left out of `CID` and `CAMP`. Add it
the day it spends, **appended to the end of `CID`** so no historical row re-labels itself.
