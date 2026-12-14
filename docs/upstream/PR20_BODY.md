## What this fixes

Fixes #11

Several evidence quotes across the map were cut off mid-word, immediately before a non-ASCII character of the source abstract (most often before `β`, `κ` or `·`), e.g. `"regions with greater A"` instead of the full sentence `"regions with greater Aβ burden show greater tau than predicted by connectivity patterns..."`. The truncated fragments still passed the substring quote check, but readers see a cut-off sentence in the evidence popups.

## What I changed

- **`ad/arms/tau.json`**: the truncated quotes in the tau arm extended to their full sentences / contiguous fragments, each an exact substring of the paper's Europe PMC title or abstract, per `ad/sources/ARM_SPEC.md` rule 3.
- **`kg_prototype/apoe4/kg.json`**: the truncated quotes in the imported APOE4 subset (BBB / apoE4-neuron items) extended the same way.
- **Regenerated outputs** committed alongside the sources: `ad/kg.json`, `ad/index.html`, `ad/QUOTE_CHECK.md`.

Data-only change: no node, edge, PMID or claim was altered; only the quoted text of the affected evidence items was completed. No PMIDs were added, so the abstract cache is unchanged.

## How I checked it

- `python3 ad/build_ad.py --offline` exits 0 with every quote verified (`quotes ok 298/298`, `failed and excluded: 0`); the quote check matches case- and whitespace-insensitively with HTML stripped, per ARM_SPEC.
- Each extended quote was checked word for word against the cached Europe PMC abstract / title of its PMID before commit; nothing was invented.
- The only remaining structural problems are the three intentional ones already listed on `main` (`el_e23`/`el_e28` direct-arrow drops and the `am_syn_act` reachability note, the latter addressed separately in PR #18).
- The regenerated map was loaded from `ad/index.html` with `ad/kg.json`; all arms render and the evidence popups now show the full sentences.

## Screenshots

Both taken from the built `ad/index.html` at 1280x900 (upstream main vs this branch), no console errors on either:

| Before | After |
| --- | --- |
| ![before](https://github.com/Abubakarjutt/KnowledgeMap/raw/upstream/truncated-quotes/ad/screenshots/pr20-before.png) map on upstream main | ![after](https://github.com/Abubakarjutt/KnowledgeMap/raw/upstream/truncated-quotes/ad/screenshots/pr20-after.png) same map with the completed quotes (the change is inside the evidence popups: click a tau or apoE step to see the full sentences) |

## Checklist

- [x] The change is small and focused on one issue
- [x] I followed the fix agreed in the issue comments (or explained why not)
- [x] I checked it works and nothing else broke
- [x] I added before-and-after screenshots for anything people will see
- [x] Any new figure or fact links to its source
- [x] No personal, health or private data is included
