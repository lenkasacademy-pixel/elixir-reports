# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 23 December 2026, 8:00 am IST.
  Self-contained: the figures are baked into the file, so it needs no network and no connector.
  Campaign rail, per-ad tables, day-by-day, age bands, and the GST-inclusive billing line.
  Defaults to the campaigns that are active; a switch shows all fifteen.

## Where the account stands at this snapshot

Lifetime **₹8,18,524.59** for **70,857 installs and 32,453 registrations** —
**₹25.22 a registration** over the account's whole life, and ₹9,65,859 billed with
GST. Fifteen campaigns have delivered; four were still spending when this was taken.
(Meta's own account-level lifetime figure read ₹8,18,466.00 a few minutes earlier in
the same refresh — the difference is 23 December still settling.)

**The account has been rebuilt since September.** Every `India | …` campaign is now
paused. The largest of them, `India | MBBS Students - Doctors | App Downloads |
signups` (`120249183882130482`), ran on to **19 November** and closed at
**₹4,25,428 for 18,968 registrations** — still the biggest single campaign on the
account, and nearly five times the ₹89,452 it showed in September.

Six campaigns have been added and are appended to `CID` at indexes 9–14:

| idx | Campaign | Status | Spend | Regs |
|---|---|---|---|---|
| 9 | `Qualified Leads \| Campaign` | ACTIVE | ₹1,58,153 | 5,515 |
| 11 | `Qualified Leads \| cost cap 30` | PAUSED | ₹1,05,408 | 4,268 |
| 12 | `New camp - with faceless and ai videos` | ACTIVE | ₹37,500 | 1,485 |
| 14 | `iOS \| Worldwide \| Qualified Leads` | ACTIVE | ₹14,515 | 1,105 |
| 10 | `Qualified Leads \|instagram reel` | PAUSED | ₹4,054 | 32 |
| 13 | `Volume \| Low-cost countries \| Qualified Leads` | ACTIVE | ₹906 | 45 |

The *Qualified Leads* generation opened on 6 November; the December wave
(`New camp`, `iOS | Worldwide`, `Volume | Low-cost`) opened on the 17th and 19th.
`iOS | Worldwide` is worth watching: **1,105 registrations from 1,484 installs**, a
74% install→registration rate against the account's 46%.

**Four live campaigns means four part-days.** `CAMP`, `ADS` and `AGE` are lifetime
(`date_preset: "maximum"`) and each is a separate reading. On the campaigns that
have stopped they agree to the paisa. On the four still delivering they can differ
by up to **₹40**, because the readings were taken minutes apart while 23 December
was still settling — the account's own figure for that day moved while this refresh
was running. `CAMP` is built from the `DAILY` rows so that `CAMP == DAILY` exactly;
treat `ADS` and `AGE` as the same money read a few minutes later.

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

**India | MBBS Students - influencers** (`120249585873390482`) stopped on 4 Oct 2026
and closed at ₹7,700.08 for 160 registrations. It is PAUSED.

**The September budget story is over.** The ₹3,000→₹1,000 cut of 27 Sep and the
prepaid-balance stall of the 28th are in git history; neither constrains the account
now. Daily account spend has run between ₹1,500 and ₹16,600 since, and the last four
days (19–22 Dec) are the heaviest the account has ever had — ₹10,892, ₹15,468,
₹16,586 and ₹14,885 — all of it behind the December campaigns.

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
account, PAUSED, and has **still never delivered**: Meta returns no spend, impression or
result fields for it at all. So it is deliberately left out of `CID` and `CAMP`. Add it
the day it spends, **appended to the end of `CID`** so no historical row re-labels itself.

## `ADAY` carries only the live campaigns' recent window

`ADAY` used to hold ad-level day rows back to 30 August for campaigns 5 and 8. Both are
now dead, and `windows()` only ever reads **the last 8 settled days** of a campaign, so
those rows could never render again. This refresh replaces them with **12–23 December for
the four campaigns still running** (indexes 9, 12, 13, 14) — 158 rows instead of a growing
tail. Keep it that way: when a campaign stops, its `ADAY` rows can go with it.

`ADAY` reconciles against `DAILY` per campaign per settled day on spend, installs **and**
registrations. On 23 December, the part-day, spend differs by a few rupees between the two
readings while installs and registrations still agree exactly.
