# Research Project Navigator

**English** · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md)

A private, local-first dashboard for managing research projects, grants, tasks,
a daily journal, and literature reading — in **one self-contained HTML file**.
No account, no server, no tracking. Your data never leaves your browser.

If this tool helps your research life, welcome to click the Star button at the top right of this repository — it helps other researchers find it, and it means a lot.

![Dashboard with fictional demo data](assets-en/dashboard.png?v=2)

## Try it

- **Online:** [adelyntsai.github.io/research-project-navigator](https://adelyntsai.github.io/research-project-navigator/)
- **Locally:** download `index.html` and double-click it. That's it — it works
  offline in any modern browser. The same file works either way.

New here? Click **Load demo data** on the dashboard (or in Settings) to explore
with clearly fictional example projects, then **Clear demo data** when you're
ready to start your own.

## Demo tour

All screenshots below use the built-in fictional demo data.

![Animated tour of all tabs: Dashboard, Projects, Grants, Other Tasks, Journal, Literature, Progress, Archive, and Settings](assets-en/demo-tour.gif?v=2)

| Projects & stage matrix | Make it yours: palettes & backdrop |
|---|---|
| ![Projects view with the eight-stage matrix](assets-en/projects.png?v=2) | ![Settings with preset color palettes](assets-en/settings-palettes.png?v=2) |

## Features

- **Trilingual interface** — English, Traditional Chinese (繁體中文), and
  Simplified Chinese (简体中文), switchable in the header or Settings. The
  first visit follows your browser language; your choice is remembered.
  Dates follow the interface language, and your own entries are never
  translated.
- **Navigation** — switching tabs always starts at the top of the new tab;
  stage-matrix project titles and Literature summary cards are jump links
  straight to that project or section.

- **Dashboard** — Today, a 7-day week calendar (tasks on their due day, grant
  deadlines and stage targets marked, per-day add), Overdue, upcoming deadlines
  within the next month, quick-add, today's journal, panel summaries, a progress
  glance, and a reading panel (papers read this month vs. last month).
- **Projects** — title, about, funding, journal, collaborators, theme tags, and
  eight non-linear stages (Experiments, Analyses, Writing, Internal revision,
  Submission, Rebuttal, Published, **Data release**) that can be Active in
  parallel. Each stage has a status (including **Not relevant** for stages a
  project doesn't need), target date, notes, and its own tasks. A stage matrix
  shows everything at a glance.
- **Grants** — funder, amount, external + internal deadlines, program link,
  eligibility checklist, a Candidate → Writing → Internal review → Ready →
  Submitted → Decision pipeline, and stage tasks.
- **Unified tasks** — deadline, priority, status (To do / In progress / Waiting /
  Blocked / Done), waiting-on, link, recurrence, and a pinned "next action".
  Tasks belong to a project stage, a grant stage, or Other — and stay in sync
  everywhere they appear.
- **Daily journal** — one entry per date with free text plus *Done today /
  Blocked by / Tomorrow's focus* prompts; search and browse past entries.
- **Literature** — want-to-read queue, papers read each month with finish date
  and note, month-over-month counts, and a monthly draw of 5 suggestions from
  your own queue. Add papers manually, or look them up by DOI, PMID, or exact
  title via the public Crossref / Europe PMC services when online (graceful
  message when offline).
- **Progress** — stage matrix, completion bars, grants pipeline, overdue and
  waiting/blocked items, completed-this-week, workload by stage.
- **Archive** — move a completed project here with its completed date and an
  optional outcome note (e.g. publication DOI, data release). Everything
  recorded under it — stages, notes, targets, and tasks — travels with it as
  searchable history, while it leaves the Dashboard, Projects, and Progress.
  Unarchive restores it exactly as it was.
- **Make it yours** — upload your own image as the page backdrop (stored only in
  your browser, compressed, with a frosted veil for readability) and optionally
  auto-match the color palette to it; or pick from 22 original preset palettes
  created for this project: a signature default plus Bright, Spring, Summer,
  Pastel, Autumn, Winter, and Gemstone collections. Dark mode included. You can also rename the tool in Settings (special
  characters and emoji welcome); the default name localizes with the
  interface language.

## Privacy & your data

Your projects, tasks, journal, and literature entries are stored in your
browser's `localStorage` on this device only and are not uploaded by the app.
The only network requests the app itself makes are the optional DOI/PMID/title
lookups to Crossref (`api.crossref.org`) and Europe PMC (`www.ebi.ac.uk`) —
and only when you click **Look up**; that lookup query is sent to the selected
service. The Literature tab shows this privacy note beside the lookup box and
reminds you to add unpublished or sensitive titles manually instead. If you
open the hosted GitHub Pages version, GitHub may also process ordinary
web-server logs for the page visit.

Because data is local, it lives in **this browser on this computer**:

- A normal browser update usually preserves it.
- A new computer, a different browser, cleared browser/site data, or
  private/incognito mode means separate or lost storage. Even a different
  address counts as separate storage: the hosted GitHub Pages version and a
  locally opened `index.html` do not share data, even in the same browser.
- It does **not** sync between devices or browsers, and there's no
  collaboration — each person has their own copy.
- **Export a JSON backup regularly** (Settings → Export JSON backup). The app
  reminds you if you've never exported or it's been over 30 days. Importing a
  backup replaces current data (with confirmation) and is also how you move to
  a new computer or upgrade to a newer version of this file. Your palette,
  backdrop, language, and dark-mode choices travel inside the backup.
  Keep the backup file private — it contains your actual project and journal
  content, so never commit it to a public repository.

## GitHub Pages

This repo is a single `index.html`, so GitHub Pages needs no build step:
push the file, then in the repo go to **Settings → Pages** and publish from
the `main` branch (root folder). Each visitor's data stays in their own
browser — hosting the page does not give the host access to anyone's data.

## Feedback

Feedback is very welcome! If you have suggestions, run into a bug, or just want to share how you use the tool, please [open an issue](https://github.com/AdelynTsai/research-project-navigator/issues) 😊

## License

[MIT](LICENSE) © 2026 Adelyn Tsai. Use it, copy it, modify it, share it —
just keep the copyright notice. Provided "as is", without warranty.

The MIT license covers this project's code and documentation, including its
original preset palettes. It does not grant rights in third-party material:
paper metadata/abstracts retrieved through Crossref or Europe PMC remain
subject to their respective rights holders' terms.

## Credits

Paper metadata lookup via [Crossref](https://www.crossref.org/) and
[Europe PMC](https://europepmc.org/).
