# PR body — Noradrenergic (locus coeruleus) arm for the AD mechanism map (stacked on #18)

> **Purpose.** Documentation for the pull request to `Moqri-Lab/KnowledgeMap`
> that ships the noradrenergic arm (upstream issue #10) from this fork, built on
> top of PR #18 (issue #8). Follows the upstream template
> `.github/pull_request_template.md`. Copy the section below the divider into
> the PR body on GitHub.

---

## What this fixes

Fixes #10

The map has no coverage of the locus coeruleus / noradrenergic system, even
though it is one of the leading proposed non-genetic AD mechanisms: post-mortem
staging places tau pathology in the locus coeruleus before any abnormal cortical
tau, and stereology, tau-PET and MRI studies tie early LC integrity to cortical
amyloid and glial inflammation.

This replaces the earlier, now-closed PR #17. Because it is stacked on PR #18
(issue #8: `am_syn_act` reachability), the conflicts in the regenerated
artifacts (`ad/kg.json`, `ad/index.html`, `ad/QUOTE_CHECK.md`) were resolved
locally by merging both fixes and rerunning `python3 ad/build_ad.py --offline`,
so this PR's diff against PR #18 is exactly the noradrenergic arm.

## What I changed

A new data-only arm, `ad/arms/noradrenergic.json`, plus the build's arm registry:

- **New arm**: "Locus coeruleus / noradrenergic" with two nodes and six causal
  steps:
  - Nodes `lc_tau` (Locus coeruleus tau pathology) and `lc_loss` (Noradrenergic
    degeneration / locus coeruleus loss).
  - Edges `lc_e1`–`lc_e6`, each backed by verbatim abstract evidence from the
    cited PMIDs.
- One `ARM_LABELS` line in `ad/build_ad.py`.
- **`ad/sources/abstracts.json`**: 8 new PMIDs cached with their fetched
  abstracts, pulled once from the Europe PMC REST API
  (`EXT_ID:<PMID> AND SRC:MED`, resultType=core).
- **Regenerated outputs** committed alongside the sources: `ad/kg.json`,
  `ad/index.html`, `ad/QUOTE_CHECK.md`.

The six edges match the fix proposed in issue #10: `cv_age -> lc_tau` (Braak
2011), `lc_tau -> h_tau` (Braak 2011; Ehrenberg 2017; Jacobs 2021),
`lc_tau -> lc_loss` (Theofilas 2017), `lc_loss -> h_infl` and `lc_loss -> h_ab`
(Heneka 2006; Heneka 2010), and `lc_loss -> h_neur` (Wilson 2013; Heneka 2006),
since the map does not allow direct arrows to cognitive decline. Kang 2020's
`lc_ne` node (MAO-A -> DOPEGAL -> AEP) is deliberately omitted because the
build's reachability rule drops a node that is not on a cause -> AD path; that
gap is recorded in a note in the arm file.

Why this approach: the issue asked for this arm; the alternative was leaving it
out. The arm is purely additive — no existing node, edge or quote is modified —
and keeps the map's rule that every arrow carries a verified quote. No scores
are added, per `ad/README.md`.

## How I checked it

- `python3 ad/build_ad.py --offline` exits 0 with every quote verified
  (`quotes ok 307/307`; 300 evidence items of the base map plus the arm's own
  items and the #8 additions), including the new arm's eight evidence items.
- Graph counts went from the #18 base to 10 arms / 100 states / 190 causal
  steps with the arm added; every existing item is unchanged.
- Each new quote was checked against the cached Europe PMC abstract for its
  PMID before commit, as `ad/sources/ARM_SPEC.md` requires; no PMIDs or quotes
  were invented.
- The new nodes and edges are forward-reachable from a root, so they appear in
  the rendered map (no silent drops in `ad/QUOTE_CHECK.md`).
- Data-only change plus one build-script registry line; no existing arm, node,
  edge or quote was touched.

## Screenshots

Both taken from the built `ad/index.html` at the same viewport (1280x900),
before vs after, no console errors on either:

| Before | After |
| --- | --- |
| ![before](https://github.com/Abubakarjutt/KnowledgeMap/raw/rewire/pr-arm/ad/screenshots/pr17-before.png) base map without the arm | ![after](https://github.com/Abubakarjutt/KnowledgeMap/raw/rewire/pr-arm/ad/screenshots/pr17-after.png) 98 states, 188 steps, the new ninth arm |

## Checklist

- [x] The change is small and focused on one issue
- [x] I followed the fix agreed in the issue comments (or explained why not)
- [x] I checked it works and nothing else broke
- [x] I added before-and-after screenshots for anything people will see
- [x] Any new figure or fact links to its source
- [x] No personal, health or private data is included
