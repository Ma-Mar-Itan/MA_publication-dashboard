# Research pipeline

A one-page site showing Mahmoud Arayssi's papers by publication stage, with co-authors and research themes. It's plain HTML with no build step, served by GitHub Pages from `main`, and built to read well on a phone.

**The site is public.** Keep editor and reviewer comments, and anything else private, out of the Google Sheet: anyone with the sheet's link can read every tab.

## Update papers

The page reads the papers from a Google Sheet every time someone opens it. To update the site, edit the sheet; there is nothing to do on GitHub.

- The sheet must stay shared as **Anyone with the link: Viewer** (never Editor, because the link is visible in the page's code).
- The page reads the **first tab**. Row 1 holds the column names below; one paper per row.
- To use a different sheet, change `DATA_URL` near the top of the `<script>` in `index.html`. Set it to `''` to read `papers.csv` from the repository instead.

| Column | What to put |
|---|---|
| `ID` | Any number, different for each paper |
| `Title` | Paper title |
| `Authors` | Surnames separated by `;`, e.g. `Arayssi; Itani; Yassine` (commas also work) |
| `Theme` | e.g. ESG, Banking, Gender, Energy, Markets, Governance. Leave empty if not decided yet |
| `Journal` | Journal name. Leave empty for papers not yet submitted |
| `Status` | One of the statuses below. Add a round such as `Review and resubmit R1` to show an R1 badge |
| `Submitted` | Submission date, `DD/MM/YYYY` |
| `Last update` | Date of the latest news from the journal, `DD/MM/YYYY` (optional) |
| `Link` | Optional URL to the paper (SSRN, DOI, journal page). It makes the title clickable |

Other columns (for example `Submission Link` or `Due`) are ignored by the page, so they are safe for your own use, but they are still readable by anyone with the sheet's link.

Statuses, in pipeline order:

| Group | Statuses (other wordings that are understood) |
|---|---|
| Drafts | `Working paper`, `Not submitted` |
| Under consideration | `Submitted`, `Technical check`, `With editor`, `Under review` ("Sent for peer review"), `Revise and resubmit` ("Review and resubmit", "Minor revisions", "Major revisions") |
| Decided | `Accepted`, `Published`, `Rejected` |
| Outside the pipeline | `Retired` (dropped before it was submitted), `Withdrawn` (taken back from a journal), `Can't confirm` |

Papers outside the pipeline are listed with the others, with a grey label, but are not counted in any stage.

## Check the data (private)

Add `?check` to the address, e.g. `https://ma-mar-itan.github.io/MA_publication-dashboard/?check`, to see a box that only appears with `?check` and lists:

- papers under consideration with no news for 60+ days (change `NUDGE_DAYS`), longest wait first;
- what to fix in the sheet: missing dates, journals or themes, dates that can't be read, and statuses the page doesn't recognise.

## Photo

Add a square photo named `photo.jpg` next to `index.html` and it replaces the initials circle.

## Preview on your computer

Run `python -m http.server` in this folder and open http://localhost:8000.
