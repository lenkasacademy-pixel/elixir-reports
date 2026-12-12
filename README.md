# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 12 December 2026, 8:05 am IST.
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

**The account has been rebuilt since the last snapshot.** Lifetime spend is now
**Rs 7,32,940.48** across twelve campaigns that have delivered, for 62,648 app
installs and 28,542 registrations. Three campaigns are new and were **appended to
the end of `CID` as indexes 9, 10 and 11** so no historical row re-labels itself:

| idx | campaign | id | window | spend | regs | per reg |
|---|---|---|---|---|---|---|
| 9 | `Qualified Leads \| Campaign` | `120250327482630482` | from 6 Nov, **ACTIVE** | Rs 1,28,493.65 | 4,360 | Rs 29.47 |
| 10 | `Qualified Leads \| cost cap 30` | `120250636185980482` | from 23 Nov, **ACTIVE** | Rs 1,02,404.72 | 4,147 | Rs 24.69 |
| 11 | `Qualified Leads \|instagram reel` | `120250608611250482` | 21-30 Nov, PAUSED | Rs 4,053.72 | 32 | Rs 126.68 |

**The campaign that carried the account has stopped.** `India | MBBS Students -
Doctors | App Downloads | signups` (index 5) last delivered on **19 November** and
is PAUSED. It closes at **Rs 4,25,427.74 for 18,968 registrations, Rs 22.43 each**
— still the cheapest registration on the account by a wide margin, against
Rs 29.68 and Rs 24.65 on the two Qualified Leads campaigns that replaced it. Its
daily budget was cut Rs 6,000 -> Rs 4,500 on 9 Nov and -> Rs 3,500 on 10 Nov as the
money moved across (activity log, actor Abhijeet Lenka).

`India | MBBS Students - influencers` (index 8) stopped on **4 October** and is
PAUSED at Rs 7,700.08 / 160 registrations.

**`Qualified Leads | Campaign` was ramped hard in November**: Rs 2,000/day ->
Rs 3,000 (9 Nov) -> Rs 5,000 (10 Nov) -> Rs 6,000 (15 Nov) -> Rs 7,000 (17 Nov) ->
Rs 8,000 (18 Nov). `cost cap 30` opened straight onto Rs 8,000/day on 23 Nov. The
instagram-reel campaign had its budget cut Rs 3,000 -> Rs 500/day on 25 Nov and
stopped on the 30th; at **Rs 126.68 a registration** it is five times the account
average and is the one line worth questioning.

**14 November booked results on no spend at all.** The account served nothing that
day — Meta returns no `ad_account` row for it — but late-attributed installs and
registrations still landed on it. `DAILY` therefore carries zero-spend rows for
14 Nov, the same convention as `08-31`. Don't delete them; they are real results.

## ARCHIVED ads are invisible to an ordinary ad listing

**This bit the report on 11 Dec 2026, and the reconciliation is what caught it.**
Campaign 5's per-ad rows summed to **Rs 65,551.01 less** than the campaign total.
The missing money was in four ads that had been **ARCHIVED** at Meta:

| ad | id | archived | spend |
|---|---|---|---|
| `v5 - I am a med student` | `120249226764800482` | 15 Oct | Rs 54,351.01 |
| `influencer direct video ad - Rheumatoid Arthritis` | `120249212142170482` | 20 Oct | Rs 10,460.96 |
| `influencer - 20oct` | `120249988449500482` | 20 Oct | Rs 631.34 |
| `E3-06 My entire AI stack` | `120249711599010482` | 15 Oct | Rs 107.70 |

An unfiltered **ad**-level listing silently omits them, exactly the way an
unfiltered campaign listing omits archived campaigns in `halcyon-reports`. Always
pass `effective_status IN [..., "ARCHIVED", "DELETED"]` at ad level too.

**`filtering` is ignored alongside `time_increment`.** The same status filter on a
*daily* ad pull is dropped, so archived ads still do not come back. Fetch their
day rows by `object_ids` instead — that is how `v5` and the Rheumatoid Arthritis
ad get their `ADAY` history here.

**`v5` and the Rheumatoid Arthritis ad were archived, not renamed.** Both keep
their own names and ids, so nothing needed splitting this refresh; the two
historical creative-swap splits (`v4 - Ecg` / `v1 - male`) are unchanged, and
`influencer direct video ad - Rheumatoid Arthritis` is still carried as the
post-22-Sep half of ad `120249212142170482` (Rs 99.64 of a Rs 10,460.96 lifetime).

## The 200-row cap on ad-level daily pulls is real

A daily ad pull across four campaigns at once returned **exactly 214 rows and
silently dropped ten ads**, which showed up as `ADAY` failing to sum to `DAILY`.
Campaign 5 alone over the same window returned 332 rows without trouble. Keep each
daily pull to **one campaign, or to a named `object_ids` list**, and then assert
`sum(ADAY) == DAILY` per campaign per day — that assertion is the only thing that
catches it.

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
account, PAUSED, and has **still never delivered** (re-checked 12 Dec 2026): Meta
returns no spend, impression or result fields for it at all. So it is deliberately
left out of `CID` and `CAMP`. Add it the day it spends, **appended to the end of
`CID`** so no historical row re-labels itself.

**`CAMP` must stay in `CID`-index order.** `hDay()` reads `CAMP[r[1]][1]` for a day
row's campaign name, so sorting `CAMP` by spend silently mislabels every day row
and the "today so far" cards. The page does its own sorting for display.

**This snapshot reconciles with no residual drift outside the live window.** Every
campaign's `CAMP` totals equal the sums of its `ADS`, `DAILY` and `AGE` rows on
spend, impressions, installs and registrations. Campaign day rows equal the
`ad_account` daily totals on **133 of the 135 delivering days** on spend,
impressions, clicks, installs *and* registrations; the two that differ are
11 Dec (Rs 0.34 and 11 impressions) and the live part-day 12 Dec (Rs 20.06),
both inside Meta's ~48-hour revision window and both explained by the account
pull landing a few minutes after the campaign pull while the two ACTIVE
campaigns were still serving. `ADAY` equals `DAILY` per campaign per day exactly
on spend, installs and registrations for every settled day to 9 Dec; on 11 and
12 Dec it runs Rs 0.16 and Rs 9.20 ahead for the same reason.

Two historical gaps in `ADAY` were closed on this refresh and should stay closed:

- Campaign 5's first three days (27&ndash;29 Aug) had no `ADAY` rows at all, so the
  per-day ad sums were short by Rs 1,057.55 on days the charts do show. They were
  backfilled from a ranged ad-level pull.
- 22 Sep was one registration short of the campaign day total. Re-pulling that day
  **with archived ads included** showed Meta had since added a registration to
  `v5 - I am a med student`; the row was corrected. The same filter is why
  Rs 65,551.01 of the signups campaign reappeared in `ADS` &mdash; an ordinary ad
  listing silently omits ARCHIVED ads, so always widen `effective_status` when
  pulling ads, exactly as the campaign listing already does.

Two never-delivered placeholder ads in campaign 6 (`Test 4`, `Creative 1`, both
ADSET_PAUSED with no metrics at all) were dropped from `ADS`: each duplicates the
name of a sibling ad that did spend, and `hAd()` keys a row as campaign index plus
name, so the pair collided on one id. `ADS` now carries one row per spending
creative plus the two `REPLACED` rows the 22 September creative swap created.
