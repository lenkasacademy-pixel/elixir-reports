# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 13 December 2026, 8:00 am IST.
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

## Where the account stands at this snapshot (13 Dec 2026)

Lifetime spend is **₹7,37,031.68** across **twelve** campaigns, up from ₹1,61,870.20 at the
29 September snapshot. The shape of the account changed completely in between:

| Campaign | Ran | Spend | Installs | Regs |
|---|---|---|---|---|
| `India \| MBBS Students - Doctors \| App Downloads \| signups` (idx 5) | 27 Aug – 19 Nov | ₹4,25,427.74 | 40,640 | 18,968 |
| `Qualified Leads \| Campaign` (idx 9) | 6 Nov – live | ₹1,31,882.03 | 9,695 | 4,485 |
| `Qualified Leads \| cost cap 30` (idx 10) | 23 Nov – live | ₹1,03,107.54 | 9,685 | 4,177 |
| `India \| MBBS Students - influencers` (idx 8) | 24 Sep – 4 Oct | ₹7,700.08 | 386 | 160 |
| `Qualified Leads \|instagram reel` (idx 11) | 21 – 29 Nov | ₹4,053.72 | 64 | 32 |

The original signups campaign took the account from late August to 19 November and is now
PAUSED. **Only the two `Qualified Leads` campaigns are still spending**, both on ₹8,000/day.
`instagram reel` was the one Instagram-placement test: it ran nine days at ₹52.19 CPM and
₹126.68 a registration — roughly five times the cost per registration of the two feed
campaigns — and was switched off.

**Three campaign ids were appended to `CID` at indexes 9, 10, 11.** Nothing before index 9
moved, so every historical `CAMP`, `ADS`, `DAILY`, `AGE` and `ADAY` row still points at the
campaign it always did.

### September, for reading the older day rows

A second campaign, **India | MBBS Students - influencers** (`120249585873390482`), opened on
24 Sep 2026 on its own ₹3,000/day budget alongside the original ₹3,000/day campaign, which is
why account spend roughly doubled that day. **Both budgets were cut on 27 Sep 2026 at 7:36 am**
to ₹1,000/day each (activity log, Power Editor, actor Abhijeet Lenka), taking the account cap
from ₹6,000/day to ₹2,000. The 27th, the first day under the cap, settled at ₹1,939.44 for 64
registrations, ₹30.30 each, against ₹41.74 on the 26th at three times the spend. **28 Sep is
not a fair comparison**: it spent only ₹709.48 (31 registrations) because delivery thinned all
day and all but stopped from 3 pm to 9 pm, resuming only after ₹30,000 was added to the prepaid
balance at 9:32 pm. Watch the balance: a stall like that looks like a cheap day in the tables.
`influencer - hasaan` was switched off in the main campaign at 9:25 pm on 26 Sep.

### Traps this refresh hit

- **Archived ads vanish by default.** A campaign-5 ad list filtered the usual way came back
  **₹65,551.01 short** of the campaign lifetime. The missing rows were ARCHIVED: `v5 - I am a
  med student` (₹54,351.01), `influencer direct video ad - Rheumatoid Arthritis` (₹10,460.96),
  `influencer - 20oct` (₹631.34) and `E3-06 My entire AI stack` (₹107.70). Always pass
  `effective_status IN [… "ARCHIVED","DELETED"]` at ad level, or `ADS` silently under-reports.
- **Ad-level `time_increment` responses paginate silently.** A combined four-campaign pull
  returned a non-null `next_cursor` and covered two campaigns partially. Pull ad-daily **one
  campaign at a time** and check `pagination.next_cursor` is null on each.
- **The ad-daily window must start on the campaign's first day, not its first *busy* day.**
  `ADAY` had never covered 27–29 Aug for campaign 5, which is why its ad rows sat ₹757.12 under
  `v2 - Female`'s lifetime. Those three days are now included and the ad rows tie exactly.
- **No rename or creative swap happened this period.** `v5 - I am a med student` and `v4 - Ecg`
  dropping out of ad-level reads was ARCHIVED status, not a rename. Confirmed against
  `ads_account_get_activity_logs` (`event_category: "ad"`, since 28 Sep): 103 entries, all of
  them status changes or one ad creation — **zero `Ad name updated` and zero `Ad updated`**.
  `ANAME` keeps its first eight names at their original indexes; 25 new creative names were
  **appended**.

### The live part-day, and what still does not tie

`SNAP_DAY` is `2026-12-13`, a part day. Ad-level day rows equal campaign day rows **exactly on
spend, impressions, installs and registrations for every settled day**, including the part day
this time. Campaign day sums equal the `level: "ad_account"` daily totals to the paisa on both
spend and impressions for all 136 delivering days, and the twelve campaigns sum to the account
lifetime exactly (₹7,37,031.68 / 17,801,060 impressions).

Two residuals remain, both on the two still-live campaigns and both Meta's own, caused by the
part-day moving between calls seconds apart:

- `Qualified Leads | Campaign`: age-band spend sums **₹13.08 over** the campaign lifetime, and
  its age bands carry 2 more installs and 2 more registrations than the campaign total.
- `Qualified Leads | cost cap 30`: ad rows sum **₹0.24 under**, age bands **₹0.59 over**.

Everything else balances to ₹0.00. Do not chase these: re-pulling moves the part-day again.
Verified example from an earlier refresh — an account's part-day moved ₹28.35 between two calls
minutes apart.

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
