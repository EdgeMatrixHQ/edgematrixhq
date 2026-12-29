
## 2026-12-01 — overnight run 2: queue cleared

**Sources completed this run (all read at the primary site, via Claude in Chrome, read-only):**

| Source | Series added | Dates | Horizon |
|---|---|---|---|
| bls.gov JOLTS schedule | USD_JOLTS | 13 | Dec 2027 |
| ismworld.org report release calendar | USD_ISM_MFG, USD_ISM_SERVICES | 1 + 1 | **2026 only — ISM has not posted 2027** |
| census.gov economic indicator calendar (2026 + 2027 list views) | USD_RETAIL_SALES, USD_DURABLE_GOODS, USD_HOUSING_STARTS | 13 each = 39 | Dec 2027 |
| bankofengland.co.uk upcoming MPC dates | GBP_BOE | 9 | Dec 2027 |
| boj.or.jp MPM schedule | JPY_BOJ | 9 | Dec 2027 |
| rba.gov.au board meeting schedules | AUD_RBA | 17 | Dec 2028 |
| rbnz.govt.nz OCR decision dates to Feb 2028 | NZD_RBNZ | 10 | Feb 2028 |
| bankofcanada.ca policy interest rate | CAD_BOC | 9 | Dec 2027 |
| snb.ch event schedule | CHF_SNB | 9 | Dec 2028 |
| ons.gov.uk release calendar API | GBP_CPI, GBP_LABOUR | 25 + 13 = 38 | Jan 2029 / Dec 2027 |
| ec.europa.eu/eurostat release calendar | EUR_FLASH_CPI | 13 | Dec 2027 |
| abs.gov.au future releases | AUD_CPI, AUD_LABOUR_FORCE | 6 + 6 = 12 | **May 2027 (6-month rolling)** |
| statcan.gc.ca 2026-2027 major economic releases | CAD_CPI, CAD_LABOUR_FORCE | 4 + 4 = 8 | **Mar 2027** |
| statistik.admin.ch agenda (BFS) | CHF_CPI | 14 | Jan 2028 |

**File state:** 25 series blocks, 261 dates, all with a source URL and a readOn date. Verified to parse as JSON after writing (read back from the Windows path, not the sandbox mount).

**Sources skipped:** none. `_STILL_NEEDED` is now empty.

**Machine-readable feeds found** (recorded in the relevant blocks — these make next year's refresh automatic rather than manual):
- BLS: `https://www.bls.gov/schedule/news_release/bls.ics`
- ONS: `https://api.beta.ons.gov.uk/v1/search/releases?release-type=type-upcoming&limit=50&offset=0&sort=release_date_asc` — returns JSON, paginated, with release_date in UTC
- BFS: `https://statistik.admin.ch/de/rss/agenda` — RSS, last 20 entries only

**Two traps hit and resolved, both the one-day-off kind:**
1. **Eurostat.** The release calendar renders each item with a date string one day EARLIER than the day cell it sits in. Resolved by checking a release that has already happened: the October 2026 flash estimate sits under 2026-11-04, and Eurostat's own news item reads "PUBLISHED: 4 November 2026". The day cell is correct; the in-item date string is not and must never be used.
2. **Two-day central bank meetings.** BoJ, RBA — day two (the decision day) is what is recorded, per the brief.

**Deliberate gaps preserved, not filled:**
- JOLTS has two releases in March 2027, none in April 2027, two in June and two in August. That is what BLS published.
- ONS publishes no May 2028 CPI release (gap between 2028-04-19 and 2028-06-21).
- ABS lists no CPI release in December 2026 and two in January 2027.

**Dates sound, TIMES not confirmed by the source page** — flagged in-file with `"timeVerified": false`, needs a decision before display: GBP_BOE (12:00 assumed), JPY_BOJ (no fixed time published at all, left null), AUD_RBA (14:30 assumed), CAD_BOC (09:45 assumed), EUR_FLASH_CPI (11:00 assumed). Times ARE confirmed from the source for: JOLTS, ISM, Census, RBNZ, SNB, ONS, ABS, StatCan, BFS.

**What remains:** nothing in the gathering queue. Next step is wiring `calendar-sources.json` into `news.html` and re-launching the calendar. `NEWS_LIVE` is still false and the `.tl-rebuild` panel is untouched, as instructed. See `_REFRESH_WHEN_PUBLISHED` in the JSON for the re-read schedule (ISM 2027 is the nearest).

## 2026-12-02 — scheduled run 3: no-op, queue already empty

Scheduled task fired. Read `calendar-sources.json` from the Windows path with the file
tools; it parses, and `_STILL_NEEDED` is empty (USD, centralBanks, nonUSD all `[]`,
status "Source gathering COMPLETE as of 2026-12-01").

File state unchanged: **25 series blocks, 261 dates**, every block with a `source` URL
and a `readOn` date. Nothing added, nothing edited, no commit made — there was nothing
in the queue to transcribe, and re-reading sources already banked would only risk
corrupting good data.

**Sources read this run:** none. **Dates added:** 0. **Skipped:** none outstanding.

**What remains:** no gathering work. The next step is not transcription, it is wiring
`calendar-sources.json` into `news.html` and re-launching the calendar. `NEWS_LIVE`
remains false and the `.tl-rebuild` panel is untouched, per the brief.

**Recommendation:** turn this scheduled task off. It will otherwise fire nightly and do
nothing. The only future transcription work is the annual refresh tracked in
`_REFRESH_WHEN_PUBLISHED` — nearest is the ISM 2027 calendar, which ismworld.org had
not posted as of 2026-12-01. That is a once-a-year job, better as a reminder than a
nightly run.

## 2026-12-03 — scheduled run 4: no-op, queue still empty

Fired again. `calendar-sources.json` read from the Windows path with the file tools
(staged copy, not the sandbox mount): parses as valid JSON, **25 series blocks, 261
dates**, every block carrying a `source` URL and a `readOn` date. `_STILL_NEEDED` is
empty. Nothing added, nothing edited, no commit.

**Claude in Chrome was unreachable this run** (extension not connected — PC awake, the
desktop bridge and file access worked fine). Per the brief that is a clean abort for
browser work, so no source was opened in Chrome.

One check was worth making anyway, since both ISM blocks hold a single stale date each
and ISM is the nearest item in `_REFRESH_WHEN_PUBLISHED`: the ismworld.org report
release calendar was read directly (public page, no sign-in). It still publishes
**2026 only** — the table is titled "2026 ISM PMI Reports Release Dates" and no 2027
row exists. So `nextYearNotPublished: true` on `USD_ISM_MFG` and `USD_ISM_SERVICES`
remains correct, and there was nothing to transcribe. The ISM blocks' `readOn` was
deliberately left at 2026-12-01 rather than rewriting a correct file for a cosmetic
field.

**Sources read:** 1 (ismworld.org, yielded 0 new dates). **Dates added:** 0.

**What remains:** no gathering work, and none will exist until an agency posts a new
year. After today both ISM dates in the file are in the past, so ISM Manufacturing and
ISM Services will have zero forward dates until ismworld.org posts 2027 — worth knowing
before the calendar goes live.

**Recommendation, second time:** turn this scheduled task off. Four firings, three of
them no-ops. The remaining work is not transcription, it is wiring
`calendar-sources.json` into `news.html` and re-launching the calendar — a Nicks
decision, not an overnight job. Replace this nightly task with a quarterly reminder to
re-read `_REFRESH_WHEN_PUBLISHED` (ISM 2027 first, then ABS and StatCan horizons).

## 2026-12-04 — scheduled run 5: no-op, queue still empty; ISM now has zero forward dates

Fired again. `calendar-sources.json` read from the Windows path with the file tools
(bridge-staged copy, never the sandbox mount): parses as valid JSON, **25 series blocks,
261 dates**, and every block carries both a `source` URL and a `readOn` date.
`_STILL_NEEDED` is empty (USD, centralBanks, nonUSD all `[]`). Nothing added, nothing
edited, no commit. Working tree is otherwise clean; no `.git` lock files were created.

**Sources read this run:** 1 — ismworld.org report release calendar, via Claude in
Chrome, read-only, tab closed after. It yielded **0 new dates**: the table is still
titled "2026 ISM PMI Reports Release Dates" and no 2027 row exists. ISM continues to
publish one calendar year at a time, so `nextYearNotPublished: true` on `USD_ISM_MFG`
and `USD_ISM_SERVICES` remains correct. As on 2026-12-03, the ISM blocks' `readOn` was
left at 2026-12-01 rather than rewriting a correct file for a cosmetic field.

**New, and the reason this entry is not purely a no-op:** the ISM dates have now gone
past. `USD_ISM_MFG` holds only 2026-12-01 and `USD_ISM_SERVICES` only 2026-12-03, both
of which are behind us as of today. A forward-date check across all 25 blocks found
these two and no others. **If the calendar is wired up and re-launched today, ISM
Manufacturing PMI and ISM Services PMI will render with no upcoming release at all** —
two high-impact USD events simply absent from the page. That is honest (ISM has not
published 2027) but it will look like a hole. Options, for a Nicks decision:
  1. Launch without ISM and accept two visibly empty series until ISM posts 2027.
  2. Hide a series from the UI when it has zero forward dates, so the gap reads as
     deliberate rather than broken.
  3. Hold the relaunch until ISM posts 2027 — but ISM historically posts the next year
     in late December / early January, so this could mean waiting weeks.
Option 2 is the one worth building: it is a UI rule, it costs little, and it protects
every other series the same way when its horizon runs out (ABS ends 2027-05, StatCan
ends 2027-03 — both will hit this eventually).

**Dates added:** 0. **Sources skipped:** none outstanding.

**What remains:** no gathering work, and none can exist until an agency posts a new
year. The remaining work is wiring `calendar-sources.json` into `news.html` and
re-launching. `NEWS_LIVE` is still false and the `.tl-rebuild` panel is untouched.

**Recommendation, third time:** turn this scheduled task off. Five firings, four of them
no-ops; the only thing it has produced since 2026-12-01 is confirmation that ISM has
not posted 2027. Replace it with a quarterly reminder against
`_REFRESH_WHEN_PUBLISHED`: ISM 2027 first, then the ABS (2027-05) and StatCan (2027-03)
horizons. Nightly firing cannot find work that does not exist.

## 2026-12-05 — scheduled run 6: ISM posted 2027; 24 dates added, last gap closed

Not a no-op. `ismworld.org` has published its **2027 ISM PMI Reports Release Dates**
table, four days after run 5 found only 2026. Read via Claude in Chrome, read-only,
tab closed after. The canonical URL briefly redirected through `ecommerce.ismworld.org`
before settling back on the report-calendar page; the content read is the real page.

**Sources read this run:** 1 — ismworld.org report release calendar.
**Dates added: 24** (12 Manufacturing + 12 Services, all 2027).

Transcription checks performed before writing:
  - Every one of the 24 dates carries a weekday name on the ISM page, and all 24
    weekday names match the date. Nothing was computed or inferred from a rule.
  - Jan 5 2027 (Manufacturing) carries ISM's own footnote: adjusted for the New Year
    holiday. It is NOT the first business day pattern, which is exactly the kind of
    exception a rule would have got wrong — it was copied as published.
  - The page lists two **SC Planning Forecast** rows (2027-05-17 and 2027-12-16).
    That is a different report, not the monthly PMI, so both were deliberately
    EXCLUDED from the PMI date arrays and the exclusion is recorded in each block's
    note.
  - The 2026 table is no longer on the page. The existing 2026-12-01 and 2026-12-03
    entries were retained as transcribed on 2026-12-01, not re-sourced.

**Announcement time now confirmed by the source**, which previous runs could not do:
the page states the Manufacturing PMI is released on the first business day at
10:00 a.m. EST and the Services PMI on the third business day at 10:00 a.m. EST.
`timeLocal: "10:00"` / `tz: "America/New_York"` / `timeVerified: true` stand confirmed.
`nextYearNotPublished` was removed from both ISM blocks.

**File state after write:** `calendar-sources.json` written with the file tools via the
bridge-staged copy (never the sandbox mount, never bash). Read back off the Windows
path afterwards: parses as valid JSON, SHA matches the validated copy byte-for-byte,
**25 series blocks, 285 dates** (was 261), every block carries a `source` URL and a
`readOn` date. `_STILL_NEEDED` was already empty and is unchanged — ISM sat in
`_REFRESH_WHEN_PUBLISHED`, whose first entry now points at ISM 2028 (not expected
before roughly December 2027).

**The blocker flagged in run 5 is gone.** A forward-date sweep across all 25 blocks now
returns **zero** series with no upcoming release. ISM Manufacturing next prints
2027-01-05, ISM Services 2027-01-07. The two visibly empty high-impact USD series that
would have shown as holes on relaunch no longer exist, so option 2 from run 5 (hide a
series with zero forward dates) is no longer needed to launch — though it is still
worth building as a guard, because the ABS horizon ends 2027-05 and StatCan's 2027-03.

**Sources skipped:** none. **What remains:** no gathering work at all. Every source in
the original queue is read, and every series has forward coverage.

**Recommendation, fourth and final time — and now there is no argument against it:**
turn this scheduled task off. The queue has been empty since 2026-12-01 and the one
outstanding data gap closed today. Nothing this task can find remains. The remaining
work is a Nicks decision and a code change, not transcription: wire
`calendar-sources.json` into `news.html`, flip `NEWS_LIVE`, remove the `.tl-rebuild`
panel. Replace this nightly firing with a quarterly reminder against
`_REFRESH_WHEN_PUBLISHED` — ISM 2028 around December 2027, ABS before 2027-05,
StatCan before 2027-03.

---

## 2026-12-06 — no-op run (queue empty, second consecutive)

Read `calendar-sources.json` with the file tools. `_STILL_NEEDED` is empty on all three
lists (`USD`, `centralBanks`, `nonUSD`); status still reads *Source gathering COMPLETE as
of 2026-12-01*. 25 series banked, every one carrying a primary-source URL and a `readOn`
date. **No browser reads performed. No edits made. No commit.**

**Sources completed this run:** none — nothing left to complete.
**Dates added:** 0.
**Sources skipped:** none.
**What remains:** zero transcription work.

This task is now firing nightly to do nothing. It should be turned off. The remaining
work is Nicks': wire `calendar-sources.json` into `news.html`, flip `NEWS_LIVE` to true,
remove the `.tl-rebuild` panel. Replace this firing with a quarterly check against
`_REFRESH_WHEN_PUBLISHED` — StatCan before 2027-03, ABS before 2027-05, ISM 2028 around
December 2027.

---

## 2026-12-07 — no-op run (queue empty, THIRD consecutive)

Read `calendar-sources.json` with the file tools; it parses clean (25 series, 285 dates,
every series carrying a primary-source URL and a `readOn` date). `_STILL_NEEDED` is empty
on all three lists; status still reads *Source gathering COMPLETE as of 2026-12-01*.
All 14 items from the original queue are banked. **No browser reads. No edits. No commit.**

**Sources completed this run:** none — nothing left to complete.
**Dates added:** 0.
**Sources skipped:** none.
**What remains:** zero transcription work.

Third night in a row this task has fired to do nothing. Turning it off is now the action
item, not a suggestion. Remaining work is Nicks': wire `calendar-sources.json` into
`news.html`, flip `NEWS_LIVE` to true, remove the `.tl-rebuild` panel. Then replace this
firing with a quarterly check against `_REFRESH_WHEN_PUBLISHED` — StatCan before 2027-03,
ABS before 2027-05, ISM 2028 around December 2027.

---

## 2026-12-08 — no-op run (queue empty, FOURTH consecutive) — task disabled

Read `calendar-sources.json` with the file tools (staged from the Windows path, never via
the Linux mount). It parses clean: **25 series, 285 dates**, every series carrying a
primary-source URL and a `readOn` date. `_STILL_NEEDED` is empty on all three lists
(`USD`, `centralBanks`, `nonUSD`); status still reads *Source gathering COMPLETE as of
2026-12-01*. All 14 items from the original queue are banked.

One browser read was started before the queue was checked (ismworld.org PMI reports page,
read-only, tab closed). Nothing was transcribed from it — ISM 2027 was already banked on
2026-12-05 and ISM does not post 2028 before roughly December 2027. **No edits to
`calendar-sources.json`. No commit.**

**Sources completed this run:** none — nothing left to complete.
**Dates added:** 0.
**Sources skipped:** none.
**What remains:** zero transcription work.

**Action taken:** this scheduled task has now been **disabled**. Its own prompt instructs
it not to keep running once `_STILL_NEEDED` is empty, and it has fired four nights running
to do nothing. Three prior entries recommended turning it off; recommending it a fourth
time would be theatre.

Remaining work is Nicks': wire `calendar-sources.json` into `news.html`, flip `NEWS_LIVE`
to true, remove the `.tl-rebuild` panel. Then, if a recurring check is wanted at all, make
it quarterly against `_REFRESH_WHEN_PUBLISHED` — StatCan before 2027-03, ABS before
2027-05, Eurostat 2028 flash CPI, ISM 2028 around December 2027. Nightly is wrong for a
file whose sources refresh once or twice a year.
