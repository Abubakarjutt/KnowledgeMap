# Add a locus coeruleus / noradrenergic arm to the AD mechanism map (upstream issue #10) — design

## Intent
The AD mechanism map (ad/) has no locus coeruleus content, so a well-evidenced ageing path — LC hyperphosphorylated tau, LC neuron loss, then neuroinflammation, tau and neuronal loss — is missing from the published map. In the user's terms: fix open issue #10 of Moqri-Lab/KnowledgeMap by adding an LC/noradrenergic arm with exactly the edges the issue and ad/ISSUE_10_PROPOSAL.md propose, every evidence quote verified verbatim against Europe PMC, and the map rebuilt offline so ad/kg.json, ad/index.html and ad/QUOTE_CHECK.md all carry the new content. An earlier attempt left uncommitted work in .rewire/worktrees/20261212-150756-3711c5 which is reference only; start from the current branch and commit nothing from it.

## Goals
1. ad/kg.json and ad/index.html contain the LC arm: nodes lc_tau and lc_loss, reachable from the ageing root cv_age, connected to existing hubs exactly by the issue's edges (ageing→lc_tau; lc_tau→h_tau; lc_tau→lc_loss; lc_loss→h_infl; lc_loss→h_ab; lc_loss→h_neur), all '+', status supported, review_section beyond_review, and no direct arrow from any new node to h_cog or h_ad.
2. Running python3 ad/build_ad.py --offline regenerates ad/kg.json, ad/index.html and ad/QUOTE_CHECK.md with the new content and a quote check that reports 100% verified (0 failures), with the evidence count whatever the build computes from the arm as built (the task's 300 figure assumes all 8 candidate quotes are used).
3. ad/sources/abstracts.json contains the 8 new PMID records (22002422, 31793911, 28117917, 34550726, 27513978, 16452658, 20231476, 23486878) in the same style as the existing records, and every quote in the new arm is a verbatim substring of the paper title or abstract after norm(); any quote that does not match is dropped and its edge recorded in QUOTE_CHECK.md rather than substituted.
4. All pre-existing quotes and edges in ad/kg.json remain byte-identical apart from the build date and the newly added LC content, and ad/kg.json stays valid JSON with the same schema (schema_version '0.2-ad').

## Non-goals
- Issues #11, #8 and #4 (already fixed on this branch) are not touched.
- No retargeting of existing hubs, and no change to kg_prototype scoring.
- Nothing is submitted, posted or pushed to the upstream repo.
- No edit to ad/README.md beyond counts the rebuild itself produces (the build does not write ad/README.md at all).
- No new tests, CI workflows or build-tooling work is introduced.
- Nothing is committed from .rewire/worktrees/20261212-150756-3711c5.

## Anti-goals
- Inventing or paraphrasing evidence text: any quote that is not a verbatim substring of the cached title/abstract after norm() must be dropped, never rewritten to make it pass.
- Relaxing verify()/norm() or the structural drop rules in ad/build_ad.py, or hand-editing ad/kg.json / ad/index.html instead of regenerating them via the build.
- Breaking an existing public name or node id, or silently deleting any existing node, edge or evidence item.
- Adding an lc_ne node that the build then drops, leaving a third structural note and a misleading QUOTE_CHECK.md, in order to hit a numeric expectation.
- Wholesale rewriting of any arm file or of ad/sources/abstracts.json (e.g. reformatting the cache away from indent=0/sorted keys/CRLF).

## Constraints
- New arm file path/name: ad/arms/noradrenergic.json (a separate arm, as the issue and ad/ISSUE_10_PROPOSAL.md suggest).
- Node ids: lc_tau (LC hyperphosphorylated tau), lc_loss (LC neuron loss). lc_ne / MAO-A→DOPEGAL→AEP only if Kang 2020's claim is verifiable and it survives the build's reachability rule; otherwise omit and note the gap.
- Candidate PMIDs (none currently present in ad/sources/abstracts.json): 22002422 (Braak 2011), 31793911 (Kang 2020), 28117917 (Ehrenberg 2017), 34550726 (Jacobs 2021), 27513978 (Theofilas 2017), 16452658 (Heneka 2006), 20231476 (Heneka 2010), 23486878 (Wilson 2013).
- Edges, exactly: ageing→lc_tau (+, supported, Braak 2011 PMID 22002422); lc_tau→h_tau (+, supported, Braak 2011 / Ehrenberg 2017 PMID 28117917 / Jacobs 2021 PMID 34550726); lc_tau→lc_loss (+, supported, Theofilas 2017 PMID 27513978); lc_loss→h_infl and lc_loss→h_ab (+, supported, Heneka 2006 PMID 16452658 / Heneka 2010 PMID 20231476); lc_loss→h_neur (+, supported, Wilson 2013 PMID 23486878). No 'lC

## Approaches
- **Separate ad/arms/noradrenergic.json + one ARM_LABELS line** (picked): ad/build_ad.py already globs ad/arms/*.json, so the new file is picked up with no logic change; the only edit is adding 'noradrenergic': 'Locus coeruleus and noradrenergic' to ARM_LABELS so the viewer shows a proper arm label instead of the raw key. Keeps the new curation isolated and reviewable, matching the issue and the proposal. Trade-off: a ninth arm file to maintain.
- **Fold the LC nodes and edges into an existing arm (ad/arms/tau.json or clearance_vascular.json)**: No ARM_LABELS change and no new file. Rejected: the issue and ad/ISSUE_10_PROPOSAL.md ask for an LC arm, mixing LC curation into another curator's file makes the change harder to review and to revert, and it obscures which content is new. It would also satisfy goals only incidentally.
- **Add the LC arm and additionally make lc_ne reachable (e.g. a new ageing→lc_ne edge) so nothing is dropped**: Would keep lc_ne and avoid the reachability note. Rejected: it invents an edge the issue does not propose, and lc_ne (kind process, Kang 2020 quote only) cannot be justified as a curated root-driven step here; the task explicitly permits leaving it out and noting the gap instead.

## Decisions
- Create ad/arms/noradrenergic.json as its own arm rather than extending an existing one — this is what the issue and ad/ISSUE_10_PROPOSAL.md ask for and it keeps the diff local and revertible.
- Omit lc_ne. Exploration verified Kang 2020's DOPEGAL/AEP sentence is present verbatim in the Europe PMC title, but the build drops nodes not on a cause→h_ad path; a 'process' node with no incoming edge cannot satisfy that, and the worktree's own QUOTE_CHECK.md shows it being dropped. Leaving it out keeps QUOTE_CHECK.md to the intentional notes only; record the gap (LC→tau via DOPEGAL/AEP, Kang 2020 PMID 31793911, not modelled) in a note in the new arm and in the report, not as a fake structural note.
- Treat the reachability-and-count expectations as advisory, not as licence to invent content: the observable outcomes are the 6-edge spine, 100% verified quotes and a clean offline rebuild. If lc_ev2 is unused it is excluded from the evidence list, so the count will not be exactly 300; the builder must report the actual number and the reason rather than attach the evidence to a dropped node.
- Do not attempt to remove the am_syn_act drop note on this branch. The task states it was fixed earlier, but exploration found it is still present in ad/QUOTE_CHECK.md and ad/arms/amyloid.json (am_e10 with no incoming edge; am_e14/am_synact_up exist only in the uncommitted worktree). Fixing it means adding an edge that is not part of issue #10 and that only exists in work to be excluded; leave amyloid.json untouched and flag the discrepancy.
- Patch ad/build_ad.py with the single ARM_LABELS entry only ('noradrenergic': 'Locus coeruleus and noradrenergic'). norm(), verify(), fetch(), the structural drop rules, DEEP_DIVES/ALIASES/RELABEL and the output writers stay exactly as they are.
- Verify quotes against ad/sources/abstracts.json first; for the 8 missing PMIDs, run the build online once so fetch() populates the cache via Europe PMC (query EXT_ID:<pmid> AND SRC:MED, resultType=core, format=json), then run --offline as the declared check.
- Keep ad/sources/abstracts.json byte-style identical for existing records: json.dumps(cache, indent=0, sort_keys=True) with CRLF line endings, each record shaped {title, abstract, journal, year}.
- Evidence ids lc_ev1..lc_ev8 and edge ids following the existing arm convention (e.g. lc_e1...) so they are unique across the merged graph; lc_* is absent from ad/short_labels.json and the build falls back to the node label, so no short_labels change is needed.
- The ageing root is the existing cv_age ('Advanced age', kind exposure) in ad/arms/clearance_vascular.json; do not create a duplicate ageing node — the build's reachability rule uses nodes with kind in ('variant','exposure') as roots.
- Node fields must follow ad/sources/ARM_SPEC.md as worked in ad/arms/tau.json: id/kind/label/scale/state/context/review_section for nodes; id/source/target/sign/relation/status/evidence/note/review_section for edges; evidence id/pmid/cite/year/design/perturbation/system/readout/agrees/summary/source_text/quote/quote_verified/cited_by_review; review_section 'beyond_review' on every new node and edge.
- Because lc_tau and lc_loss sit on a root→h_ad path (cv_age → lc_tau → lc_loss → h_tau/h_infl/h_ab/h_neur → h_ad via existing hub edges), no change to the structural rules or the hub list is needed for the spine to survive.
- 'Tests still pass' reduces to python3 -m json.tool on the new arm file plus a clean python3 ad/build_ad.py --offline; exploration found no test files and no CI workflow beyond .github/ISSUE_TEMPLATE/*.yml.

## Left to the builder
- Exact wording of lc_tau / lc_loss labels, scale/state/context values, and the note text on edges, provided they follow ARM_SPEC.md and ad/arms/tau.json.
- Per-evidence field values (design, perturbation, system, readout, agrees, summary, source_text) and the exact sentence chosen as quote within the verified abstract/title window (≥20 chars after norm(), trailing period stripped).
- Final edge id strings and key ordering inside the new arm JSON, as long as the file parses and matches existing arm style.
- Whether the unused lc_ev2 record is kept in the arm file or removed entirely, and how the lc_ne gap is phrased in the note/report.
- How the discrepancy about the am_syn_act note is reported (e.g. in the summary to the approver), as long as amyloid.json is not modified.
- Whether to leave the new arm's quotes as fetched (online) versus re-running --offline to confirm the cache is sufficient — the declared check is the offline run, which must pass.
