# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 10 December 2026, 8:10 am IST.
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

**What `ADAY` covers as of 10 Dec 2026:** campaign 5 (30 Aug – 29 Sep and 31 Oct – 19 Nov),
campaign 8 (30 Aug – 29 Sep), and campaigns 9 and 10 over the windows their split cards
actually read (25 Nov – 10 Dec and 23 Nov – 10 Dec). **Campaign 5 has a deliberate gap,
30 Sep – 30 Oct**: the card only reads a campaign's last 14 spending days, so filling the
gap would add ~400 rows nothing displays. The assertion below holds on every day `ADAY`
*does* contain — but if you ever widen the trend window past 14 days, fill the gap first,
or the split goes quietly partial, which is the same failure the paragraph above warns about.

**Assert `sum(ADAY) == DAILY` per campaign per settled day, on spend, installs AND
registrations — over the rows you inherited, not only the ones you add.** On this build
87 of 91 campaign-days are exact. The four that are not are campaigns 9 and 10 on 9 Dec
(+₹0.16 and +₹0.06, inside Meta's 48-hour window) and on 10 Dec, the part-day (+₹43.17
and +₹7.93) — `ADAY` was read a few minutes after `DAILY` and the live day kept moving.
**Four inherited September rows genuinely failed it** and were re-pulled: 22 Sep (one
late-attributed registration), 28 Sep (+₹2.74) and 29 Sep on campaigns 5 and 8, which was
a part-day at the last cut and has since settled. Running the check over the old rows is
what caught them.

**Re-pulling a window that spans a rename will relabel history.** Meta reports an ad id
under its *current* name for every day, including days it ran under an older name. That is
why the September rows here are re-pulled only from **22 Sep**, after the known `v1 - male`
→ `influencer - hasaan` and `v4 - Ecg` → Rheumatoid-Arthritis swaps, and why everything
before that is left exactly as captured.

## Where the account is, 10 December 2026

Lifetime media spend is **₹7,21,789.60** (+18% GST ₹1,29,922.13 = **₹8,51,711.73**
billed) for 61,651 installs at ₹11.71 and **28,100 registrations at ₹25.69**.
That is up from ₹1,54,217.24 at the 29 September cut — the account spent roughly
₹5.7 lakh in ten weeks, more than tripling its lifetime size.

**Three new campaigns, appended to `CID` as indexes 9, 10 and 11.** The two that
are still ACTIVE are the only live spend on the account:

| # | Campaign | Spend | Regs | Cost / reg | Status |
|---|---|---|---|---|---|
| 9 | `Qualified Leads \| Campaign` (`120250327482630482`) | ₹1,20,642.29 | 4,037 | ₹29.88 | ACTIVE, from 6 Nov |
| 10 | `Qualified Leads \| cost cap 30` (`120250636185980482`) | ₹99,105.20 | 4,028 | ₹24.60 | ACTIVE, from 23 Nov |
| 11 | `Qualified Leads \|instagram reel` (`120250608611250482`) | ₹4,053.72 | 32 | ₹126.68 | PAUSED, 21–30 Nov |

The active-only view (the page's default) is **₹2,19,747.49 for 8,065
registrations, ₹27.25 each**.

**`India | MBBS Students - Doctors | App Downloads | signups` (index 5) is where
most of the money went, and it is now PAUSED.** It grew from ₹89,451.65 to
**₹4,25,427.74** — ₹3,35,976.09 more — and stopped spending on **15 November**.
It is still 59% of lifetime account spend on its own. `India | MBBS Students -
influencers` (index 8) closed at ₹7,700.08 and last spent on 3 October.

**Cost per registration by month, whole account:** September ₹33.68 · October
**₹20.16** · November ₹26.49 · 1–9 December ₹25.79. October was the cheapest
month the account has had, on its heaviest spend (₹2,68,262.50).

**Eighteen new creatives.** `ANAME` went from 8 names to 26 and `ADS` from 44
rows to 92. The biggest single creative on the account is now
**`E3-08a 3 medical apps to 1`** — ₹1,26,819.57 for 6,053 registrations,
**₹20.95 each**, the best cost per registration of any creative over ₹10,000.
`influencer 20oct – Copy` on campaign 5 is cheaper still at **₹16.62** over
₹59,320.89. The ten `E3-xx` creatives were all created on **3 Oct 2026, 11:58 am**.

**No renames this time.** `ads_account_get_activity_logs` (`event_category: "ad"`)
returns **zero** `Ad name updated` events between 25 Sep and 10 Dec, so nothing
carried a history forward under a new name. The old names that disappeared from
the ad listing were simply **archived**, and an unfiltered ad listing omits them:
`v5 - I am a med student`, `influencer - 20oct`, `E3-06 My entire AI stack` and
the `v4 - Ecg` / Rheumatoid-Arthritis ad are all ARCHIVED and had to be fetched
with `effective_status IN ["ARCHIVED","DELETED"]`. **Always pull archived ads, or
the ad rows will not sum to the campaign.**

**The two historical `REPLACED` splits still reconcile exactly**, which is the
best evidence they were modelled correctly:

- `v1 - male` ₹1,076.22 + `influencer - hasaan` ₹413.03 = ₹1,489.25, which is
  exactly what Meta now reports for ad id `120249183882150482`.
- `v4 - Ecg` ₹10,361.32 + the Rheumatoid-Arthritis row ₹99.64 = ₹10,460.96,
  exactly ad id `120249212142170482`.

Both pairs also agree to the unit on impressions, clicks, link clicks, installs
and registrations. `v4 - Ecg` and `v1 - male` are carried forward untouched;
only the RA row moved (₹95.67 → ₹99.64) because its ad id kept trickling.

**One creative swap, on a small ad, with no rename to warn you.**
`AI-04 Reel 4` (`120250608613900482`, campaign 11) had its creative replaced on
**25 Nov 2026, 8:12 am** — `Ad updated`, old `['1655525292780496']` → new
`['1459320393060762']`. The ad kept its name, so the rename tell does not fire.
Its row (₹2,447.51, 22 registrations) therefore **mixes two creatives**: it ran
21–24 Nov on the first and 25–29 Nov on the second. It is left whole because the
documented split procedure keys off a rename and there is none, and because the
campaign is paused and the amounts are small — **but do not read that row as one
creative's performance.**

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
It is still the only campaign on the account in that state as of 10 Dec 2026; the three
`Qualified Leads` campaigns were appended as indexes 9, 10 and 11 on this refresh for
exactly that reason.
