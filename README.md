# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 7 December 2026, 8:20 am IST.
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

## The account since the September snapshot

**This is a different regime from the ₹2,000/day account of late September.** On
3 Oct 2026 eleven new `E3-*` creatives went live in `India | MBBS Students - Doctors |
App Downloads | signups` (`120249183882130482`) and daily account spend went from about
₹1,100 to ₹12,000–₹14,000 from the 4th. That campaign last delivered on 15 Nov and is
now PAUSED at **₹4,25,427.74** lifetime. `India | MBBS Students - influencers`
(`120249585873390482`) last delivered on 4 Oct and is PAUSED at ₹7,700.08. The
₹3,000→₹1,000/day budget cut of 27 Sep and the ₹19.00 bid cap on the influencer ad set
are history; nothing after 3 Oct should be read against those days.

Three campaigns were added to `CID` on the 7 Dec refresh, **appended at indexes 9, 10
and 11** so no historical row re-labels itself:

| idx | id | name | first day | status |
|---|---|---|---|---|
| 9 | `120250327482630482` | Qualified Leads \| Campaign | 6 Nov | ACTIVE |
| 10 | `120250636185980482` | Qualified Leads \| cost cap 30 | 23 Nov | ACTIVE |
| 11 | `120250608611250482` | Qualified Leads \|instagram reel | 21 Nov | PAUSED, ran to 30 Nov |

**14 November billed nothing at all** — the whole account, every campaign, ₹0.00 — yet
still booked 13 installs and 31 registrations from clicks earned on earlier days. It
reads as a free day in any per-result table. The "cheapest day" guard already throws it
out (it carries none of the window's spend); do not quote it anywhere else either.

## Archived ads are not in an ordinary ad listing

**This bit the 7 Dec refresh.** `v5 - I am a med student` had ₹54,351.01 of lifetime
spend and simply vanished from the ad-level read. It had not been renamed — it was
**ARCHIVED**, and an unfiltered ad listing silently leaves archived and deleted ads out,
exactly as `halcyon-reports` found for campaigns. Filter
`effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED","CAMPAIGN_PAUSED","ADSET_PAUSED", ...]`
on every ad-level pull, lifetime and daily. Four ads on this account are archived and
carry ₹55,189.69 between them; without them the `ADS` rows are that much short of `CAMP`
and the reconciliation fails. The reconciliation is what catches it — it is not optional.

## A swap can also keep its name

On 25 Nov 2026 at 8:12 AM the creative on `AI-04 Reel 4` (`120250608613900482`, campaign
11) was replaced — `Ad updated`, `old_value ["1655525292780496"] -> new_value
["1459320393060762"]` — with **no** `Ad name updated` beside it. One ad id, two
creatives, one name, so the two-row split cannot be used: both halves would be called
the same thing and `ANAME` would collide. Its row therefore mixes the two creatives and
the masthead says so. If this ad ever matters, rename one half at Meta first.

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

The same rule is why the three November campaigns went in at indexes 9, 10 and 11 rather
than in spend order. Ads that have never delivered are left out of `ADS` for the same
reason the never-delivered campaign is left out of `CAMP`; the two all-zero `Test 4` /
`Creative 1` rows on campaign 6 are kept only because they were already published.
