# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 6 December 2026, 8:10 am IST.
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

**The account was rebuilt between the 29 September snapshot and this one, and the
report now covers twelve campaigns rather than nine.**

`India | MBBS Students - Doctors | App Downloads | signups` (index 5) carried the
account through October and most of November and closed at **₹4,25,427.74** — 61% of
everything the account has ever spent — for 40,640 installs and 18,968 registrations
at **₹22.43 each**, the best cost per registration of any campaign on the account. It
is now **PAUSED**.

Its budget moved to three new campaigns, all **appended to the end of `CID`** so no
historical row re-labels itself:

| idx | Campaign | Status | Spend | Regs | ₹/reg | CPM |
|---|---|---|---|---|---|---|
| 9 | `Qualified Leads \| Campaign` | **ACTIVE** | ₹1,01,716.79 | 3,290 | ₹30.92 | ₹40.51 |
| 10 | `Qualified Leads \| cost cap 30` | **ACTIVE** | ₹91,567.01 | 3,685 | **₹24.85** | ₹44.30 |
| 11 | `Qualified Leads \|instagram reel` | PAUSED | ₹4,053.72 | 32 | ₹126.68 | ₹52.19 |

The cost-cap campaign is buying registrations **20% cheaper** than its sibling on a
slightly dearer CPM, which means the difference is response, not price. The Instagram
reel test spent ₹4,053.72 for 32 registrations (₹126.68) and was stopped — five times
the account average, and the reels never got above a 0.34% CTR.

**Account lifetime is now ₹6,95,325.91** (₹8,20,484.57 with GST) for 59,175 installs
and 27,010 registrations — **₹25.74 per registration**, ₹11.75 per install. The
account spend by month: ₹70,797 (Aug), ₹92,624 (Sep), **₹2,68,263 (Oct)**, ₹2,22,061
(Nov), ₹41,424 (1–6 Dec). October was the peak and the cheapest month at **₹20.16 per
registration**; the two live campaigns are running at ₹26–29 in December.

## Archived ads disappear from the ad list — pull them explicitly

**This is the trap that bit this refresh.** Four ads have been archived since the last
snapshot, and an unfiltered ad-level read does not return them:

| Ad | Spend |
|---|---|
| `v5 - I am a med student` | ₹54,351.01 |
| `influencer direct video ad - Rheumatoid Arthritis` | ₹10,460.96 |
| `influencer - 20oct` | ₹631.34 |
| `E3-06 My entire AI stack` | ₹107.70 |

Together **₹65,551.01**. Without them the per-ad table fell *exactly* that far short of
its campaign totals — which is how it was caught. Filter
`effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED","CAMPAIGN_PAUSED", …]`
on the ad-level pull, the same lesson `halcyon-reports` learned about archived
campaigns.

## This time a vanished name was *not* a rename — check, don't assume

The 23 September refresh was burned by a rename that carried another creative's
history (see below). The opposite happened here, and the activity log is what settles
it: over the whole period `ads_account_get_activity_logs` (`event_category: "ad"`,
179 entries) records **zero "Ad name updated" events** — only 112 status changes, 51
post-review status updates and **16 "Ad created"**.

So `v5 - I am a med student` did not become `E3-08a 3 medical apps to 1`. `v5` was
archived (`Active → Deleted` in the log) and the eleven `E3-` creatives are genuinely
new ads created as a batch. **Pull the log before deciding either way** — the
arithmetic alone would not have told them apart, because both stories balance.

The two real creative swaps of **22 September, 10:24 PM** stay split exactly as the
previous refresh left them, and the split was re-confirmed arithmetically this time:
Meta's lifetime for ad object `120249183882150482` (₹1,489.25 / 36,807 impressions /
235 clicks / 195 link clicks / 97 installs / 33 registrations) equals the frozen
`v1 - male` row **plus** the published `influencer - hasaan` row on every single
field. Same for `v4 — Ecg` → `influencer direct video ad — Rheumatoid Arthritis`.
Post-swap **reach** cannot be derived by subtraction and comes from a ranged pull.

## The live part-day really does move

Concretely, this refresh: 6 December read **₹667.08** on the first account pull and
**₹799.37** on a later one minutes apart, with registrations moving too. `SNAP_DAY` is
`2026-12-06` and the page keeps it in its own row, out of every total and every rate
beside it. Never let it set a headline.

## ADAY is not populated for the two new live campaigns

`ADAY` still holds its historical rows for campaigns 5 and 8 (30 Aug – 29 Sep), and
all 37 of its `(day, campaign)` pairs reconcile against the refreshed `DAILY` to the
paisa on spend, impressions, installs **and** registrations. Four of those pairs had
drifted — Meta settled 22, 28 and 29 September after the last snapshot — and were
re-pulled at ad level to restore the invariant.

**It was not extended to campaigns 9 and 10.** That is the one part of this refresh
left undone, and it is deliberate rather than forgotten: it needs roughly 1,000
ad-day rows across 28 creatives, and the pulls repeatedly ran into the tool's
200-row cap and output limits. The consequence is contained and not misleading — the
"Creative by creative, window against window" card returns `""` when it has no
ad-day rows for a campaign's window, so the two new campaigns simply do not show
that card. **Everything else about their creatives is current**: `ADS` carries every
one of their creatives at lifetime, re-sorted, and reconciles to their campaign
totals. Populate `ADAY` for campaigns 9 and 10 next refresh if the two-window
creative split is wanted back.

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
