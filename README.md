# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 27 December 2026, 8:08 am IST.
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

## What changed between 29 Sep and 27 Dec 2026

**This was a three-month gap, not a daily refresh, and the account was rebuilt inside it.**
On 29 September it ran two campaigns on a ₹2,000/day cap with ₹1,62,457 of lifetime
spend. It has since spent a further **₹7,35,019** and opened **six new campaigns**, all
framed around *Qualified Leads* rather than raw installs. Lifetime now stands at
**₹8,97,476.16** media (₹10,59,021.87 billed with GST), 77,981 installs and 36,308
registrations.

| | to 29 Sep | 30 Sep – 26 Dec | last 10 settled days |
|---|---|---|---|
| Spend | ₹1,62,457 | ₹7,30,345 | ₹1,44,495 |
| Registrations | 3,761 | 32,348 | 6,947 |
| Cost per registration | ₹43.19 | **₹22.58** | **₹20.80** |

Daily spend ran ₹12,000–₹13,000 through most of October, eased to ₹5,000–₹9,000 in
November and early December, then **stepped up sharply from 19 December to
₹15,000–₹22,000 a day** as three new campaigns opened together.

**`iOS | Worldwide | Qualified Leads` is the find of the quarter** — ₹14.33 a
registration on ₹33,376, against an account average of ₹24.72 and ₹27.32 on the biggest
live campaign. It has only been running since 19 December, so treat it as promising
rather than proven, but it is worth more budget.

### The six new campaigns (appended to `CID` as indexes 9–14)

| idx | campaign | spend | regs | per reg | status |
|---|---|---|---|---|---|
| 9 | Qualified Leads \| Campaign | ₹1,92,581.11 | 7,048 | ₹27.32 | ACTIVE |
| 10 | Qualified Leads \|instagram reel | ₹4,053.72 | 32 | ₹126.68 | PAUSED |
| 11 | Qualified Leads \| cost cap 30 | ₹1,05,408.21 | 4,268 | ₹24.70 | PAUSED |
| 12 | New camp - with faceless and ai videos | ₹62,869.73 | 2,568 | ₹24.48 | ACTIVE |
| 13 | Volume \| Low-cost countries \| Qualified Leads | ₹1,198.70 | 60 | ₹19.98 | ACTIVE |
| 14 | iOS \| Worldwide \| Qualified Leads | ₹33,376.30 | 2,329 | **₹14.33** | ACTIVE |

They were **appended in campaign-id order after the existing nine**, so no historical
row re-labels itself. `India | MBBS Students - Doctors | App Downloads | signups`
(index 5) is now PAUSED but grew from ₹89,452 to **₹4,25,428** — it is still the
largest campaign on the account. `India | MBBS Students - influencers` (index 8) is
PAUSED at ₹7,700.08.

## Archived ads disappear from an ordinary ad listing

**This bit the refresh on 27 Dec 2026.** An unfiltered `level: "ad"` pull returned 129
ads and left campaign 5 **₹65,551.01 short** of its own lifetime total. Three of its ads
had been **ARCHIVED** at Meta and archived ads are omitted from a default listing — the
same trap `halcyon-reports` documents for archived *campaigns*:

| ad | spend | status |
|---|---|---|
| `v5 - I am a med student` | ₹54,351.01 | ARCHIVED |
| `influencer direct video ad - Rheumatoid Arthritis` | ₹10,460.96 (whole ad id) | ARCHIVED |
| `influencer - 20oct` | ₹631.34 | ARCHIVED |
| `E3-06 My entire AI stack` | ₹107.70 | ARCHIVED |

**Always pull ads with an explicit `effective_status` filter** that includes `ARCHIVED`
and `DELETED`, and let the ADS-sums-equal-CAMP assertion catch what it misses. That
assertion is what found this.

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
