# Virginia Candidate Explorer — Reference Document

**Project:** Searchable explorer of Virginia candidates combining election results,
campaign finance, and voter-file/VAN data — DPVA.

---

## Overview

A single-file HTML app (`index.html`) that loads five JSON files from `data/` in
the browser and presents a filterable, sortable table of Virginia candidates with
a per-candidate detail modal. No server/API — everything runs client-side; the
JSON is a static export refreshed periodically.

---

## ⚠️ Not to be confused with `Vantage`

Two similarly-themed repos exist:

- **`brennertobe07/va-elections`** (THIS repo) — the **Virginia Candidate Explorer**
  (candidate results + finance + voter-file data). Served at
  `brennertobe07.github.io/va-elections/` (no custom domain).
- **`brennertobe07/Vantage`** — a *different* project: the **Vantage Election
  Explorer** (NCEC targeting), custom domain **vantage.vadems.org**.

A stray copy of the Vantage app once lived here and caused confusion; it has been
removed. Vantage work does NOT go in this repo.

---

## File Locations

- **Repo:** `brennertobe07/va-elections`
- **Local Path:** `C:\Users\brenner_tobe\Documents\GitHub\va-elections\`
- **Main File:** `index.html` (the Candidate Explorer; loads `data/`)
- **Deploy:** GitHub Pages, source `main` / root → `brennertobe07.github.io/va-elections/`

---

## Architecture

`index.html` is plain HTML/CSS/JS (Open Sans, light theme — note this is a
*different* look from the Vantage dark theme). On load it `fetch`es all five (then the optional `notfiled.json`)
`data/*.json` files in parallel (`loadData()`), then renders.

### Data files (`data/`)
| File | Records | Purpose / key fields |
|------|---------|----------------------|
| `candidates.json` | 9,052 | The main dataset. One row per candidate-election summary, including a committee's earlier races and U.S. House candidates (both since 2026-12-09). See schema below. |
| `elections.json` | 102 | `ElectionDate`, `ElectionName`, `ElectionYear` — populates the Year filter. |
| `offices.json` | 27 | `OfficeGroup`, `OfficeName` (condensed office, since 2026-12-08), `CandidateCount` — populates the Office filter (with counts), in display order. |
| `localities.json` | 133 | `LocalityName`, `CandidateCount` — populates the Locality filter. |
| `meta.json` | — | Summary stats + `LastRefreshDate` + `ExportedBy` (+ `NotFiledCount`) — shown in the header meta bar. |
| `seats.json` | ~4,060 seats | Added 2026-12-09, loaded when the Seats up tab opens. `seats`: local seats up in the next 5 years from the shared election calendar (`SeatId`, `ElectionYear`, `ElectionDate`, `ElectionType`, `OfficeGroup`, `OfficeTitle`, `Locality`, `Town`, `District`, `Seats`, `TermYears`, `Confidence`, `Candidates` = SummaryIds). `unplaced`: candidates whose race matches no seat (`SummaryId`, `ElectionYear`, `Reason`). |
| `districts.json` | 151 districts | Added 2026-12-14, loaded with `seats.json`. `{"HD 84": [["Chesapeake City", 1], ...]}`: localities with 100+ registered voters in each CD / SD / HD (current lines), 1 = only partly in it. For the Seats up District picker; optional (picker hidden without it). From `export_candidates.py`. |
| `notfiled.json` | 111 | Added 2026-12-09. Sitting legislators whose seat is up next cycle with no committee filing naming it yet: `ElectionYear`, `Chamber`, `District`, `MemberName`, `Party`, `LastCommitteeCode`, `LastCommitteeElection`. |

### `candidates.json` record schema
Identity / election: `SummaryId` (modal key), `CandidateFullName` (+ First/Middle/Last/Suffix),
`CommitteeCode`, `CommitteeName`, `CandidateId`, `ElectionDate`, `ElectionName`,
`OfficeSoughtName`, `OfficeType` (Federal/State/Local), `OfficeGroup`, `LocalityName`,
`DistrictName`, `PoliticalPartyName`, `PartyCode`, `TotalVotes`, `Won`, `IsIncumbent` (0/1, held this office
going into this race; elected-data refresh Step 4b, added 2026-12-09), `TermsWon` (earlier wins of the same
office since 2016) and `WinYears` (their years, e.g. "2018, 2020, 2022").

Campaign finance: `ContributionCount`, `TotalAmount`, `MaxAmount`, `AvgAmount`,
`FirstContribDate`, `LastContribDate`, `LastDType`, `HasFedContrib`,
`HasStateContrib`, `HasDPVAContrib`, `HasABContrib` (ActBlue).

U.S. House rows (OfficeGroup `Congress`, from election results; their committees are with the FEC) have no
`CommitteeCode`, money, locality or voter-file fields; the table shows "U.S. House (FEC)" under the name.

Voter file: only `VAN_MatchStatus` (whether the candidate matched; not displayed).
**Never exported (removed 2026-12-07):** `StateFileID`, `VoterRegistrationid`, `LikelyParty`,
`DNCDemPartySupport`. This site is public, so voter-file IDs and VAN / DNC model scores can't go
here. `export_candidates.py` stops if any of them comes back from its query.

**History purged 2026-12-09.** Older `data/candidates.json` versions (through the Dec 7 cleanup commit) still held
those fields, so the history was rewritten to drop them and force-pushed. Commit IDs before Dec 9 changed: delete any
other clone and clone again; pushing from an old clone would bring the data back. A GitHub Support request to clear the
cached old commits was filed 2026-12-09.

Districts: `Current_CD` + `Current_CD_Member` + `Current_CD_Party`, `New_CD`
(proposed), `SD` + `SD_Member` + `SD_Party`, `HD` + `HD_Member` + `HD_Party`,
`District_MatchStatus`, `RefreshDate`.

---

## Features

- **Filter panel:** free-text search (name/office/locality/committee/district), Office Type (Federal/State/Local)
  and Result (Winners / Non-winners / ★ Incumbents) as plain dropdowns. **Election Year, Office, Locality and Party
  are tick-box lists** (2026-12-10; `makeMulti()` / `MS[id].sel`, no library): pick several, nothing ticked = all,
  counts beside each item, applied on Search. Office lists offices under a heading per `OfficeGroup` ("Local" shows
  as "Other"); ticking a heading ticks the whole group, so the old Office Group dropdown is gone. Locality has a
  Find box. Year and Party lists are built from `candidates.json` (Party = `partyOf()` values, largest first).
- **District filter** (2026-12-14, as on local.vadems.org and the Recruiter app): one dropdown grouped Congressional /
  Senate / House Districts, with counts. A candidate is in a district if they **live there** (`Current_CD` / `SD` / `HD`,
  the voter-file match, current lines) or **ran for it on the current lines**: House of Delegates and State Senate races
  from 2023, U.S. House from 2022 (`distKeys()`, `LINES_FROM`; earlier races used the old maps, where the same number was
  a different area). U.S. House rows' `Current_CD` is their race district, not a home, so only the race rule applies to
  them. Candidates not matched to the voter file (about 2,400, mostly town council) show only under their race's district.
  Computed in the page from `candidates.json`; no new data.
- **Phones** (≤700px, 2026-12-10): the table box is at most 80% of the screen tall (it scrolls inside its own box at
  every width since 2026-12-11; see Table).
- **Race grouping** (2026-12-09): every sort keeps a race's candidates together (`raceKey()`: election + locality +
  office + district; statewide, Senate, House of Delegates and U.S. House races ignore locality, which is the candidate's
  home). Locality sorts locality > office > district, Office sorts office > locality > district, other columns break ties
  by election (newest first) then race. Within a race: winner, votes, last name. A heavier top border starts each race
  when sorted by Election, Locality or Office.
- **Table** (column order since 2026-12-10): Candidate · Result · Election · Office · District · Lives in · Party ·
  Votes · Raised · Home districts. Sortable: Candidate, Election, Office, Lives in (`LocalityName`), Votes, Raised.
  Header is sticky (`thead th` `position: sticky`). Since 2026-12-11 (`a2aec31`) `.table-wrap` is `overflow: auto`
  with `max-height: calc(100vh - 40px)` at every width, so the table scrolls sideways and down inside its own box and
  the header sticks to the top of that box. It used to be `overflow: clip` (header stuck to the window), which cut off
  the right-hand columns with no scrollbar whenever the window was wider than 700px but narrower than the table
  (~1050px), as a staff user reported. Don't go back to `clip` or `hidden`.
  Party badge (`PartyCode` from results, else the party filed with the committee, `PoliticalPartyName`), ★ after the
  candidate's name for incumbents (★2, ★3 … = times won this office since 2016; tooltip lists the years), ✓ Won right
  after the name. District = the race's district in its own column (`distText()`: `DistrictName` without its filing
  label, e.g. "Election - Braddock District" → "Braddock District"; blank for countywide / at-large races). Office
  names show without "Member, " (`officeLabel()`, display and sort only; filter values and the card's Office row keep
  the full name). Home districts = the candidate's CD/SD/HD tags. **Capped at 500 rows** — footer prompts to narrow
  filters when more match.
- **Tabs** (2026-12-09): Candidates (everything above) and **Seats up**: year + district (2026-12-14, `districts.json`: limits the localities to the district's, "(part)" on split ones, with a note that their seats may lie outside it) + locality pickers and a "No one filed
  yet" filter. No locality = one row per locality (races, seats, candidates filed, races with no one filed; click to
  open). A locality = its seats in office order (constitutional officers, supervisors with Chairman first, school
  board, towns), each with candidate chips (★, party letter; click opens the card) or "No one filed yet"; unplaced
  candidates for that locality show in the summary line. Local offices only (the calendar has no GA seats).
- **Not-yet-filed section** (under the filters, collapsed): sitting legislators up this cycle who haven't filed
  (`notfiled.json`), with a note that it is not a list of who is running. Hidden if the file is missing or empty.
- **Detail modal** (click a row → by `SummaryId`): three sections — Election (incl. Won, Incumbent and "Times won this office (since 2016)" rows),
  Campaign Finance, Districts (incl. current + proposed CD and
  HD/SD members & parties). Esc or overlay click closes. On phones (≤700px, 2026-12-11) it is a full-screen sheet:
  one column, the × stays pinned top-right while scrolling, and `body.modal-open` stops the page behind it scrolling.

---

## Data Regeneration

**Nightly since 2026-12-09:** the scheduled task `Elected_Data_Nightly` on the VM (9:15 PM) runs
`C:\repos\elections\elected-data\nightly_update.py --publish`: new SBE committee filings → summary → export, and it
commits + pushes `data/` here ("Nightly data refresh <date>") only when something besides `meta.json` changed. So expect
those commits, and pull before editing `data/` by hand. Details and guards: elected-data `docs/REFERENCE.md`.

The JSON in `data/` is a static export. `meta.json` records `ExportedBy:
export_candidates.py` and `LastRefreshDate`. The export combines SBE election
results, campaign-finance, and voter-file/VAN district data (per the candidate
schema above) — almost certainly a SQL Server → JSON export in Brenner's Python
tooling.

**Export script:** `C:\repos\elections\elected-data\Export\export_candidates.py` (tracked in the
elected-data repo). Run `python export_candidates.py`: it writes the five `data/*.json` files and copies
them into this repo's `data/`. Then review the diff and commit + push. `--push` does the commit and push itself.
Refresh `elect.CandidateElectionSummary` first (`EXEC Elected_VA.elect.usp_Refresh_CandidateElectionSummary;`)
so the data is current.

---

## Deployment Workflow

Deploy model: commit the JSON/`index.html` → GitHub Pages serves it (`main`, root).

1. Refresh `data/*.json` if the underlying data changed (see above)
2. Commit and push to `main`
3. Site updates at `brennertobe07.github.io/va-elections/` within 1-2 min
   (hard-refresh to bypass browser cache)

---

## Notes
- Single-file `index.html` + static `data/` JSON. No build step, no dependencies
  beyond a Google Fonts stylesheet.
- `candidates.json` is ~9 MB; the 500-row render cap keeps the table responsive.
- Light theme here is intentional and distinct from the Vantage dark theme.

## Admin export (2026-12-15)

**Export CSV** button beside Clear: every row matching the filters (not just the 500 shown) as a CSV, plus VANID and
email. Shown only on `va-elections.vadems.org` and only when `/admin/contacts.json` loads: that path is the PRIVATE
`va-elections-admin` Worker behind an admins-only Cloudflare Access app (`checkAdmin()`, `exportCsv()`). Non-admins get an
Access redirect or block, so no button. **VANID and email never go in this repo** (it is public); they exist only in
that file. Cells starting with = + - @ get a leading ' so spreadsheets don't run them.
