# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 26 December 2026, 8:00 am IST.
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

## The account is five times the size it was (26 Dec 2026)

Lifetime spend is **₹8,81,599.15** against ₹1,61,870 at the 29 September snapshot, and
**fifteen** campaigns have delivery behind them against nine. Registrations are 35,512
at **₹24.83** each.

**Six campaigns opened after the last snapshot** and are appended to the end of `CID`
(indexes 9–14) so no historical row re-labels itself:

| # | Campaign | Spend | Regs | Per reg | Status |
|---|---|---|---|---|---|
| 9 | Qualified Leads \| Campaign | ₹1,86,149.35 | 6,773 | ₹27.49 | **ACTIVE** ₹8,000/day |
| 10 | Qualified Leads \| cost cap 30 | ₹1,05,408.21 | 4,268 | ₹24.70 | paused 23 Dec |
| 11 | Qualified Leads \| instagram reel | ₹4,053.72 | 32 | **₹126.68** | paused 30 Nov |
| 12 | New camp - with faceless and ai videos | ₹57,132.09 | 2,317 | ₹24.66 | **ACTIVE** ₹6,000/day |
| 13 | iOS \| Worldwide \| Qualified Leads | ₹29,734.78 | 2,060 | **₹14.43** | **ACTIVE** ₹4,500/day |
| 14 | Volume \| Low-cost countries \| Qualified Leads | ₹1,132.61 | 59 | ₹19.20 | **ACTIVE** ₹2,000/day |

Two things stand out and both are worth acting on:

- **`iOS | Worldwide | Qualified Leads` is the cheapest line on the account at ₹14.43 a
  registration**, against an account average of ₹24.83 — but it is eight days old and
  carries only ₹4,500/day. Watch it for another week before moving budget, then move it.
- **`Qualified Leads | instagram reel` cost ₹126.68 a registration**, five times the
  account average, on ₹4,053.72 over eight days. It is paused. Leave it paused.

**The old main campaign has stopped.** `India | MBBS Students - Doctors | App Downloads |
signups` grew from ₹89,451.65 to **₹4,25,428** — still the largest campaign on the
account — and last spent on **19 November**. `India | MBBS Students - influencers`
(index 8) stopped on 4 October at ₹7,700.08.

**Four campaigns were still spending when this snapshot was taken**, carrying
₹20,500/day between them. Their figures move on from here, so expect their day totals
to trail the campaign header by a few rupees — see the drift note below.

### Drift between reads is now normal, because four campaigns are live

With four campaigns delivering, no two API calls taken minutes apart agree exactly. On
this refresh:

- `CAMP` (one lifetime pull) against `ADS` (a later ad pull): **+₹27.63** on campaign 9,
  +₹21.17 on 12, +₹19.47 on 13, +₹0.25 on 14. **Every paused campaign reconciles to the
  paisa**, which is the check that matters.
- `ADAY` against `DAILY`: exact on **70 of 77** campaign-days. The seven that differ are
  the 26 Dec part-day (up to +₹26.30) and 25 Dec (₹0.07–₹0.42 on three campaigns).
- The 26 Dec part-day read ₹4,012.32 at the account pull and ₹4,499.67 by the time the
  campaign and ad pulls ran, ~35 minutes later. At ₹20,500/day that is about right. **It
  is excluded from every headline total**, which is the whole point of the rule.

Do not chase these to zero by re-pulling; the target moves. Assert that paused campaigns
are exact and that drift is confined to live ones.

The page carries `noindex, nofollow` so it stays out of search results.

A live version of the same report — one that queries Meta each time it is opened — is kept
as a private Claude artifact rather than here.

## A rename can hide a creative swap — check the activity log

**This bit the report on 23 Sep 2026 and the correction must be carried forward by hand
at every refresh.** Two ads on campaign 5 had their *creative replaced on the same ad id*
on 22 September 2026. Meta reports the whole history under the ad's **current** name, so a
naive refresh re-attributes the old creative's results to the new one.

Both splits are still in `ADS` and both were re-derived this refresh from ranged pulls
either side of the swap date:

| Ad id | ≤ 22 Sep (status `REPLACED`) | ≥ 23 Sep (the new creative) |
|---|---|---|
| `120249212142170482` | **v4 - Ecg** — ₹10,367.95, 837 installs, 313 regs | **influencer direct video ad - Rheumatoid Arthritis** — ₹93.01, **0 installs, 0 regs** |
| `120249183882150482` | **v1 - male ( asking medicos how they study)** — ₹1,090.61, 88 installs, 29 regs | **influencer - hasaan** — ₹398.64, 9 installs, 4 regs |

Each pair sums to the single figure Meta now reports for that ad id (₹10,460.96 and
₹1,489.25), and **the installs and registrations in each retired half match the figures
published in September exactly** — that is the check that the boundary is right.

**The replacement creative still has nothing to show.** Three months after the swap,
*influencer direct video ad - Rheumatoid Arthritis* has earned ₹93.01 and produced
**no installs and no registrations at all**. It is archived. That is worth saying to the
client plainly: the swap cost them the ad that had produced 837 installs.

The tell, from `ads_account_get_activity_logs` (`event_category: "ad"`), is that a pure
rename never triggers Pending Review:

    Ad updated        old_value ["2154354885490353"] -> new_value ["956543453540710"]
    Ad name updated   "v4 - Ecg" -> "influencer direct video ad - Rheumatoid Arthritis"
    Ad status updated Inactive -> Pending Process -> Pending Review -> Active

**If a name changed, pull the activity log before carrying history forward.** Split the ad
in two at the swap date, **append** the new names to `ANAME` while restoring the old names
at their original indexes, and keep the boundary at **≤ 22 Sep / ≥ 23 Sep** — that is the
boundary the published figures use, whatever the prose elsewhere says about "to 21
September".

## ARCHIVED ads and ads disappear from an unfiltered listing

**This cost two separate corrections on the 26 Dec refresh, and the reconciliation caught
both.** An ad-level listing without an explicit `effective_status` filter silently omits
ARCHIVED ads:

- `ADS` was **₹55,090.05 short on campaign 5** (installs −3,995, regs −1,753). The three
  missing ads were all ARCHIVED: *v5 - I am a med student* (₹54,351.01),
  *influencer - 20oct* (₹631.34) and *E3-06 My entire AI stack* (₹107.70). The
  CAMP-vs-ADS assertion is what found it.
- The ad-day pull for campaign 9 dropped *E3-08a 3 medical apps to 1* entirely, which put
  **₹3,237.04 of 12 November** into no ad row at all. The `DAILY`-vs-`level: "ad_account"`
  reconciliation is what found it — the day was ₹3,237.04 short against the account's own
  total.

**Always pass `effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED", ...]` on every
ad and campaign listing, and always reconcile day rows against the account's own daily
totals.** Neither error is visible in the numbers themselves; both only show up against an
independent total.

## Campaigns not in the report

`India | Influencer Videos | App Registrations` (`120249585723440482`) is on the
account, PAUSED, and has **still never delivered**: Meta returns no spend, impression or
result fields for it at all, and a ranged daily pull over November and December returns an
empty array. So it stays out of `CID` and `CAMP`. Add it the day it spends, **appended to
the end of `CID`** so no historical row re-labels itself.

## What the DAILY window covers

`DAILY` runs **31 Jul – 26 Dec 2026** (277 campaign-day rows) and reconciles against
`level: "ad_account"` daily totals on spend **and** impressions for every settled day.
Note that `CAMP` is a `date_preset: "maximum"` pull and so includes **₹455.78 of spend
before 31 July** that no `DAILY` row carries; that gap is pre-existing and is why the
account-level lifetime (₹8,81,599.15) is slightly above the sum of the day rows
(₹8,81,143.37 over the window).
