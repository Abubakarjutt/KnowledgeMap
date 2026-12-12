# Add the locus coeruleus / noradrenergic arm to the AD mechanism map (issue #10) Implementation Plan

**Goal:** Add a separate curated arm ad/arms/noradrenergic.json with nodes lc_tau and lc_loss and exactly the six edges issue #10 proposes, verify every evidence quote verbatim against ad/sources/abstracts.json, register the arm label in ad/build_ad.py, and regenerate ad/kg.json, ad/index.html and ad/QUOTE_CHECK.md through the declared offline check so all quotes report 100% verified and no pre-existing content changes.

**Architecture:** ad/build_ad.py globs ad/arms/*.json and merges every arm into one graph, so the new content is pure data: ad/arms/noradrenergic.json holds nodes lc_tau and lc_loss plus edges lc_e1..lc_e6, all tagged review_section 'beyond_review'. The only code edit is one ARM_LABELS entry. Evidence PMIDs 22002422, 31793911, 28117917, 34550726, 27513978, 16452658, 20231476, 23486878 are fetched by the existing fetch() into ad/sources/abstracts.json (indent=0, sort_keys, CRLF) with one online build run, after which python3 ad/build_ad.py --offline is the declared check that writes ad/kg.json, ad/index.html and ad/QUOTE_CHECK.md. lc_ne and the MAO-A/DOPEGAL/AEP chain are omitted because the build's reachability rule drops process nodes with no incoming edge; the gap is recorded as a note in the new arm, not as a structural note. The ageing root stays the existing cv_age node in ad/arms/clearance_vascular.json. The uncommitted work in .rewire/worktrees/20261212-150756-3711c5 is reference only; ad/arms/amyloid.json and the am_syn_act note stay untouched and the discrepancy is reported to the approver.

**Spec:** docs/rewire/specs/2026-12-12-add-a-locus-coeruleus-noradrenergic-arm-to-the-ad--design.md

## Global Constraints
- New arm file path/name: ad/arms/noradrenergic.json.
- Node ids: lc_tau (LC hyperphosphorylated tau), lc_loss (LC neuron loss); omit lc_ne / MAO-A→DOPEGAL→AEP and note the gap.
- Candidate PMIDs: 22002422 (Braak 2011), 31793911 (Kang 2020), 28117917 (Ehrenberg 2017), 34550726 (Jacobs 2021), 27513978 (Theofilas 2017), 16452658 (Heneka 2006), 20231476 (Heneka 2010), 23486878 (Wilson 2013).
- Edges exactly: ageing→lc_tau (+, supported, PMID 22002422); lc_tau→h_tau (+, supported, 22002422/28117917/34550726); lc_tau→lc_loss (+, supported, 27513978); lc_loss→h_infl and lc_loss→h_ab (+, supported, 16452658/20231476); lc_loss→h_neur (+, supported, 23486878); no arrow from any new node to h_cog or h_ad.
- review_section 'beyond_review' on every new node and every new edge.
- Europe PMC fetch query EXT_ID:<pmid> AND SRC:MED, resultType=core, format=json, exactly as ad/build_ad.py's fetch() does it.
- ad/sources/abstracts.json keeps json.dumps(cache, indent=0, sort_keys=True) with CRLF line endings and records shaped {title, abstract, journal, year}.
- Only patch ad/build_ad.py to add ARM_LABELS['noradrenergic'] = 'Locus coeruleus and noradrenergic'; norm(), verify(), fetch(), the structural drop rules, DEEP_DIVES/ALIASES/RELABEL and the output writers stay exactly as they are.
- Quote must be a verbatim substring of the cached title or abstract after norm(), ≥20 chars after norm() with trailing period stripped; unmatched quotes are dropped and their edge recorded in QUOTE_CHECK.md, never rewritten.
- The ageing root is the existing cv_age node in ad/arms/clearance_vascular.json; do not create a duplicate ageing node.
- Evidence ids lc_ev1..lc_ev8 and edge ids lc_e1.. must be unique across the merged graph; no change to ad/short_labels.json.
- Declared check: python3 ad/build_ad.py --offline regenerates ad/kg.json, ad/index.html and ad/QUOTE_CHECK.md.
- ad/kg.json stays valid JSON with schema_version '0.2-ad' and the same schema.
- Do not modify ad/arms/amyloid.json, ad/README.md, kg_prototype, or .github/; nothing is submitted or pushed; nothing is committed from .rewire/worktrees/20261212-150756-3711c5.
- No new tests, CI workflows or build tooling are introduced.

## Review Focus
- The build run online before --offline must not silently add or alter any other node, edge or evidence item in ad/kg.json.
- ad/sources/abstracts.json must keep CRLF line endings and indent=0/sort_keys style after the 8 records are appended, so the diff shows only additions.
- lc_ne must not appear as a node, edge or structural drop note; the LC→tau DOPEGAL/AEP gap belongs in a note in ad/arms/noradrenergic.json.
- The am_syn_act drop note stays in ad/QUOTE_CHECK.md on this branch; the discrepancy with the earlier run must be reported, not silently fixed.
- Edge and evidence ids must not collide with ids already produced by the eight existing arm files.

---

## Task 1: Noradrenergic arm, verified quotes and offline rebuild

Create ad/arms/noradrenergic.json with nodes lc_tau and lc_loss and the six issue-#10 edges, add the 8 evidence PMIDs to ad/sources/abstracts.json in the existing byte style, add the single ARM_LABELS entry in ad/build_ad.py, and regenerate the map offline so every quote reports verified and pre-existing content is unchanged.

**Files:**
- Create: `ad/arms/noradrenergic.json`
- Modify: `ad/build_ad.py`
- Modify: `ad/sources/abstracts.json`
- Modify: `ad/kg.json`
- Modify: `ad/index.html`
- Modify: `ad/QUOTE_CHECK.md`

**Interfaces:**
- Consumes: `existing: ad/build_ad.py glob of ad/arms/*.json merged into one graph, roots = nodes with kind in ('variant','exposure')`, `existing: norm(text: str) -> str in ad/build_ad.py`, `existing: verify(evidence, cache) -> bool in ad/build_ad.py`, `existing: fetch(pmid: str) -> record in ad/build_ad.py`, `existing: ad/sources/abstracts.json cache keyed by PMID with {title, abstract, journal, year}`, `existing: cv_age node (kind 'exposure', label 'Advanced age') in ad/arms/clearance_vascular.json`
- Produces: `ad/arms/noradrenergic.json: arm dict with nodes lc_tau and lc_loss and edges lc_e1..lc_e6, each item carrying review_section 'beyond_review'`, `ad/build_ad.py: ARM_LABELS entry 'noradrenergic': 'Locus coeruleus and noradrenergic'`, `ad/sources/abstracts.json: records for PMIDs 22002422, 31793911, 28117917, 34550726, 27513978, 16452658, 20231476, 23486878`

**Criteria:**
- AC-1 (change): After python3 ad/build_ad.py --offline, ad/kg.json (schema_version '0.2-ad') contains nodes lc_tau and lc_loss, both reachable from cv_age, and exactly the six new edges ageing(cv_age)→lc_tau, lc_tau→h_tau, lc_tau→lc_loss, lc_loss→h_infl, lc_loss→h_ab, lc_loss→h_neur, each with sign '+', status 'supported', review_section 'beyond_review', and there is no edge whose source is lc_tau or lc_loss and whose target is h_cog or h_ad.
- AC-2 (change): ad/QUOTE_CHECK.md written by that offline run reports every evidence item verified with 0 failures (100% verified) and its evidence count equals the number of evidence items actually emitted for the arm as built; every quote for lc_ev1..lc_ev8 is a verbatim substring of the title or abstract of its PMID in ad/sources/abstracts.json after norm(), and any candidate quote that did not match is absent from the arm with its edge recorded in QUOTE_CHECK.md.
- AC-3 (preserve): Everything that existed before is unchanged: ad/kg.json still contains every previously emitted node, edge and evidence item with the same ids, fields and values apart from the build date and the new LC content; ad/sources/abstracts.json parses as JSON whose existing records are byte-identical and whose 8 new records use {title, abstract, journal, year} in the file's existing indent=0, sorted-keys, CRLF style; and ad/arms/amyloid.json, ad/README.md and kg_prototype/ are untouched.

- [ ] run python3 ad/build_ad.py --offline on the current branch and record ad/kg.json plus ad/QUOTE_CHECK.md as the baseline; check the command exits 0.
- [ ] read ad/sources/ARM_SPEC.md, ad/arms/tau.json and ad/ISSUE_10_PROPOSAL.md, and confirm the node/edge/evidence field names used in ad/arms/tau.json.
- [ ] add the 8 records for PMIDs 22002422, 31793911, 28117917, 34550726, 27513978, 16452658, 20231476, 23486878 to ad/sources/abstracts.json using ad/build_ad.py's fetch(); run python3 -c 'import json,sys;json.load(open(sys.argv[1]))' ad/sources/abstracts.json: it parses.
- [ ] implement ad/arms/noradrenergic.json with nodes lc_tau and lc_loss and edges lc_e1..lc_e6 per ad/sources/ARM_SPEC.md; run python3 -m json.tool ad/arms/noradrenergic.json: it parses.
- [ ] add ARM_LABELS['noradrenergic'] = 'Locus coeruleus and noradrenergic' to ad/build_ad.py and change nothing else in that file; run git diff --stat ad/build_ad.py: one added line.
- [ ] run python3 ad/build_ad.py --offline; run python3 -m json.tool ad/kg.json: it parses and ad/QUOTE_CHECK.md shows 0 failures.
- [ ] compare the regenerated ad/kg.json with the baseline recorded in step 1 excluding 'lc_*' ids and the build date, and confirm ad/README.md, ad/arms/amyloid.json and kg_prototype/ show no diff.
