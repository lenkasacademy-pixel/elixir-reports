# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 22 December 2026, 8:10 am IST.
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
  footnote named 21 Sep at ₹17.88 — a suppressed-delivery day that took ₹733 on
  13,898 impressions against the ₹3,000-4,000 either side of it — which is not a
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

## Where the account stands on 22 December 2026

Lifetime spend is **₹8,05,274.43** across 145 delivering days (31 Jul - 22 Dec),
against ₹1,61,870.20 at the September snapshot. Two structural changes:

- **`India | MBBS Students - Doctors | App Downloads | signups` kept running to 19 Nov**
  and closed at **₹4,25,427.74** - nearly five times its September figure. It is now
  PAUSED. Its biggest creative by a distance is `E3-08a 3 medical apps to 1`
  (₹1,26,819.57).
- **Six new campaigns opened** and were appended to `CID` at indexes 9-14, so no
  historical row re-labels itself:

| idx | Campaign | Status | Spend |
|---|---|---|---|
| 9 | Qualified Leads \| Campaign | ACTIVE | ₹1,54,205.60 |
| 10 | Qualified Leads \| cost cap 30 | PAUSED | ₹1,05,408.21 |
| 11 | Qualified Leads \|instagram reel | PAUSED | ₹4,053.72 |
| 12 | New camp - with faceless and ai videos | ACTIVE | ₹31,990.48 |
| 13 | iOS \| Worldwide \| Qualified Leads | ACTIVE | ₹10,783.27 |
| 14 | Volume \| Low-cost countries \| Qualified Leads | ACTIVE | ₹844.76 |

**Four campaigns are live**, so `ADAY` now covers 9, 12, 13 and 14. The single
best-performing creative on the account at volume is `influencer3 nov`
(₹1,23,956.93 in campaign 9).

**`India | Influencer Videos | App Registrations` still has no delivery of any kind**
and so is still deliberately absent from `CID` and `CAMP`.

## The 22 September creative swap is still live in Meta's data - do not let it merge

This refresh hit the documented trap again. Two names present in the published `ADS`
had **disappeared** from the ad-level read, and their history had reappeared under the
ads that replaced them on the same ad ids:

- `v4 - Ecg` (₹10,361.32, **837 installs, 313 registrations**) now reports under
  `influencer direct video ad - Rheumatoid Arthritis`, whose own lifetime is only
  **₹99.64 with no installs and no registrations**.
- `v1 - male ( asking medicos how they study)` (₹1,076.22, 88 installs, 29 regs) now
  reports under `influencer - hasaan`, whose own lifetime is **₹413.03**.

The split is preserved by subtracting the retired creative's published lifetime from
the host ad's current Meta total. The arithmetic confirms the boundary exactly:
`influencer - hasaan`'s day rows from 22 Sep onward sum to **₹413.03**, to the paisa,
which is its published lifetime. The retired rows keep status `REPLACED`.

**Reach cannot be split this way** - Meta de-duplicates it, so subtraction is
meaningless. The host ads keep their published reach; their delivery since the swap is
₹99.64 and ₹0.00, so the figure has barely moved.

Re-run this check every refresh: diff the published `ADS` names against the ad-level
read. **A name that vanishes is the signal**, and it will keep firing for as long as
these two ad ids exist.

## What reconciled, and the one tolerance

- Campaign sums equal the `level: "ad_account"` daily totals on **spend, impressions,
  installs and registrations for all 145 days** - ₹8,05,274.43 and 1,92,21,698
  impressions on both sides.
- `CAMP` equals the sum of its `DAILY` rows exactly for all 15 campaigns, and the sum of
  its `ADS` rows exactly for the 11 paused ones.
- `ADAY` equals `DAILY` per campaign per day exactly up to and including **20 Dec**.

**The tolerance:** on 21 Dec, `ADAY` and `DAILY` differ by **₹0.14** (campaign 12) and
**₹0.09** (campaign 14), with installs and registrations exact. 21 Dec is inside Meta's
~48-hour revision window and the two pulls were minutes apart. The old rule of thumb -
"only the part-day may differ" - is too strict: **expect paisa-level drift on the last
two days, not just the last one.** This run saw it directly, with the account's own
lifetime total moving **₹13.17** between two calls a few minutes apart. Anything
beyond a few rupees on a settled day is still a real error.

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

**`ADAY` is scoped to the campaigns that are still running.** When the live set changes,
its rows change with it. On the 22 Dec refresh campaigns 5 and 8 went paused and their
carried-forward rows no longer reconciled against the refreshed `DAILY` — they had been
captured while 29 Sep was still a part-day, so 29 Sep was short by ₹541.09 on campaign 5
alone. Rather than publish stale rows they were dropped, and `ADAY` now holds only
campaigns 9, 12, 13 and 14. **`ANAME` keeps every one of its original entries at its
original index regardless**, so nothing re-labels; it grew from 8 names to 26.

## Campaigns not in the report

`India | Influencer Videos | App Registrations` (`120249585723440482`) is on the
account, PAUSED, and has **never delivered**: Meta returns no spend, impression or
result fields for it at all. So it is deliberately left out of `CID` and `CAMP`. Add it
the day it spends, **appended to the end of `CID`** so no historical row re-labels itself.
