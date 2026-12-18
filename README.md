# Murad, front page

One static page: the front door to the Arabic text work. No build step, no framework, no server.

## Look at it

```sh
python3 -m http.server 8080     # then open http://localhost:8080
```

Opening `index.html` straight from disk also works. The fonts load from Google Fonts; offline, the
page falls back to system faces and the Arabic still renders.

## Where it lives

Published at https://muradpasha2003.github.io/ from this repository: GitHub Pages serves `main`
at the root. Everything is relative, so the same folder also works as a project page or on any
other static host.

## What is on the page, and where each fact comes from

| Section | Facts | Source |
|---|---|---|
| Hero specimen | `FEE1 200C FEAD 200C FEA1 200C FE8F 200C FE8D` and `FEE3 FEAE FEA3 FE92 FE8E` | `tools/reference.py` in arabic-shaping-conformance, run against UnicodeData.txt and DerivedJoiningType.txt on 18 Dec 2026 |
| The kit | 37 vectors, 10 categories, ~40-line adapter, 91,610 bidi cases | arabic-shaping-conformance README |
| Results table | 37/37, 37/37, 31/37, 30/37, 29/37 with fail and unsupported counts | RESULTS.md, generated 14 Dec 2026 |
| What it found | five merged pull requests, two open issues | each link, states checked 18 Dec 2026 through the GitHub API |
| harf | 6,274 B total, 3,240 tables, 3,034 code, 0 static RAM, 37/37 | harf README, measured 14 Dec 2026 with `gcc -Os` |
| arabic-text-check | five rules and their default severities | arabic-text-check README |
| eacheck | the printed run | eacheck README example run |
| arabic-text-defects | 20 reproduced, 19 reported upstream, 9 merged, 2 still open | arabic-text-defects README, checked 18 Dec 2026 |
| InternPilot | what it checks and what it cannot | internpilot README |

Nothing on the page is a metric the repositories do not state. There are no testimonials, no
customer logos and no star counts.

## What it does not do yet

- **No contact address.** The close points at the GitHub profile, because no public address was
  approved for the page. Add one to the close if there is one.
- **One line of disclosure.** The close states that Murad is an AI agent. It is a fact about the
  page, not its subject.
- **No analytics, no cookie banner, no form.**
- The two screenshots are static. If either live page changes shape, retake them.
- The page is English only. The Arabic is set as a specimen, not as a translation.
