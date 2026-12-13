# Upstream contribution notes

How to contribute back to `Moqri-Lab/KnowledgeMap`, the landscape of its open pull
requests, how they overlap with this fork's own changes, and the order in which this
fork should submit its fixes. Prepared as part of the plan
"Fix the remaining open issues of Moqri-Lab/KnowledgeMap (#11, #4, #8)", task 4.

## Contribution workflow

Upstream has **no `CONTRIBUTING.md`** — confirmed on `main` (no `CONTRIBUTING*` file
exists anywhere in the repository). The rules instead live in three places:

- `.github/pull_request_template.md` — the PR body every pull request must follow.
- `.github/ISSUE_TEMPLATE/` — issue forms: `report-issue.yml` (bug reports),
  `suggest-data.yml` (proposals for new evidence/arms) and `config.yml`.
- `ad/sources/ARM_SPEC.md` — the curation rules for the AD map (node/edge schema,
  evidence rules) and `ad/README.md` — what the map is, how it is built, and the
  folder-wide rules (in particular "the map carries no scores").

A contributor must follow these five steps for any change to the AD map:

1. **Branch from `Moqri-Lab` `main`.** All nine open PRs target `Moqri-Lab:main`;
   every contributor works from a fork and opens one PR per issue
   ("The change is small and focused on one issue", per the template).
2. **Verify every evidence quote against Europe PMC**, exactly as `ad/sources/ARM_SPEC.md`
   requires: the quote must be a verbatim contiguous fragment (a full sentence, or at
   least 12 words) of the paper's title or abstract, fetched with
   `https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:<PMID>%20AND%20SRC:MED&resultType=core&format=json`
   (HTML tags stripped before comparing). PMIDs and quotes must never be invented;
   if a quote cannot be verified, the item is dropped.
3. **Rebuild with `python3 ad/build_ad.py --offline`** and commit the regenerated
   outputs (`ad/kg.json`, `ad/index.html`, `ad/QUOTE_CHECK.md`). Offline means only the
   cached abstracts in `ad/sources/abstracts.json` are used; network fetches are allowed
   only to pull abstracts for NEW PMIDs (which then go into the cache), and every run
   ends with an offline rebuild. The build must exit 0 with every quote verified
   (`quotes ok N/N`).
4. **Follow the `.github/pull_request_template.md` checklist**: small and focused on one
   issue; the fix agreed in the issue comments followed (or explained why not); checked
   that it works and nothing else broke; before-and-after screenshots for anything people
   will see; any new figure or fact links to its source; no personal, health or private
   data. The body sections are *What this fixes* (with `Fixes #<issue>`), *What I changed*,
   *How I checked it*, *Screenshots*, *Checklist*.
5. **Attach before/after screenshots for user-visible changes** — the template's
   Before/After screenshot table. Data-only PRs (#5, #6, #7, #9) state that in *How I
   checked it*; the viewer PR (#12) links a live preview instead.

## Open pull requests

Nine PRs are open against `Moqri-Lab:main` (as of this writing):

| PR | Title | Author | Files touched | What it fixes |
| --- | --- | --- | --- | --- |
| [#5](https://github.com/Moqri-Lab/KnowledgeMap/pull/5) | fix: quotes on 6 genetics-arm steps did not support the causal claim | SID-6921 | `ad/arms/apoe.json`, `ad/arms/microglia.json`, plus regenerated `ad/kg.json`, `ad/index.html`, `ad/QUOTE_CHECK.md` | Closes issue #4: swaps/replaces quotes on 6 established genetics steps (am_e2, am_e7, ap_edg5, ap_edg16, ap_edg17, el_e20) so each quote actually supports the claim; marks `ap_edg17` contested; fixes one wrong attribution (PMID 29555425 is van der Lee 2018, not "Rasmussen 2018"); 295/295 quotes verify offline |
| [#6](https://github.com/Moqri-Lab/KnowledgeMap/pull/6) | Fix 8 evidence citations whose author, journal or year doesn't match the PubMed record | albertlieyingadrian | `ad/arms/apoe.json`, `ad/arms/microglia.json`, `kg_prototype/apoe4/kg.json`, regenerated `ad/kg.json`, `ad/index.html`, `ad/QUOTE_CHECK.md` (6 files, no linked issue) | Corrects 8 wrong `cite`/`year` fields (ap_ev2, ap_ev10, g_evF8, g_ev5, g_ev7, g_ev8, mg_ev39, mg_ev40) against Europe PMC records, e.g. the ADAPT items shipped `"year": "Research"`; no quote, PMID, edge or node changes |
| [#7](https://github.com/Moqri-Lab/KnowledgeMap/pull/7) | fix: ta_e1/ta_e10 quote describes correlation, not the hyperphosphorylation claim | SID-6921 | `ad/arms/tau.json`, regenerated `ad/kg.json`, `ad/index.html`, `ad/QUOTE_CHECK.md` | Replaces the `ta_ev21` (Dujardin 2020) quote on edges ta_e1/ta_e10: the old quote ("seeding activity correlates with aggressiveness") described correlation, the new one names the hyperphosphorylated soluble seed-competent species the edges claim; part of issue #4's single-source "established" review |
| [#9](https://github.com/Moqri-Lab/KnowledgeMap/pull/9) | fix: edge merge kept status by iteration order instead of strength | SID-6921 | `ad/build_ad.py`, regenerated `ad/kg.json`, `ad/QUOTE_CHECK.md` (3 files) | Duplicate-edge merge keyed on (source, target, sign) kept whichever edge came first, downgrading the merged `g_eT1` (APOE4→tau) from "established" to "supported"; now keeps the stronger status and logs contested-merge cases instead of silently resolving them |
| [#12](https://github.com/Moqri-Lab/KnowledgeMap/pull/12) | Redesign the map pages on the real data | BanisharifM | 33 files: `ad/index.html` replaced by ES modules (`index.html`, `explore.html`, `gaps.html`, `about.html`, `model.js`), `ad/build_ad.py`, `ad/README.md`, `ad/assets/licenses/`, `tests/km/*` | Viewer redesign: pages read `ad/kg.json` at load so the build no longer rewrites `index.html` (this is why #5/#6/#7/#9 conflict with each other); filters panel, accessibility, node tests; no score added (keeps `ad/README.md`'s no-scores rule) |
| [#13](https://github.com/Moqri-Lab/KnowledgeMap/pull/13) | fix: 11 evidence quotes cut off before β, κ and · | samriddhiusa | `ad/arms/tau.json`, `kg_prototype/apoe4/kg.json`, `kg_prototype/viewer_v2.html`, regenerated `ad/kg.json`, `ad/index.html`, `ad/QUOTE_CHECK.md` | Closes issue #11: extends 11 quotes that ended mid-word ("regions with greater A", "hippocampal atrophy at 4") to the end of their clause/sentence, using the cached abstracts; no other text changes |
| [#14](https://github.com/Moqri-Lab/KnowledgeMap/pull/14) | fix: via_therapy evidence order was nondeterministic across builds | SID-6921 | `kg_prototype` viewer/score build code | `score.score()` built `via_therapy` lists by iterating a plain set, so `viewer_v2.html` picked up a spurious diff on every rebuild; the list is now sorted, output byte-identical across hash seeds |
| [#15](https://github.com/Moqri-Lab/KnowledgeMap/pull/15) | fix: node_var and per-edge items order was nondeterministic across builds | SID-6921 | `kg_prototype` score/viewer build code | Same root cause as #14 for the `node_var` dict and each edge's `items`: both are now sorted before insertion, so rebuilds are byte-for-byte identical across `PYTHONHASHSEED` values |
| [#16](https://github.com/Moqri-Lab/KnowledgeMap/pull/16) | Remove unused drugpos dict and a dl dict immediately overwritten by a second one | SID-6921 | `kg_prototype/build_hbb.py` | Dead code: `drugpos` was defined and never read, and the first `dl` dict was overwritten before anything read it; outputs are byte-identical before/after |

## Conflict map

This fork carries the noradrenergic arm (commit `d90c420`, issue #10: `ad/arms/noradrenergic.json`,
nodes `lc_tau`/`lc_loss`, edges `lc_e1`–`lc_e6`) plus the three fixes of Tasks 1–3:

- **Task 1 — 11 evidence quotes cut off at β/κ/· (upstream issue #11).**
  **Duplicated by PR #13.** Its extended quotes in `ad/arms/tau.json` (ta_ev6, ta_ev8,
  ta_ev13, ta_ev16, ta_ev18, ta_ev28) and `kg_prototype/apoe4/kg.json` are the same fix.
  Whichever lands second will conflict in the regenerated files (`ad/kg.json`,
  `ad/index.html`, `ad/QUOTE_CHECK.md`) and possibly in `ad/arms/tau.json` itself.
- **Task 2 — 6 genetics-arm steps whose quotes do not support the causal claim
  (upstream issue #4).** **Duplicated by PR #5**, which fixes the same six steps
  (am_e2, am_e7, ap_edg5, ap_edg16, ap_edg17, el_e20) and also fixes the van der Lee
  attribution; **PR #7 complements it** with the related `ta_ev21` quote on ta_e1/ta_e10
  from the same #4 review. Fork and #5 conflict in `ad/arms/apoe.json`,
  `ad/arms/microglia.json` and the generated files if the chosen items overlap.
- **Task 3 — make `am_syn_act` reachable (upstream issue #8).**
  **No open PR covers it** — only this fork's fix exists (new exposure node `am_syn_up`,
  edge `am_e10`, evidence `am_ev_synact`, renumbered `am_e14`, in `ad/arms/amyloid.json`).
  It **complements PR #12**, which explicitly keeps the structural notes (the `am_syn_act`
  drop is one of the three in `QUOTE_CHECK.md`) and defers such decisions to the
  maintainers, and it **interacts with PR #9**: both touch `ad/build_ad.py`
  (fork adds an `ARM_LABELS` entry for the noradrenergic arm; #9 rewrites the duplicate-edge
  merge). The edits are in different regions, so a textual conflict is unlikely but a
  rebase is needed.
- **Noradrenergic arm (`d90c420`).** Complements everything: it is new data
  (`ad/arms/noradrenergic.json`, issue #10) and touches `ad/build_ad.py` (one
  `ARM_LABELS` line) and `ad/sources/abstracts.json` (8 new PMIDs). Only #9 and #12 also
  edit `ad/build_ad.py` and the generated files, so any of the three needs a rebase after
  the arm merges. #12 is the structural one: it stops the build from writing
  `ad/index.html` at all, so after #12 the fork's arm (and Tasks 1–3) contribute data only
  and the viewer must be regenerated differently.
- **PRs #6, #14, #15, #16** do not overlap the fork's content: #6 edits different evidence
  items' cite strings (ap_ev2, ap_ev10, g_ev5, g_ev7, g_ev8, g_evF8, mg_ev39, mg_ev40)
  but the same generated files, and #14/#15/#16 are `kg_prototype`-only.

## Recommended submission order

One PR per issue, each branched from upstream `main`, in this order:

1. **Noradrenergic arm (`d90c420`) — first.** It is the only fork change with no upstream
   duplicate (upstream issue #10 is unaddressed), it is purely additive, and landing it
   early forces the smallest rebases for everything after it.
2. **Task 3 (`am_syn_act` reachability, issue #8) — second.** No open PR duplicates it,
   it is small and self-contained in `ad/arms/amyloid.json`, and it is the fix most likely
   to be adopted unchanged.
3. **Task 2 (genetics-arm quote support, issue #4) — third, as a comment before a PR.**
   PR #5 already fixes the same six steps; the fork should contribute its quote checks as
   review input to #5 (or open a complementary PR only for items #5 and #7 leave
   untouched, coordinated with PR #7's `ta_ev21` change) rather than send a duplicate.
4. **Task 1 (β/κ/· quote truncation, issue #11) — last, and probably skipped as a
   duplicate.** PR #13 already implements the same fix; the fork can offer its verified
   quotes as comments on #13 and drop the submission unless #13 stalls.

Rationale: submit the non-duplicated work first so it cannot be invalidated by merges of
#5, #7, #9, #12 or #13, and comment rather than re-submit where an open PR already covers
the issue.
