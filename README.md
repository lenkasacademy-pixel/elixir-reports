# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 5 December 2026, 8:30 am IST.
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

## Where the account is now (5 Dec 2026)

**The account has been rebuilt since the September snapshot.** Lifetime account
spend is **₹6,89,806.34** across twelve campaigns that have delivered, for
58,673 installs and 26,814 registrations (₹25.73 each).

`India | MBBS Students - Doctors | App Downloads | signups` (`120249183882130482`)
carried the account through August and September and then ran on hard: it closed
at **₹4,25,427.74 lifetime — nearly five times the ₹89,451.65 it showed at the
September cut — for 18,968 registrations at ₹22.43**. It is now PAUSED, last
delivery 19 November. It is still the cheapest registration on the account by a
wide margin.

**Three `Qualified Leads` campaigns replaced it**, appended to the end of `CID` at
indexes 9, 10 and 11 so no historical row re-labels itself:

| idx | Campaign | Status | Spend | Regs | Cost/reg |
|---|---|---|---|---|---|
| 9  | `Qualified Leads \| Campaign` (from 6 Nov) | **ACTIVE** | ₹1,01,119.99 | 3,263 | ₹30.99 |
| 11 | `Qualified Leads \| cost cap 30` (from 23 Nov) | **ACTIVE** | ₹86,644.24 | 3,516 | **₹24.64** |
| 10 | `Qualified Leads \|instagram reel` (21–30 Nov) | PAUSED | ₹4,053.72 | 32 | ₹126.68 |

**`cost cap 30` is the one that is working.** It buys a registration for ₹24.64
against ₹30.99 on `Qualified Leads | Campaign` — and an install for ₹10.61
against ₹14.82 — on comparable spend. The instagram-reel campaign was an
expensive experiment at ₹126.68 a registration and has been stopped.

Across the two live campaigns the last nine settled days (26 Nov – 4 Dec) took
₹90,096.28 for 3,663 registrations, **₹24.60 each** — the account is running
cheaper now than the old signups campaign managed on average.

`v5 - I am a med student`, the creative that carried the old campaign, closed at
**₹54,351.01** and is ARCHIVED.

## Archived ads are not returned by an unfiltered ad listing

**This nearly cost ₹65,551.01 on this refresh.** Four ads on campaign
`120249183882130482` are ARCHIVED — `v5 - I am a med student` (₹54,351.01),
`influencer direct video ad - Rheumatoid Arthritis` (₹10,460.96 on its ad id),
`influencer - 20oct` (₹631.34) and `E3-06 My entire AI stack` (₹107.70) — and an
ad-level pull without a status filter silently omits all of them. The campaign’s
ad rows then summed ₹65,551.01 short of its own lifetime total.

It looked exactly like the 23 September rename incident below — a top-spending ad
name vanishing while the totals still balanced at campaign level. It was not:
filtering `effective_status IN ["ARCHIVED","DELETED"]` returned all four with
their own ad ids and histories intact, and campaign 5 then reconciled to
₹4,25,427.74 **to the paisa**. Same trap as the archived *campaign* in
`halcyon-reports`. **Always pull the archived ads too, and reconcile ad sums
against the campaign total before concluding anything about a missing name.**

## A creative was swapped again on 25 November

`ads_account_get_activity_logs` (`event_category: "ad"`) records one **Ad
updated** event across the whole window since the last snapshot:

    25 Nov 2026, 8:12 AM  Ad updated  AI-04 Reel 4 (120250608613900482)
    old_value ["1655525292780496"] -> new_value ["1459320393060762"]

**There was no rename this time** — the ad kept its slot name while the creative
underneath it changed, which the name alone can never reveal. `AI-04 Reel 4` is
therefore split in `ADS` the same way the September swaps are: the retired
creative keeps 21–24 November (₹311.24) with status `REPLACED`, and the new one
carries 25 November onward (₹2,136.27). The two rows sum to the ad id’s
₹2,447.51 exactly.

The log was read in four windows to get under the 300-entry cap, covering
28 Sep – 5 Dec continuously. **No `Ad name updated` event appears anywhere in
it**, so no history was carried forward under a changed name on this refresh.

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

That is exactly how the three `Qualified Leads` campaigns were added on this
refresh — indexes 9, 10, 11, in first-delivery order, with `CID[0..8]` asserted
unchanged before writing.

`India | MBBS Students - influencers` (`120249585873390482`, index 8) is now
PAUSED. It closed at ₹7,700.08 for 160 registrations; its last delivery was
4 October.
