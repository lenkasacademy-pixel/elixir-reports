# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 15 December 2026, 8:00 am IST.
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

## Status at the 15 Dec 2026 snapshot

**The account has taken ₹7,42,935.02 across twelve campaigns**, up from
₹1,61,870.20 at the September snapshot — 63,601 installs and 28,958
registrations, ₹25.66 a registration lifetime. The day range is 31 Jul – 15 Dec
2026; **15 December is a part-day** and is held out of every window total.

**Three campaigns opened in November and `CID` grew from nine to twelve** (appended
at the end, as it must be):

| Campaign | Opened | Spend | Regs | Each | Status |
|---|---|---|---|---|---|
| `Qualified Leads \| Campaign` | 6 Nov | ₹1,36,495.79 | 4,692 | ₹29.09 | **ACTIVE** |
| `Qualified Leads \| cost cap 30` | 23 Nov | ₹1,04,397.12 | 4,231 | **₹24.67** | **ACTIVE** |
| `Qualified Leads \| instagram reel` | 21 Nov | ₹4,053.72 | 32 | ₹126.68 | PAUSED 29 Nov |

Those two ACTIVE campaigns are the only live ones; everything else is paused.

**`India | MBBS Students - Doctors | App Downloads | signups` closed at
₹4,25,427.74** — nearly five times its September figure — and is now PAUSED. It
ran until 19 November, peaked at ₹14,846.11 on 4 October, and still has the best
cost per registration of any large campaign at **₹22.43**. The influencer campaign
closed at ₹7,700.08 after four more days (₹99.42) in early October.

**The reel campaign is the one to look at.** ₹4,053.72 bought 32 registrations at
₹126.68 each against ₹24–₹29 everywhere else, on a 0.34% CTR against ~1%. It was
paused on 29 November; nothing suggests it should come back as it was.

## Archived ads are not returned by an unfiltered ad listing

**This cost ₹65,551.01 on the 15 Dec refresh.** The ad-level read for
`India | MBBS Students - Doctors | App Downloads | signups` summed to
₹3,59,876.73 against a campaign total of ₹4,25,427.74. Nothing was wrong with the
campaign figure — four of its ads are **ARCHIVED** and an unfiltered ad listing
silently omits them:

| Ad | Spend |
|---|---|
| `v5 - I am a med student` | ₹54,351.01 |
| `influencer direct video ad - Rheumatoid Arthritis` | ₹10,460.96 |
| `influencer - 20oct` | ₹631.34 |
| `E3-06 My entire AI stack` | ₹107.70 |

Filter `effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED", ...]` on every
ad-level pull. This is the same trap `halcyon-reports` hit with archived
*campaigns*; it applies to ads too. The campaign-vs-ads reconciliation is what
caught it, which is why that assertion is not optional.

**It also answers the rename question cheaply.** `v5 - I am a med student` had
vanished from the ad list, which is exactly what a rename looks like. It had not
been renamed — it was archived under its own name, and once archived ads were
included the ad rows equalled the campaign total to the paisa. No ad was renamed
between 29 Sep and 15 Dec; the activity log shows no `Ad name updated` event and
the two September creative swaps are still carried split, as below.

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
Still true at the 15 Dec 2026 snapshot.

The three November campaigns were added this way — appended as indexes 9, 10 and 11,
leaving indexes 0–8 exactly where they were.

## Known drift at this snapshot

`CAMP` and `DAILY` agree to the paisa on all twelve campaigns, and `DAILY` equals
Meta's own `level: "ad_account"` daily totals on **both spend and impressions for
all 138 days**. `ADS` and `AGE` were pulled minutes later and run a little ahead on
the two ACTIVE campaigns only — at most **₹9.74** — because Meta was still settling
15 December between calls. `ADAY` matches `DAILY` exactly on every settled day except
14 December (₹0.11 and ₹0.22, inside Meta's ~48h window); installs and registrations
match exactly on every day, part-day included. Anything larger than this is a real
error, not settling.
