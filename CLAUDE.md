# DailyIndustryBrief — notes for the daily cockpit routine

- The live branch is `claude/intelligent-bardeen-015j3v` (the repo default). GitHub Pages
  deploys from it: https://dsivakumar81.github.io/DailyIndustryBrief/
- Each scheduled run works on its own `claude/*` branch. The `Auto-merge daily cockpit edition`
  workflow (`.github/workflows/auto-merge-daily.yml`) merges that branch into the live branch as
  soon as it is pushed, then redeploys Pages. So the clone you start from already contains every
  previous edition.
- Treat `cockpit-data/edition-counter.txt` and `cockpit-data/story-log.csv` on the checked-out
  branch as authoritative. Do NOT try to reconcile editions or log rows from other open branches
  or PRs, and do not renumber earlier editions.
- Only add files for today's date. Keep `<!--ARCHIVE_OPTIONS-->` inside the `#archiveSelect`
  dropdown in every new edition. The Pages build replaces it with the full archive list.
- Append to `story-log.csv`; never rewrite history rows. It uses the git `union` merge driver.
