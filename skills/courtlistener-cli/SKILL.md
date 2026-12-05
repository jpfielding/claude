---
name: courtlistener-cli
description: >
  Call CourtListener's REST v4 API from the terminal through the local
  `courtlistener` Go script: search opinions, read clusters/opinions/courts,
  forward and backward citations, citation lookup, and check the request
  budget. The token comes from ~/.netrc. Use whenever a task needs live
  CourtListener data (finding case law, resolving a citation to a cluster id,
  checking what cites an opinion). For arca-law's rules on what may be done
  with the results, also load that repo's `courtlistener` skill.
---

# CourtListener CLI

The script lives at `~/.claude/scripts/courtlistener/`. Build it once (and
after any change):

```sh
cd ~/.claude/scripts/courtlistener && go build -o courtlistener . && cd - >/dev/null
CL=~/.claude/scripts/courtlistener/courtlistener
```

## Credential

`~/.netrc`, mode 600:

```
machine www.courtlistener.com
  login <username>
  password <api token>
```

The script sends it as `Authorization: Token …`. It refuses a netrc that
group or others can read. If it says "run: chmod 600", ask the user to run it
themselves; don't change their credential file. Never print, echo or log the
token. `-netrc <path>` or `COURTLISTENER_NETRC` overrides the file.

## Budget: read this before any call

The account allows **5 requests a minute, 50 an hour, 125 a day**. Every
user of the token shares that allowance, including arca's admin server if
it uses the same account. The script keeps a local ledger and refuses (exit 3)
before a window overflows. It never retries.

- Run `$CL budget` first in a session that will make more than a couple of
  calls. It sends nothing.
- Plan and count the calls before making them. Tell the user if a task needs
  more than ~10.
- Use `-dry-run` to show a request without sending or spending.
- Always pass `fields=` to cut payloads. Use `count=on` when only a total is
  needed.
- On exit 4 with `429`, **stop** and report. Don't loop.

## Commands

```sh
$CL budget
$CL -dry-run get clusters/1234567 fields=id,case_name
$CL get <endpoint> [key=value ...]      # GET /api/rest/v4/<endpoint>/
$CL lookup <volume> <reporter> <page>   # POST citation-lookup/
$CL lookup -text "<text with citations>"
```

Output is pretty JSON on stdout; pipe it to `jq`. Exit codes: 0 ok, 1
setup (netrc), 2 usage, 3 budget refused, 4 HTTP or network failure (status
and body on stderr).

## Recipes

```sh
# opinions citing held opinions, in curated courts, since a date
$CL get search type=o \
  'q=cites:(4567890 OR 4567891) AND court_id:(wva OR wvactapp) AND dateFiled:[2026-11-01 TO *]' \
  | jq '.results[] | {cluster_id, caseName, citation, court_id, dateFiled, opinions: [.opinions[] | {id, type, download_url}]}'

# a cluster: name, date, citations, its opinions
$CL get clusters/1234567 fields=id,case_name,date_filed,citations,sub_opinions,precedential_status

# an opinion: type and the court's original URL
$CL get opinions/7654321 fields=id,cluster,type,download_url

# forward citations of an opinion (count only, then the list)
$CL get opinions-cited cited_opinion=7654321 count=on
$CL get opinions-cited cited_opinion=7654321 fields=citing_opinion,depth

# a citation to its cluster
$CL lookup 245 W.Va. 1 | jq '.[] | {citation, status, clusters: [.clusters[] | {id, case_name, date_filed}]}'

# schema and allowed filters for an endpoint: not supported by the script
# (OPTIONS); read the docs instead
```

Notes:
- Opinion id ≠ cluster id. A cluster is the case and `sub_opinions` are its
  opinions. The citation network is keyed by **opinion** id. Whether search's
  `cites:` also takes opinion ids is unverified: check it on the first real
  call and update both skills.
- Search returns published opinions only by default. Follow `next` (a
  cursor) to page. `page=` stops at 100 pages.
- `download_url` is where CourtListener scraped the decision, and courts move
  files, so it's often stale.
- Citation lookup handles up to 250 citations and 64,000 characters per
  request, 60 citations a minute. Per citation, `status` is 200 found, 404 not
  in CourtListener, 400 unknown reporter, 300 ambiguous (never guess).

## Privacy

Send only public identifiers: court ids, CourtListener ids, citations of
public opinions, dates and legal search terms. Never a client's, party's or
matter's name or facts. A search query leaves the machine and may be logged
by Free Law Project.

## Docs

`https://wiki.free.law/c/courtlistener/help/api/rest/v4/` (overview,
case-law, search, citations, citation-lookup, query-refinement).
