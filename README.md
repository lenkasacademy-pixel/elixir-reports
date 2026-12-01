# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 1 December 2026, 8:12 am IST.
  Self-contained: the figures are baked into the file, so it needs no network and no connector.
  Campaign rail, per-ad tables, day-by-day, age bands, and the GST-inclusive billing line.
  Defaults to the campaigns that are active; a switch shows all twelve.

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

## Where the account stands at this snapshot

**The account has moved onto three new campaigns, all named _Qualified Leads_**, and the
campaign that carried it for three months has stopped.

| Campaign | id | Lifetime | State |
|---|---|---|---|
| `Qualified Leads \| Campaign` | `120250327482630482` | ₹96,489.95 | ACTIVE, from 6 Nov |
| `Qualified Leads \| cost cap 30` | `120250636185980482` | ₹47,101.70 | ACTIVE, from 23 Nov |
| `Qualified Leads \|instagram reel` | `120250608611250482` | ₹4,053.32 | PAUSED, ran 21–29 Nov |

All three are **appended to the end of `CID`** (indexes 9, 10, 11) in order of first spend,
so no historical row re-labels itself.

**`India | MBBS Students - Doctors | App Downloads | signups` (`120249183882130482`) is
finished.** It grew from ₹89,451.65 at the September snapshot to **₹425,427.74**, ran to
15 November and now reads PAUSED. It is still by far the largest campaign on the account —
66% of lifetime spend — and its tab is where the history lives.

`India | MBBS Students - influencers` closed at ₹7,700.08 (it last spent ₹2.51 on 3 Oct).

Lifetime at this snapshot: **₹6,55,536.23 media spend**, ₹1,17,996.52 GST,
**₹7,73,532.75 billed**, 55,580 installs and 25,528 registrations.

**1 December is the live part-day.** `SNAP_DAY` is set to it, so it keeps its own row and
is out of every window total and every rate beside it. 30 November, which was the part-day
in the previous cut and correctly held out of the headlines then, has now settled at
**₹9,853.03 / 895 installs / 409 registrations** — it was read at ₹1,604.29 the day before.
That is the whole reason for the guard, and this refresh is the clearest demonstration of
it yet: a day held back at ₹1,604 closed six times higher.

The ~48h window is still visibly open at the edges. Against the account's own day series,
pulled at the start of this refresh, the `DAILY` campaign sums agree **exactly on 71 of the
73 days checked**; the two that differ are 30 Nov (+₹5.28, +107 impressions) and 1 Dec
(+₹266.24, +6,375 impressions), both read over an hour apart. Nothing older than the 30th
moved at all.

**14 November was a dark day** — the account spent ₹0 and served no impressions — but
`Qualified Leads | Campaign` still booked 9 installs and 17 registrations that day from the
clicks of the days before it. A day with no spend is not a day with no results, and its
cost per registration is not a number worth quoting.

## Two defects fixed in this refresh

**1. `ADAY` had gone stale against `DAILY` for late September.** The README has always said
`ADAY` must be refreshed alongside `DAILY`; it had not been, for the days around the very
first snapshot. Four campaign-days disagreed:

| Day | `ADAY` sum | `DAILY` | gap |
|---|---|---|---|
| 22 Sep, `signups` | 33 regs | 34 regs | 1 reg |
| 28 Sep, `signups` | ₹686.75 | ₹689.49 | ₹2.74 |
| 29 Sep, `signups` | ₹349.67 / 29 inst / 12 regs | ₹890.76 / 85 / 30 | ₹541.09 |
| 29 Sep, `influencers` | ₹13.49 / 3 / 1 | ₹56.17 / 7 / 3 | ₹42.68 |

**29 September was the part-day of the original snapshot.** `DAILY` was later re-pulled and
settled; `ADAY` never was, so the creative split under the trend was quietly reading a
half-finished day for two months. Re-pulled 20–30 Sep at ad × day level for both campaigns;
all 18 campaign-days now reconcile to the paisa, and `ADAY` now equals `DAILY` on spend,
installs **and** registrations on **every** campaign-day in the file, with no exceptions.

Re-pulling those days needed the rename rule applied in reverse: Meta reports only an ad's
**current** name for every day of its history, so a naive splice would have relabelled
20–21 Sep as `influencer - hasaan` when `v1 - male` was what actually ran. The repair maps
each day through the 22 Sep swap date, which is why the pre-swap rows still carry the
retired creative.

**2. Campaign and ad names rendered as a literal `\u2013`.** The previous cut wrote the
names in `CAMP`, `ADS` and `ANAME` with a doubled backslash, so the page displayed
`Doctors · Playstore \u2013 Copy` and `influencer 20oct \u2013 Copy`. Restored to real
characters, as they were up to 29 Nov. **If these arrays are generated by a script, do not
`json.dumps` with `ensure_ascii=True` into a JS source file** — there is no unescaping step
in the page.

## Archived ads are not returned by an unfiltered ad listing

**This bit the report on 30 Nov 2026, and the guard held on 1 Dec.** The ad-level read came back ₹65,551.01 short of
`signups`'s own campaign total. Nothing was renamed and nothing was wrong with the
campaign figure — four of its ads are **ARCHIVED**, and an unfiltered ad listing does not
return them:

| Ad | Lifetime | State |
|---|---|---|
| `v5 - I am a med student` | ₹54,351.01 | ARCHIVED (archived 15 Oct) |
| `influencer direct video ad - Rheumatoid Arthritis` | ₹10,460.96 | ARCHIVED |
| `influencer - 20oct` | ₹631.34 | ARCHIVED |
| `E3-06 My entire AI stack` | ₹107.70 | ARCHIVED |

₹54,351.01 + ₹10,460.96 + ₹631.34 + ₹107.70 = **₹65,551.01**, exactly the gap. `v5 - I am
a med student` was the top creative at the September snapshot; it is still the second
biggest ad on the account and it would have vanished from the ledger.

**Always filter `effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED",…]` on the
ad-level read**, the same rule `halcyon-reports` already carries for campaigns. The
ad-level listing also **paginates at 100** — follow `next_cursor` or you will silently
lose the tail (this account has 110 ads).

The biggest single ad on the account is now **`E3-08a 3 medical apps to 1`** at
₹1,26,819.57 on the `signups` campaign — more than twice `v5`.

## Late-attributed conversions break the ADAY assertion if you filter on spend

`ADAY` is pulled for the campaigns whose creative split is live. The obvious way to pick
which ads to fetch is "ads with spend in the window" — and that is wrong. On **1 November**
two `signups` ads that had already stopped spending still booked conversions:

    E3-09 Asking medicos which AI app they trust   Rs 0 spend, 1 install, 2 registrations
    influencer31st oct                             Rs 0 spend, 1 install, 0 registrations

Without them the ad rows for 1 Nov fell exactly 2 installs and 2 registrations short of the
campaign day row, which is what the assertion caught. **Select the ads to fetch by spend OR
conversions in the window, not spend alone.** Zero-spend rows that carry results belong in
`ADAY`.

A second live campaign, **India | MBBS Students - influencers** (`120249585873390482`),
opened on 24 Sep 2026 on its own ₹3,000/day budget alongside the original ₹3,000/day
campaign. Account spend roughly doubled that day — that was a deliberate second campaign,
not a budget change on the first.

**Budgets were cut on 27 Sep 2026 at 7:36 am** — both campaigns went from ₹3,000/day to
₹1,000/day (activity log, Power Editor, actor Abhijeet Lenka). That regime is history now:
the account ran at ₹12,000–13,000/day through much of October and ₹8,000–15,000/day in the
last week of November. Do not read any September day against a November one.

The page carries `noindex, nofollow` so it stays out of search results.

A live version of the same report — one that queries Meta each time it is opened — is kept
as a private Claude artifact rather than here.


## A rename can hide a creative swap — check the activity log

*(Still true, and still the reason `ADS` carries two `REPLACED` rows. Note that the
30 Nov refresh found a different cause for a missing-ad-spend gap — see "Archived ads"
above — so check both: a name that disappeared, and a status filter that hid it.)*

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
