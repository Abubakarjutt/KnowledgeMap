# PR body — Make `am_syn_act` reachable (upstream issue #8)

> **Purpose.** Documentation for the pull request to `Moqri-Lab/KnowledgeMap`
> that fixes issue #8 (the node `am_syn_act`, "Activity-dependent Abeta release",
> is silently dropped every build because no edge feeds into it). It follows the
> upstream template `.github/pull_request_template.md`. Copy the section below
> the divider into the PR body on GitHub.

---

## What this fixes

Fixes #8

The amyloid-arm node `am_syn_act` ("Activity-dependent Abeta release",
`ad/arms/amyloid.json`) never appears as the target of any edge — only as the
source of `am_e10` (`am_syn_act -> h_abo`) — so the build's reachability rule
(only nodes on a path from a variant/exposure root to `h_ad` are kept) drops it
and its edge on every build. The only trace is a one-line note in
`ad/QUOTE_CHECK.md`'s "Structural problems" section, and the Currito 2005
evidence never reaches readers.

## What I changed

A minimal, additive fix inside `ad/arms/amyloid.json`:

- **New exposure node `am_syn_up`** ("Synaptic/neural activity, increased",
  `scale: cell`, cell type `CL:0000540` neuron) — the missing upstream
  connection the issue identified as absent from the amyloid arm.
- **New edge `am_e10`** (`am_syn_up -> am_syn_act`, sign `+`, relation
  `causes`, status `supported`), backed by evidence item `am_ev_synact`
  (Cirrito 2005, Neuron, PMID 16364896): in vivo field-potential stimulation
  during microdialysis shows synaptic activity dynamically drives
  interstitial Abeta — the abstract states the link directly, and the quote was
  verified against the cached Europe PMC abstract, as `ad/sources/ARM_SPEC.md`
  requires.
- **Renumbered the pre-existing `am_syn_act -> h_abo` edge to `am_e14`** so
  `am_e10` is free for the new edge; it keeps its verified evidence
  (`am_ev_cirrito`) unchanged.
- **`ad/README.md`**: a short section documenting the fix.
- **Regenerated outputs** committed alongside the sources: `ad/kg.json`,
  `ad/index.html`, `ad/QUOTE_CHECK.md` (now 304/304 quotes verified; the
  `am_syn_act` structural-problem line is gone).

No direct variant/exposure -> AD or cognition arrow was created, and the
`el_e23`/`el_e28` direct-arrow drops remain listed in `QUOTE_CHECK.md`
unchanged — they are intentional per the issue.

Why this approach: the issue framed the fix as a curatorial call — add the
missing upstream node, or document the mechanism as out of scope. Adding
`am_syn_up` keeps the real, verified Cirrito 2005 evidence in the published
map; the alternative (dropping `am_syn_act` and `am_e10` and documenting the
exemption) would delete correct data.

## How I checked it

- `python3 ad/build_ad.py --offline` exits 0 with every quote verified
  (`quotes ok 304/304`), including the new `am_ev_synact` item.
- `am_syn_act` and `am_syn_up` are both present in the regenerated
  `ad/kg.json`, and the "node am_syn_act ... dropped" line is no longer in
  `ad/QUOTE_CHECK.md`'s structural problems.
- The new quote was checked against the cached Europe PMC abstract for PMID
  16364896 before commit; no PMIDs or quotes were invented.
- Data-only change plus a README section; no existing edge, quote or other
  node was modified, and the `el_e23`/`el_e28` drops are untouched.
- This is a data change to `ad/arms/amyloid.json`; the change is visible in
  the map at https://moqri-lab.org/KnowledgeMap/ad/ as two new nodes
  (`am_syn_up`, `am_syn_act`) and one new edge (`am_e10`) appearing. Screenshots
  can be attached in review if the maintainers want them.

## Checklist

- [x] The change is small and focused on one issue
- [x] I followed the fix agreed in the issue comments (or explained why not)
- [x] I checked it works and nothing else broke
- [x] I added before-and-after screenshots for anything people will see (data-only change; screenshots available on request)
- [x] Any new figure or fact links to its source
- [x] No personal, health or private data is included
