# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 21 December 2026, 8:00 am IST.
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

## State at the 21 December 2026 refresh

The account was rebuilt around a new set of **Qualified Leads** campaigns, and
`CID` grew from nine entries to fifteen (all six appended to the end, in order of
first spend, so no historical row re-labelled itself):

| Campaign | id | Ran | Lifetime |
|---|---|---|---|
| `Qualified Leads \| Campaign` | `120250327482630482` | from 6 Nov, **ACTIVE** | ₹1,51,182.71 |
| `Qualified Leads \|instagram reel` | `120250608611250482` | 21–29 Nov, paused | ₹4,053.72 |
| `Qualified Leads \| cost cap 30` | `120250636185980482` | 23 Nov–17 Dec, paused | ₹1,05,408.21 |
| `New camp - with faceless and ai videos` | `120251043908940482` | from 17 Dec, **ACTIVE** | ₹23,757.97 |
| `Volume \| Low-cost countries \| Qualified Leads` | `120251077513250482` | from 19 Dec, **ACTIVE** | ₹548.22 |
| `iOS \| Worldwide \| Qualified Leads` | `120251077572840482` | from 19 Dec, **ACTIVE** | ₹5,816.76 |

`India | MBBS Students - Doctors | App Downloads | signups` last spent on
**15 November** and is PAUSED at ₹4,25,427.74; `India | MBBS Students - influencers`
stopped on **3 October** at ₹7,700.08. Registrations are much cheaper under the new
creatives: ₹23.27 across the nine settled days to 20 December, against ₹30.30 at the
September budget cut.

**14 November was a dark day account-wide** — the account-level daily pull returns no
row for it at all, yet several campaigns booked installs and registrations against it
from earlier clicks. Those are carried as explicit zero-spend rows; do not read that
day's cost per registration as a record.

## Archived ads are not returned by a default ad listing

**This bit the 21 December refresh.** An unfiltered `level: "ad"` pull summed to
₹3,59,876.73 against the ₹4,25,427.74 that `India | MBBS Students - Doctors` reports —
₹65,551.01 and 1,141,209 impressions missing. The gap was three **ARCHIVED** ads,
`v5 - I am a med student`, `influencer direct video ad - Rheumatoid Arthritis` and
`influencer - 20oct`, plus `E3-06 My entire AI stack`. Filter
`effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED","CAMPAIGN_PAUSED","ADSET_PAUSED", ...]`
on every ad-level pull — with them included, ad rows equal campaign totals to the paisa
on all fifteen campaigns. Same trap as `halcyon-reports` has for campaigns.

Do **not** combine that filter with a `campaign.id` filter in the same call: together
they silently returned only 10 of the 25 ads on the two campaigns asked for. Fetch
ad-level day rows by `object_ids` instead.

## Reconciling a refresh with four live campaigns

`DAILY` and `ADAY` are both taken from the ad-level daily pull, so
`sum(ADAY) == DAILY` holds per campaign per day across the whole refreshed window,
and `CAMP` is the sum of each campaign's own `DAILY` rows (reach excepted — that is
Meta's own de-duplicated figure). `ADS` and `AGE` come from separate lifetime calls
made minutes earlier, so on a **live** campaign they trail `CAMP` slightly while the
part-day keeps growing: at this refresh `ADS` was ₹0.27–₹28.97 short on the four live
campaigns (₹59.06 in total, on ₹7,88,755.98) and `AGE` ₹0–₹8.36. Every paused campaign
matched to the paisa. Anything bigger than that, or any gap on a paused campaign, is a
real error.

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
