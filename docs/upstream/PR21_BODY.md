## What this fixes

Fixes #4

Quotes on several genetics-arm steps did not support the causal claim or direction: the quoted sentences described correlations, different variants, or the opposite of what the edge asserts (e.g. the A673T quote used for an amyloid step described cognitive protection rather than the claimed mechanism; `ap_edg17` claimed apoE-Christchurch reduces amyloid seeding although its cited evidence supports only a tau effect). The build's substring check passed them because the words do appear in the abstracts — the problem is curatorial, not mechanical.

## What I changed

- **`ad/arms/amyloid.json`, `ad/arms/apoe.json`, `ad/arms/endolysosome.json`, `ad/arms/microglia.json`**: the quotes on the failing genetics-arm steps were replaced or extended so each quote actually supports the edge's causal claim and direction, as `ad/sources/ARM_SPEC.md` rule 3 requires.
- **`ap_edg17`** (APOE Christchurch): status changed `supported` -> `contested` with a note explaining that the cited evidence shows unusually high amyloid despite limited tau — a tau effect (`ap_edg18`), not reduced amyloid seeding; the unsupported evidence items were removed from it.
- **`ad/arms/microglia.json`**: added evidence item `mg_ev_eskandari` (Eskandari-Sedighi 2024, Mol Neurodegener, PMID 38802940) on the contested CD33 step, quote verified verbatim against the cached Europe PMC abstract; the PMID is cached in `ad/sources/abstracts.json`.
- **Regenerated outputs** committed alongside the sources: `ad/kg.json`, `ad/index.html`, `ad/QUOTE_CHECK.md`.

## How I checked it

- `python3 ad/build_ad.py --offline` exits 0 with every quote verified (`quotes ok 300/300`, `failed and excluded: 0`); quotes are matched case- and whitespace-insensitively with HTML stripped, per ARM_SPEC.
- Every new or replaced quote was checked word for word against the cached Europe PMC title/abstract of its PMID before commit; no PMIDs or quotes were invented, and items that could not be verified were dropped rather than kept.
- The only remaining structural problems are the three intentional ones listed on `main` (`el_e23`/`el_e28` direct-arrow drops and the `am_syn_act` reachability note, addressed separately in PR #18).
- This branch is stacked on the truncated-quotes PR (issue #11); its diff against that PR is exactly the genetics-arm curation above.

## Screenshots

Both taken from the built `ad/index.html` at 1280x900 (upstream main vs this branch), no console errors on either:

| Before | After |
| --- | --- |
| ![before](https://github.com/Abubakarjutt/KnowledgeMap/raw/upstream/truncated-quotes/ad/screenshots/pr20-before.png) map on upstream main | ![after](https://github.com/Abubakarjutt/KnowledgeMap/raw/upstream/truncated-quotes/ad/screenshots/pr20-after.png) same map with the curated quotes (the change is inside the evidence popups: click the six steps named in the issue to see quotes that support the claim; `ap_edg17` now shows as contested) |

## Checklist

- [x] The change is small and focused on one issue
- [x] I followed the fix agreed in the issue comments (or explained why not)
- [x] I checked it works and nothing else broke
- [x] I added before-and-after screenshots for anything people will see
- [x] Any new figure or fact links to its source
- [x] No personal, health or private data is included
