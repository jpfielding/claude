---
name: cornell-lii
description: >
  Read Cornell's Legal Information Institute (law.cornell.edu) from the
  terminal through the local `lii` Go script: walk tables of contents,
  outline a section's subsections ((a)(1)(A), 4.1.b.), extract one
  subsection, and get each section's citation, anchor and official-host
  address. Covers the U.S. Code, the CFR, the federal rules (FRCP, FRCrP, FRE,
  FRAP, FRBP) and state regulations. Polite by construction (robots.txt,
  10 s Crawl-delay, 7-day cache). Use whenever a task needs LII content. For
  arca-law's rules on what may be done with the results, also load that
  repo's `lii` skill.
---

# Cornell LII CLI

The script lives at `~/.claude/scripts/lii/`. Build it once (and after any
change):

```sh
cd ~/.claude/scripts/lii && go build -o lii . && cd - >/dev/null
LII=~/.claude/scripts/lii/lii
```

## Commands

```sh
$LII get <path | https://www.law.cornell.edu/...>   # JSON: section or TOC
$LII -paths get <path>                     # outline: depth-indented paths + first 90 chars
$LII -sub '(a)(1)' get <path>              # one subdivision and everything under it
$LII -dry-run get <path>                   # address and cache state; sends nothing
$LII -refresh get <path>                   # ignore the cache
```

JSON fields: `kind` (`section` | `toc`), `title`, `citation`, `heading`,
`anchor` (lowercase letters, digits, hyphens), `official` (U.S. Code →
uscode.house.gov, CFR → ecfr.gov, otherwise empty), `links[]` ({path, text},
for a TOC) and `blocks[]` ({path, label, depth, text}). Depth 0 means
unlabelled text. Publisher notes and source credits are left out. Exit
codes: 0 ok, 2 usage or no such subdivision, 3 robots.txt disallows, 4 HTTP,
network, no such section, or layout change.

## Politeness: read this before a walk

LII's robots.txt sets `Crawl-delay: 10`, so every uncached fetch waits ≥10 s,
across runs. Pages are cached 7 days (`~/Library/Caches/lii`, or
`-cache`/`LII_CACHE`). `/search/` is disallowed, so navigate TOCs and don't
search. Plan the walk, and tell the user when it needs more than ~15 fetches
(~3 min). Fetch an outline once, then `-sub` reads come free from the cache.
Run one `lii` at a time: parallel runs don't coordinate the delay.

## Paths

| Collection | TOC path | Section path |
|---|---|---|
| U.S. Code | `/uscode/text/42/chapter-21/subchapter-I` | `/uscode/text/42/1983` |
| CFR | `/cfr/text/45/part-164/subpart-E` | `/cfr/text/45/164.508` |
| Federal rules | `/rules/frcp` (also `frcrmp`, `fre`, `frap`, `frbp`) | `/rules/frcp/rule_26` |
| State regs | `/regulations/west-virginia/agency-1/title-1/series-1-01` | `/regulations/west-virginia/W-Va-C-S-R-SS-1-1-4` |

Subdivision paths follow the collection: U.S. Code and the rules use
`(a)(1)(A)(i)`, the CFR uses `(a)(1)(i)(A)`, and WV regs use the designator
`4.1.b.1.A.`. LII answers a wrong section path with an index page and status
200. The script catches this on section-shaped paths and exits 4 with "no
such section". Don't guess section paths: walk the TOC from its parent.
State statutes aren't on LII as text; it links out to the state's site.

## Privacy

Send only LII paths. Never a client's, party's or matter's name or facts.

## When the script breaks

LII changes its markup. The parser recognises four layouts: U.S. Code
`div.subsection` with `span.num`; CFR `p.psection-N` with `span.enumxml`
(id = path, first children run in after an em dash); rules
`p.statutory-body-Nem`, stopping at the first `note-head`; regs
`div.subsect.indentN` with `span.designator`. Exit 4 with "no content area"
means the markup changed. Save the page to
`~/.claude/scripts/lii/testdata/`, fix `parse.go`, add a case to
`parse_test.go`, and run `go test ./...`.
