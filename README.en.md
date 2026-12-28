# ClueWeaver Studio — browser-verified

[Download verified ZIP](ClueWeaverStudio-v0.1.0-dev.zip) · [SHA-256 sidecar](ClueWeaverStudio-v0.1.0-dev.zip.sha256)

[日本語](README.md) · [MIT](LICENSE)

**Keep the intended pixel art intact and disclose the fewest permitted cells needed to remove alternate solutions.** A local authoring, proof and export studio for black-and-white nonograms. When ordinary row and column clues admit multiple answers, select minimal extra given filled/empty cells from an author-specified set. Exact within the allowed finite set and budget: minimize added cells, then declared disclosure cost, then row-major lexical order. The given-bearing variant is explicitly distinguished from ordinary clues-only nonograms.

**Verified deliverable.** [Official real Chromium acceptance passed](https://github.com/Masanori-Spec/clue-weaver-studio/actions/runs/52303985842) ([job](https://github.com/Masanori-Spec/clue-weaver-studio/actions/runs/52303985842/job/161757590955), commit dd363b25ea57fd8aae12756a130da787f4ceee63). Chromium 151.0.7922.34 passed 11 acceptance blocks, 56 viewport/language/route checks and 14 accessible-name views, actual IndexedDB recovery/conflict, actual SVG consumer and independent packet verification, zero external attempts/sends/page errors. The initial standalone SVG screenshot timeout was resolved while retaining the standalone DOM assertions and additionally capturing the verified SVG in ordinary HTML. Screenshot images were not manually inspected; physical devices, other browsers and manual screen readers remain unverified.

The distribution remains the exact successful archive (filename and embedded version still v0.1.0-dev), unchanged: 98,799 bytes, SHA-256 318f02b3eff584b6cfd23e3fb1c06c730b6508153822f1a5d19f6fa2262990e0, 57 manifest entries. Embedded preview-era documentation/evidence is preserved as historical; the actual CI pass is documented here and in the linked run. No archive rename, rebuild or distinct version is claimed.

## Run locally

Python 3.10+ and browser, Node 20+ for tests. No runtime dependencies, account, API, external assets or services.

    python3 tools/serve.py

Open http://127.0.0.1:8769/. Local HTTP; file:// unsupported. Japanese default, English switch. Storage belongs to browser profile/origin.

## Complete synthetic 5×5 X-picture workflow

1. Overview → acknowledge replacement → load blocked demo. Ordinary row and column clues admit alternate answers. The initial three-additional-cell budget cannot prove uniqueness.
2. Pin the baseline. Art & disclosure: choose artwork toggle, allow candidate (cost 0–100), mandatory given, or protect from disclosure (all other cells). Original manually authored binary rows can be replaced with a new 2–12-wide/high board; explicit replacement resets policy. Arrow keys navigate cells. At most 12 optional candidates.
3. Leave original art and eligible cells unchanged. Set max added count to five (max cost 20). Minimum plan enumerates 1,001 permitted subsets; optimum four corners R1C1/R1C5/R5C1/R5C5, cost15. No ≤3 additional solution. Concrete alternatives certify why earlier choices fail. Independently check uniqueness of the four-given puzzle. Confirm and apply.
4. Play test shows applied givens and clues only. Unknown → filled → empty → unknown. Complete board is judged against clues and givens, not revealing source-art correctness during partial play. Request one forced-cell line deduction from the current marks; contradiction or cap changes nothing. The X example completes its 21 unknown cells by line propagation; neither human difficulty nor quality is guaranteed.
5. Review current art/disclosure, proof scope and puzzle/answer separation with three notes. Applying the plan alone does not permit a reviewed export. Edits change binding hashes; restore exact old world and matching prior reviews can rebind.
6. Download **puzzle SVG and puzzle JSON** containing only ordinary clues and explicit givens. A filled given is a dark inner square; an empty given is a cross. Unknown cells remain blank. **Answer SVG and proof/diagnostic/backup JSON contain the intended answer and are private author files, not for players.** Clues necessarily constrain the answer; this is not encryption or anti-cheat protection. Vector digits are drawn using rectangles, no font dependency.
7. Baseline comparison separates artwork, reveal policy, clue and budget changes. Settings provides verified backup, explicit restore and previous snapshot recovery; audit shows saved operations and world hash changes.

## Engineering and proof

- Derive numbered black runs from each intended art row and column (empty clue is rendered as 0). Exhaustively enumerate line masks, propagate bits agreed by all fitting patterns. When not decided, branch on a minimum-domain row or column and look for a concrete answer differing from the intended art. The intended art is always one answer. Uniqueness requires exhausting alternatives; cap is INCONCLUSIVE.
- Sort all eligible subsets by number of optional given cells, cumulative explicit cost, then sorted row-major indices. A known alternate answer remains valid unless at least one revealed cell differs from intended art. Use these exact alternate difference sets to rule out earlier subsets without re-solving each. Verify remaining candidates; first proved unique is exact optimum within the declared set/budget. Exhaustion without a feasible candidate is NO_FEASIBLE; cap is INCONCLUSIVE.
- Independent Python uses independent row pattern enumeration and column prefix search (not JS line propagation) to verify selected uniqueness; checks actual alternatives, their difference sets, all earlier-run subset eliminations, and cost. An independent resource cap means unverified, never silently passed. JS fully rederives packet byte content; Python checks mathematical lower proof and public geometry, not identical JS-specific work counters or order of finding witnesses.
- Applied plan retains full world, receipt, hash and note. Three review bindings use current declared model, applied optimum and public puzzle. Baseline stores one full original world; audit records operation and before/after hashes, not every historical world. SHA integrity is not authorship, signature, confidentiality or factual validation.
- Standalone puzzle JSON fields are only format/width/height/rows/cols/givens. Public SVG is fixed title plus integer rectangles (bitmap-like vector digits, marks and grid); Python independently reconstructs exact serialization, forbidding added comments, metadata or answer geometry. Private packet includes art, proof and separate answer. No runtime image/font fetch.
- IndexedDB current and previous snapshots saved in one readwrite transaction, with SHA integrity and optimistic prior-hash conflict. An unsaved competing tab cannot overwrite a later write; download unsaved backup and reload. Memory fallback if storage fails. Local data can disappear with profile/quota/data clearing.

## Verified evidence (independent, native SVG and Chromium)

- Node: 16 tests; all 512 possible 3×3 intended pictures classified by independent ordinary clue-bucket brute force, ten complete small-board subset enumerations, bounded proof, stale review, backup conflict, output separation and coherent answer substitution refused; seven bilingual virtual-DOM views with labels in blocked/proposed/reviewed states.
- Independent Python: 54 synthetic packets (49 optimal, 5 infeasible; 37 diagnostic, 17 reviewed), 7,740 permitted subsets, 117 counterexample witnesses, selected uniqueness and all earlier-subset eliminations checked, exact public SVG/JSON geometry and review binding. Coherent answer-output hash rewrite refused. Fixed timestamp examples are byte-identical across two regenerations.
- Six-by-six synthetic diagonal: 4,096 available subsets, optimum five cells [0,7,14,21,28] cost0, 32 solver checks/763 witness skips/31 witnesses, independent prefix-search parity. Node observed 42ms search and 29ms packet, 6,332 bytes; timing varies by board/device.
- Actual Inkscape 1.4: three original synthetic fixtures (X figure, empty-white given, two-digit clue 12), six puzzle/answer SVGs rendered to PNG. All 153,488 RGBA pixels matched independently drawn Pillow references, see native evidence (ZIP: ClueWeaverStudio/docs/evidence/native-render.json). No universal cross-renderer guarantee.
- Local HTTP: 17 exact files and strict CSP/referrer/DNS/content-type. Actual Chromium passed all eleven blocks: strict CSP and bilingual switch; art editing/candidate cap; checked four-cell optimum and explicit apply; contradiction/21 line deductions; three reviews, actual puzzle/answer SVG/JSON and independent verification; actual consumer (161 puzzle rects, 166 answer rects, width182); stale rebind; actual IndexedDB restoration/conflict; 56 viewport checks (320/390/768/1440×7×2; root overflow visible and content widths exact); 14 accessible-name views; independent downloaded browser proof on 4096 subsets. Browser measured 18ms search/11ms packet, 6,332 bytes on this fixture, not a speed guarantee. Zero external attempts, sends or page errors.

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/reviewed-packet.json
    python3 tools/check_http.py

Optional native raster recheck with already-installed Inkscape and Pillow:

    python3 tools/native_render.py

Actual browser with preinstalled official binary:

    CLUEWEAVER_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/clueweaver-browser

[Prepared standard free official CI](.github/workflows/browser-ci.yml): public repositories only, Ubuntu 24.04 hosted runner, contents:read, 20-minute timeout, no cache/artifact upload/paid runner. Exact development ZIP SHA, complete manifest and outer/embedded workflow checked before tests. Actual browser acceptance passed in the linked run.

## Scope

Original non-personal/nonconfidential synthetic black-and-white art only. No external/copyrighted assets included. Width and height 2–12, 12 optional eligible cells, at most 4096 subsets, cost per optional cell 0–100, cost limit 1200, JS 50,000 nodes and 5,000,000 deterministic operation counter, audit3000, backup4MiB, packet8MiB. A mandatory given is visible and excluded from optimization cost/count. No colored grid, image import, arbitrary SVG editing, universal puzzle format compatibility, human difficulty guarantee, real physical print sizing, solving competition assistance, or real-customer validation. If infeasible the author can reconsider permitted disclosures. No promise of universal optimum outside the finite offered candidates, human aesthetic quality, business demand or invention novelty. Hash is consistency, not encryption or identity.

Primary materials and distinctions (ZIP: ClueWeaverStudio/docs/PRIMARY-SOURCES.md) · Architecture (ZIP: ClueWeaverStudio/docs/ARCHITECTURE.md) · Browser acceptance methodology (ZIP: ClueWeaverStudio/docs/CI-BROWSER-GATE.md) · Puzzle SVG (ZIP: ClueWeaverStudio/examples/puzzle.svg) · Puzzle JSON (ZIP: ClueWeaverStudio/examples/puzzle.json) · Private author proof (answer included) (ZIP: ClueWeaverStudio/examples/reviewed-packet.json)
