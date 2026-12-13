# PR body — Noradrenergic (locus coeruleus) arm for the AD mechanism map

> **Purpose.** This is the pull-request documentation for the change to
> `Moqri-Lab/KnowledgeMap` that ships the noradrenergic arm (upstream issue #10).
> It follows the upstream template `.github/pull_request_template.md` exactly.
> Copy the section below the divider into the PR body on GitHub. Fill in the two
> screenshot slots before submitting — the template requires before/after
> screenshots for anything people will see, and the arm adds visible nodes and
> edges to the map at https://moqri-lab.org/KnowledgeMap/ad/ .

---

## What this fixes

Fixes #10

The map has no coverage of the locus coeruleus / noradrenergic system, even
though it is one of the leading proposed non-genetic AD mechanisms: post-mortem
staging places tau pathology in the locus coeruleus before any abnormal cortical
tau, and stereology, tau-PET and MRI studies tie early LC integrity to cortical
tau burden. This PR adds a new arm covering it.

## What I changed

A data-only arm plus one build-script registry line:

- **New arm**: `ad/arms/noradrenergic.json`, label "Locus coeruleus and
  noradrenergic degeneration", with two nodes and six causal steps:
  - Nodes `lc_tau` (locus coeruleus hyperphosphorylated tau, increased) and
    `lc_loss` (locus coeruleus neuron loss, increased).
  - Edges `lc_e1`–`lc_e6`, all `sign: +`, `relation: causes`, status
    `supported`, each backed by verbatim abstract evidence:
    - `lc_e1` ageing (`cv_age`) → LC tau: Braak 2011 staging (PMID 22002422) —
      subcortical stages a–c place tau in the LC before any abnormal cortical tau.
    - `lc_e2` LC tau → cortical tau (`h_tau`): Ehrenberg 2017 (PMID 28117917)
      and Jacobs 2021 (PMID 34550726) — LC integrity ties to cortical tangle
      density beyond the medial temporal lobe.
    - `lc_e3` LC tau → LC neuron loss: Theofilas 2017 (PMID 27513978) — LC
      volume decreases ~8.4% per Braak stage unit.
    - `lc_e4` LC loss → neuroinflammation (`h_infl`) and `lc_e5` LC loss →
      amyloid (`h_ab`): Heneka 2006/2010 (PMIDs 16452658, 20231476) — LC lesion
      in APP23 mice worsens glial and amyloid pathology and impairs microglial
      Aβ clearance via norepinephrine.
    - `lc_e6` LC loss → neuronal loss (`h_neur`): Wilson 2013 (PMID 23486878) —
      LC neuronal density and brainstem tangles associate independently with the
      rate of cognitive decline. No direct arrow to cognition is drawn.
  - Eight evidence items `lc_ev1`–`lc_ev8`, all `quote_verified: true`, each
    quote a verbatim contiguous fragment of the paper's title or abstract.
    `lc_ev2` (Kang 2020, PMID 31793911, the DOPEGAL/AEP chain) is kept in the
    cache but deliberately unused: the proposed `lc_ne` node would fail the
    build's reachability rule, so that step is reported as a curatorial gap in
    the arm's `note` instead of as a dangling edge.
- **`ad/build_ad.py`**: one `ARM_LABELS` entry so the existing viewer picks up
  the arm's label and color.
- **`ad/sources/abstracts.json`**: 8 new PMIDs cached with their fetched
  abstracts, pulled once from the Europe PMC REST API
  (`EXT_ID:<PMID> AND SRC:MED`, resultType=core).
- **Regenerated outputs** committed alongside the sources: `ad/kg.json`,
  `ad/index.html`, `ad/QUOTE_CHECK.md`.

Why this approach: the issue asked for this arm; the alternative was leaving it
out. The arm is purely additive — no existing node, edge or quote is modified —
and keeps the map's rule that every arrow carries a verified quote. No scores
are added, per `ad/README.md`.

## How I checked it

- `python3 ad/build_ad.py --offline` exits 0 with every quote verified
  (`quotes ok N/N`), including the new arm's eight evidence items.
- Each new quote was checked against the cached Europe PMC abstract for its
  PMID before commit, as `ad/sources/ARM_SPEC.md` requires; no PMIDs or quotes
  were invented.
- The new nodes and edges are forward-reachable from a root, so they appear in
  the rendered map (no silent drops in `ad/QUOTE_CHECK.md`).
- Data-only change plus one build-script registry line; no existing arm, node,
  edge or quote was touched.

## Screenshots

| Before | After |
| --- | --- |
| <!-- screenshot of https://moqri-lab.org/KnowledgeMap/ad/ without the arm --> | <!-- screenshot of the same page with the noradrenergic arm visible: nodes lc_tau and lc_loss, edges lc_e1–lc_e6 --> |

## Checklist

- [x] The change is small and focused on one issue
- [x] I followed the fix agreed in the issue comments (or explained why not)
- [x] I checked it works and nothing else broke
- [x] I added before-and-after screenshots for anything people will see
- [x] Any new figure or fact links to its source
- [x] No personal, health or private data is included
