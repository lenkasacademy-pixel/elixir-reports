# Elixir ads reports

Client-facing performance reports for Elixir Social's Meta ads (account 1358051173168970).

- `index.html` — **Creative Ledger**, a lifetime creative-wise report snapshotted 8 December 2026, 9:11 am IST.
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

**Where the account is now (8 Dec 2026).** The original campaign
`India | MBBS Students - Doctors | App Downloads | signups` last spent on 19 Nov and is
paused; it carries ₹4,25,427.74 of the account's ₹7,11,455.14 lifetime. Three
**Qualified Leads** campaigns were added and two of them are live:
`Qualified Leads | Campaign` (`120250327482630482`, from 6 Nov) and
`Qualified Leads | cost cap 30` (`120250636185980482`, from 23 Nov), with
`Qualified Leads |instagram reel` (`120250608611250482`) paused after 21&ndash;30 Nov.
`ADAY` now covers those two live campaigns plus the whole run of campaigns 5 and 8;
everything below about September is history, kept because the tables still show it.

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
spent only ₹712.22 (31 registrations, ₹22.98 each) because delivery thinned all day and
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

**The boundary for the 22 Sep 2026 swap is `day < "09-22"` keeps the old name.** Splitting a
fresh ad-level daily pull on that date reproduces the published `v4 - Ecg`, `v1 - male` and
`influencer - hasaan` rows to the paisa, which is the check that the boundary is right.

and **append** the new names to `ANAME` while restoring the old names at their
original indexes — every historical `ADAY` row still points at the creative that
actually ran.

## A deleted ad still counts — keep it, do not drop it

**This bit the refresh on 8 Dec 2026.** Four ads in
`India | MBBS Students - Doctors | App Downloads | signups` were deleted at Meta in
October by Abhijeet Lenka (activity log, `event_category: "ad"`, `new_value: "Deleted"`):

    15 Oct 2026, 7:39 AM   v5 - I am a med student                            120249226764800482
    15 Oct 2026, 7:39 AM   E3-06 My entire AI stack                           120249711599010482
    20 Oct 2026, 7:27 AM   influencer direct video ad - Rheumatoid Arthritis  120249212142170482
    20 Oct 2026, 2:01 PM   influencer - 20oct                                 120249988449500482

**A deleted ad disappears from every list query but keeps its spend in the campaign
total.** An ad-level read — with or without a `campaign.id` filter — returned 18 ads for
that campaign summing to ₹3,59,876.73 against a campaign total of ₹4,25,427.74. The
₹65,551.01 gap was exactly these four.

They are still readable one at a time: pass the ad ids to `object_ids` and they come back
with `effective_status: "ARCHIVED"` and their full lifetime. Their four lifetimes summed
to ₹65,551.01 to the paisa, which is how the gap was closed.

So **never reconcile the creative tables against the ad list alone** — reconcile against
the campaign total, and when it is short, read the activity log for deletions and pull the
missing ids directly. The four are carried here with status `ARCHIVED`; dropping them
would leave the creative tables ₹65,551.01 short of the campaign they belong to, and
would quietly delete three months of a creative's history from a ledger whose whole job
is to keep it.

Note that two of the four are also swap halves: ad `120249212142170482` is `v4 - Ecg`
up to 21 Sep and `influencer direct video ad - Rheumatoid Arthritis` from 22 Sep, so the
retired half keeps status `REPLACED` and only the live half became `ARCHIVED`.

## Where this snapshot does not tie exactly

`CAMP`, `ADS`, `DAILY` and `AGE` agree to ₹0.00 and to the unit on impressions, installs
and registrations for all twelve campaigns. `ADAY` is the one array that lags: its
ad-level day rows were read a few minutes before the lifetime reads, and 8 December was
still accruing, so for the two live campaigns `ADAY` trails `ADS` by ₹43.87 (`Qualified
Leads | Campaign`) and ₹5.04 (`Qualified Leads | cost cap 30`) — ₹48.91 on an account
lifetime of ₹7,11,455.14. All of it sits on the 8 December row, which the page shows
separately as *part day so far* and leaves out of every total and rate, so no published
figure moves. There is no way to make a live part-day tie exactly without either
re-reading everything in the same instant, which Meta does not offer, or writing a
derived number into a client-facing ledger, which is worse. Expect it, and check that it
stays confined to `SNAP_DAY`.

## Campaigns not in the report

`India | Influencer Videos | App Registrations` (`120249585723440482`) is on the
account, PAUSED, and has **never delivered**: Meta returns no spend, impression or
result fields for it at all. So it is deliberately left out of `CID` and `CAMP`. Add it
the day it spends, **appended to the end of `CID`** so no historical row re-labels itself.
