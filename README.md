# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 4 December 2026, 8:20 am IST.
  Self-contained: the figures are baked into the file, so it needs no network and no connector.
  Campaign rail, per-ad tables, day-by-day, age bands, and the GST-inclusive billing line.
  Defaults to the campaigns that are active; a switch shows all nine.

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
by `ANAME`. As at 4 Dec 2026 it carries campaign 11's whole run (23 Nov – 4 Dec) and
campaign 9 from 26 Nov, which covers the 14-day trend and both halves of the 8-day split;
campaigns 5 and 8 keep their history to 3 Oct and nothing after, because they are no longer
running and the split is only drawn for days it has ad rows for. **`ADAY` has to be refreshed alongside `DAILY`** or the split silently goes stale
while the charts above it move.

## What the account looks like now (4 Dec 2026)

Everything that was live at the 29 September snapshot has since stopped, and the account
has been rebuilt around three new `Qualified Leads` campaigns. Appended to the end of
`CID` as indexes 9, 10 and 11, so no historical row re-labels itself:

| Idx | Campaign | Status | Lifetime | Ran |
|---|---|---|---|---|
| 9 | `Qualified Leads \| Campaign` (`120250327482630482`) | **ACTIVE** | ₹1,00,534.67 | from 6 Nov |
| 10 | `Qualified Leads \|instagram reel` (`120250608611250482`) | PAUSED | ₹4,053.72 | 21–29 Nov |
| 11 | `Qualified Leads \| cost cap 30` (`120250636185980482`) | **ACTIVE** | ₹79,320.66 | from 23 Nov |

`India | MBBS Students - Doctors | App Downloads | signups` (index 5) went from
₹89,451.65 to **₹4,25,427.74** — it ran through October at ₹10,000–₹14,000 a day, tapered
through November and stopped after **15 Nov**; it now reads PAUSED. `India | MBBS Students -
influencers` (index 8) closed at ₹7,700.08 on 3 Oct. The ₹3,000/day → ₹1,000/day budget cut
of 27 Sep 2026 and everything written about it belongs to a regime that ended on 3 October;
do not read October or November against it.

## Archived ads are missing from an ordinary ad listing

**This cost ₹65,551.01 on the 4 Dec 2026 refresh and is the same class of bug as the
rename trap below.** An `ads_get_ad_entities` call at `level: "ad"` — even one filtered to a
single `campaign.id` — silently omits ads whose `effective_status` is `ARCHIVED` or
`DELETED`. On this account four ads under campaign 5 are archived:

| Ad | Lifetime |
|---|---|
| `v5 - I am a med student` | ₹54,351.01 |
| `influencer direct video ad - Rheumatoid Arthritis` (the swapped-creative ad id) | ₹10,460.96 |
| `influencer - 20oct` | ₹631.34 |
| `E3-06 My entire AI stack` | ₹107.70 |

Without them the per-ad rows summed to ₹3,59,876.73 against a campaign header of
₹4,25,427.74. **Always run a second ad-level pull with
`filtering: [{field: "effective_status", operator: "IN", value: ["ARCHIVED","DELETED"]}]`
and merge it in** — the campaign-header-equals-sum-of-ads assertion is what catches this,
so never relax it. The same omission applies to ad-level *day* pulls: the 28 Sep ad rows
came back ₹412.49 short until the archived `v5` was fetched by `object_ids`.

**Historical note — the ₹6,000/day era.** Budgets were cut on 27 Sep 2026 at 7:36 am: both
campaigns then live went from ₹3,000/day to ₹1,000/day (activity log, Power Editor, actor
Abhijeet Lenka), taking the account cap from ₹6,000/day to ₹2,000/day. 27 Sep settled at
₹1,939.44 for 64 registrations, ₹30.30 each. 28 Sep spent only ₹712.22 because delivery
thinned all day and all but stopped from 3 pm to 9 pm, resuming after ₹30,000 was added to
the prepaid balance at 9:32 pm — a stall like that looks like a cheap day in the tables, so
watch the balance. `influencer - hasaan` was switched off in campaign 5 at 9:25 pm on 26 Sep.
None of this applies to the current campaigns.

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

## Drift to expect

Ad-level and campaign-level reads of the same day can differ by a few paise and by one
install or registration — Meta rounds and re-attributes between the two calls. On the
4 Dec 2026 refresh the largest settled-day gap was ₹0.36 (campaign 11, 3 Dec) and ±1 on
installs or registrations in four cells. The campaign lifetime headers for the two
campaigns still spending sit ₹1.27 and ₹19.46 under the sum of their day rows, because the
part-day kept accruing between the lifetime pull and the daily pull. 3 December itself was
still settling: the account series read ₹8,881.10 against ₹8,881.53 from the campaign rows.
Anything larger than that is a real error, not drift.
