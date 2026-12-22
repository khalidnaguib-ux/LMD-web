# Gangahoria (new empty app): instructions for Claude

This repository is the NEW, empty, configurable Gangahoria roster app for a new company / customer site (200+ guards). One self-contained `index.html` on GitHub Pages. It was started from Gangahoria v233 (repo LMD-Gemini); the old LMD web code is saved in branch `backup-lmd-web-v65`. One manager uses it (Google sign-in + synced 6-digit PIN). Never edit other apps' code or configs here.

## Rules for every change
- Build or push only when the owner says "go". Work on a branch `vN`, open a pull request, then merge it (the owner asked for this repo to be replaced and allowed merging).
- Every update raises the version in THREE places: `<title>`, the header line under the month name, and the login-screen title (format `Gangahoria vN`). Read the current number from the file and add 1. The count started at v1 here.
- Keep a single `index.html`. No build tools. Keep the firebaseConfig of project `lmd-roster` exactly as in `LMDG_DEF`.
- Data lives under the Firestore collection `data/users/<uid>/s1/main` (sharded: manifest doc `roster` plus `r-...` chunks). Never store the roster as one document. The old LMD web data at `data/users/<uid>` is not touched.
- Browser storage keys use the prefix `gv1_` so they never clash with other apps on the same github.io address.
- No voice or speech. Keep explanation text behind the blue ⓘ and sparse. Free only: no paid API.
- Test before finishing: `node --check` every inline script block, headless load at 390x844, and the logic in a stub DOM when rules change. Summarize in a few plain sentences.

## Design
- The app starts EMPTY. Names, shifts, group names, job titles and the display symbols live in `RO.f.cfg` (More → Site setup, `suOpen`, `suSave`, `suApply`). Customer, second party, company and site names replace the tokens LMD, LMS, ASSC, لاندمارك and the old company name at run time in screens and canvas exports (`suTok`).
- Status symbols shown in the roster come from `kd()` and `cfg.sym` (ASSC preset: D, X = rest/leave, V = medical 100%, Z = sick 75%, A = absent). Internal codes (D, N, DS, V, S, Z, C, A, SM, VDS, CG, R) are unchanged.
- Business day starts at the first shift start (`BIZH`). Pay period 26th to 25th. Payroll rules are still the Gangahoria v233 rules until the rules editor is built.
- v2: optional third shift (3 x 8 hours; the evening shift uses status code E and group index 4, shown as a 5th group). Each status has an editable symbol and title in Site setup; a cleared symbol hides it from the palette (`SU_OFF`, `suKo`). Presets: ASSC symbols and Gangahoria symbols. The double shift (DS) rule for 3 shifts is not decided yet (the owner will decide after a meeting); DS still means day + night on the same date. Today cards, the roll-call report and the shift-start card still know only two shifts (D and N).
- v3: made generic. The embedded LMD, LMS and ASSC logos, the ASSC form logo and the owner's built-in signature are gone (file is about 140 KB smaller). Logos (security company, customer, second party) are uploaded in Site setup (`SUIM`, `suLogoPick`, saved in `RO.f.cfg` as lg1, lg2, lg3, drawn through `suImgs`); the manager signature comes from the saved one (`RO.f.sig`). Fixed Arabic company and project wording is replaced at run time through `suRep` (company, customer full name `clf`, site). LMD Monthly is hidden. Bot name is empty. Still LMS or ASSC specific: the store/Mosque post logic, the ASSC and LMD daily report layouts, the ASSC import and check screens, the 'Designed by Khalid Naguib' credit stays on the login screen only (removed from printed forms in v4).
- Planned next: third shift in Today / roll-call / reports, an editable rules table (leave, absence, compensation, penalties), custom statuses and rules, extra fields on the person card, form templates from scanned memos, Excel import wizard, removal of the remaining LMD/LMS/ASSC-specific screens (store point, check sheet, bot).
