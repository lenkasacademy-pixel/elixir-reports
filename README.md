# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 17 December 2026, 8:00 am IST.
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

## What changed between 29 September and 17 December

**The account was rebuilt twice.** Lifetime spend went from **₹1,61,870.20 to
₹7,48,919.42** — 4.6x — and the campaign that drove the September report is no
longer running.

- **`India | MBBS Students - Doctors | App Downloads | signups`** (index 5) went on
  to spend **₹4,25,427.74** against ₹89,451.65 at the last snapshot. It is now the
  largest campaign on the account by a wide margin, and it **stopped on 15 November**
  (late-attributed installs and registrations trail to the 19th). It is PAUSED.
- **`India | MBBS Students - influencers`** (index 8) closed at ₹7,700.08 and is
  PAUSED; it last delivered on 4 October.
- **Three new `Qualified Leads` campaigns opened**, appended to `CID` as 9, 10 and 11
  in first-delivery order:

| # | Campaign | From | Status | Spend | Regs | Cost/reg |
|---|---|---|---|---|---|---|
| 9 | Qualified Leads \| Campaign | 6 Nov | **ACTIVE** | ₹1,41,919.27 | 4,892 | ₹29.01 |
| 10 | Qualified Leads \| Instagram reel | 21 Nov | PAUSED | ₹4,053.72 | 32 | ₹126.68 |
| 11 | Qualified Leads \| cost cap 30 | 23 Nov | **ACTIVE** | ₹1,04,958.04 | 4,251 | ₹24.69 |

**The ₹30 cost cap is working.** Campaign 11 buys a registration for **₹24.69**
against campaign 9's ₹29.01 and the old signups campaign's ₹22.43 — and it reaches
that on a 1.31% CTR against 0.97%. Worth putting more of the budget behind it.

**The Instagram-reel test should stay off.** ₹4,053.72 for 32 registrations is
**₹126.68 each**, five times the cost-cap campaign, on a 0.34% CTR.

## Archived ads disappear from the ad listing — ask for them by status

**This one cost a full reconciliation pass on this refresh.** `v5 - I am a med
student`, the biggest creative in the September report, has since been **archived**
at ₹54,351.01. An ordinary ad-level pull does not return it, and campaign 5's ad
rows came out **₹65,551.01 short** of its own lifetime total until archived ads were
asked for explicitly:

    filtering: effective_status IN ["ARCHIVED","DELETED", ...]

Four archived ads on campaign 5 carry real money: `v5 - I am a med student`
(₹54,351.01), `influencer direct video ad - Rheumatoid Arthritis` (₹10,460.96 on the
ad id, see below), `influencer - 20oct` (₹631.34) and `E3-06 My entire AI stack`
(₹107.70). With them the ad rows equal the campaign total **to the paisa**. This is
the same trap `halcyon-reports` hit with archived campaigns — it applies at ad level
too.

## The two REPLACED splits, and why they cannot be rebuilt by subtraction alone

The activity log records the creative swap of **22 September, 10:24 pm**: `v4 - Ecg`
became `influencer direct video ad - Rheumatoid Arthritis`, and `v1 - male` became
`influencer - hasaan`, each on the **same ad id**. Meta reports each pair under the
current name only, so this report splits them:

| Ad id | Retired row (frozen) | Current row |
|---|---|---|
| `120249212142170482` | `v4 - Ecg` — ₹10,361.32, REPLACED | `influencer direct video ad - Rheumatoid Arthritis` — ₹99.64 |
| `120249183882150482` | `v1 - male ( asking medicos how they study)` — ₹1,076.22, REPLACED | `influencer - hasaan` — ₹413.03 |

The retired rows are **frozen history and must not be re-pulled** — nothing can
produce them again. The current row is the ad id's total minus the retired row, and
that arithmetic is what proves the split is still right: `influencer - hasaan` came
back at exactly ₹413.03 again, confirming it has not spent since.

**Reach is the exception.** It is de-duplicated, so it cannot be split by
subtraction. The Rheumatoid row's reach (2,772) comes from a **ranged pull of that
creative's own run** (23 Sep onward), as the rule below requires; `influencer -
hasaan` keeps its published 8,886 because the ad id confirms zero spend since.

## Two live campaigns now, so the drift shows up in more places

The README used to say "a few rupees of drift on the one live campaign is expected".
There are now **two** live campaigns, and because `CAMP`, `ADS`, `AGE` and `DAILY`
come from separate reads taken minutes apart, the still-open part-day lands
differently in each. Measured on this refresh:

| Campaign | ADS vs CAMP | DAILY vs CAMP | AGE vs CAMP |
|---|---|---|---|
| 9 — Qualified Leads \| Campaign | +₹7.30 | +₹7.30 | +₹13.92 |
| 11 — Qualified Leads \| cost cap 30 | +₹2.73 | +₹2.73 | +₹5.10 |

That is at most **0.01% of the campaign**, all of it inside 17 December. The build
asserts the drift is under ₹30 and under 0.05% of impressions for an ACTIVE
campaign, and **exactly zero for a paused one**. Anything larger is a real error.

## Part-days settle, and they settle a long way

Both days that the September snapshot froze mid-flight have been re-pulled:

- **29 September** was published at ₹946.93 across the account from a part-day read
  of ₹363.16. Campaign 5 settled 349.67 → **890.76**, campaign 8 13.49 → **56.17**.
  The ad-level rows for that day were re-pulled too, or `ADAY` would no longer equal
  `DAILY`.
- **28 September** — the day *before* the old snapshot — was revised after
  publication by **+₹2.74 and +46 impressions** on campaign 5, with installs and
  registrations unchanged. It was found only because `CAMP` stopped equalling the sum
  of `DAILY`; it is worth re-pulling the two days either side of any old snapshot.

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
Still true at 17 Dec 2026.

## Zero-spend ad-days carry late-attributed conversions

`ADAY` fell short of `DAILY` on installs and registrations for 8, 9 and 10 December
until three ad-days with **zero spend and non-zero conversions** were added
(`E3-09 Asking medicos which AI app they trust` 8 Dec, `E3-08a 3 medical apps to 1`
9 and 10 Dec). Filtering an ad-level pull on `amount_spent > 0` drops exactly these
rows. Don't filter; drop empty rows locally instead.
