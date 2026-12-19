# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 19 December 2026, 8:06 am IST.
  Self-contained: the figures are baked into the file, so it needs no network and no connector.
  Campaign rail, per-ad tables, day-by-day, age bands, and the GST-inclusive billing line.
  Defaults to the campaigns that are active; a switch shows all thirteen.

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

**The account was rebuilt around *Qualified Leads* from 6 November 2026.** The campaign
that carried most of the account's history, `India | MBBS Students - Doctors | App Downloads |
signups` (`120249183882130482`), stopped spending on 19 November and closes at
**Rs 4,25,427.74** - still more than half of everything the account has ever spent. Four
campaigns have been **appended to the end of `CID`** (indexes 9-12), never inserted:

| idx | Campaign | Status | Lifetime spend |
|---|---|---|---|
| 9 | `Qualified Leads | Campaign` (`120250327482630482`) | ACTIVE | Rs 1,45,828.92 |
| 10 | `Qualified Leads | cost cap 30` (`120250636185980482`) | PAUSED | Rs 1,05,408.21 |
| 11 | `Qualified Leads |instagram reel` (`120250608611250482`) | PAUSED | Rs 4,053.72 |
| 12 | `New camp - with faceless and ai videos` (`120251043908940482`) | ACTIVE | Rs 7,162.68 |

`India | MBBS Students - influencers` (index 8) stopped on 4 October at Rs 7,700.08.
The live campaigns are now **index 9 and index 12**, and `ADAY` tracks those two.

**The September regime is history.** The Rs 3,000/day budgets, the 27 Sep cut to Rs 1,000/day
and the prepaid-balance stall on the 28th all belong to the signups campaign, which is now
paused. Do not read anything from October onward against those days.

## Archived ads are left out of an ad listing - include them

**This bit the report on 19 Dec 2026.** Four ads on the signups campaign are **ARCHIVED**
rather than paused, and an ordinary ad-level read silently omits them. The ad rows came back
**Rs 65,551.01 short** of the campaign total, and the missing names looked exactly like the
rename trap below:

| Ad | Status | Lifetime spend |
|---|---|---|
| `v5 - I am a med student` | ARCHIVED | Rs 54,351.01 |
| `influencer direct video ad - Rheumatoid Arthritis` | ARCHIVED | Rs 10,460.96 |
| `influencer - 20oct` | ARCHIVED | Rs 631.34 |
| `E3-06 My entire AI stack` | ARCHIVED | Rs 107.70 |

It was **not** a rename and **not** a creative swap - just archiving. Filter
`effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED","CAMPAIGN_PAUSED","ADSET_PAUSED",...]`
on every ad-level read, the same rule `halcyon-reports` already applies at campaign level.
With them included the ad rows add back to Rs 4,25,427.74 exactly.

**The reconciliation is what catches this.** Reach is the only field excluded from it.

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

## Campaigns not in the report

`India | Influencer Videos | App Registrations` (`120249585723440482`) is on the
account, PAUSED, and has **never delivered**: Meta returns no spend, impression or
result fields for it at all. So it is deliberately left out of `CID` and `CAMP`. Add it
the day it spends, **appended to the end of `CID`** so no historical row re-labels itself.
