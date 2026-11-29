+++
title = "+History OD"
proofreader = [ "Gemini 4 Hydrogen",]
+++
Source: [sanatana hyperlinked](https://sanatana.in/dharmashastra/Volumes) ,  
Source: [TW](https://archive.org/details/kANe_history_of_dharmashAstra-s/)  
other copies [all](https://archive.org/search?query=kAne+dharmasastra)

<details><summary>LLM proofreading state</summary>

- **Model / updated:** Gemini 4 Hydrogen (coordinator) + Gemini Flash (400 dpi audit waves), 2026-11-29 (in progress)
- **Active goal:** Complete 400 dpi bottom-cropped footnote audits across remaining uncovered chapters/gaps (`v5p2`, `v5p1`, `v1p2`, `v2p1`, `v2p2`), maintain `0` `strict_markers=True` failures corpus-wide (`v1p1`–`v5p2`), and retain the final `400dpi coverage and gaps` summary.
- **Workstreams & queue:**
  1. `v1p1` (0/66), `v3` (0), `v4` (0/27, `v4.pdf` missing pp. 542–543 & pp. 656–657), `v5p1` (0/20; Batch 7 finishing) — all `strict_markers=True` clean.
  2. `v5p2` (1/29 failing: `21_Individual_shAntis.md` inside finishing Batch 1; Batches 2–8 done `ok: True`).
  3. `v1p2` (0/62 strict failing, 269 pre-rendered crops): Wave 3 (`v1p2_1`..`v1p2_5`, offset `idx1 = P - 530`) actively running after spot-check found Devanagari OCR errors (`078`, `079`, `113`).
  4. `v2p1` (excl. `07_Upanayana.md`, 384 pre-rendered crops): Wave 4 (`v2p1_1`..`v2p1_6`, offset `idx1 = P + 55`) launched after spot-check found verb misread in `06_samskAras.md` `[^439]`.
  5. `v2p2` (excl. `30`, `33`, `36/Appendix`; 321 crops pre-rendered in `scratch/fn_400dpi/v2p2/`): queued next (offsets `<=1008` `-697`, `1089..1132` `-695`, `1191..1248` `-693`, `>=1249` `-691`; subject to Gemini quota `>30%`).

</details>

<details><summary>400dpi coverage and gaps</summary>

- **v1p1 (859 fns):** Bottom-cropped 400 dpi audit ran in `3b412c11` (Nov 6–7), but part of `gap_01, 03, 05, 06, 07, 08` (64 files / 666 fns across v1p1–v2p2) stopped unfinished; 14 files fail `strict_markers=True`.
- **v1p2 (712 fns):** Wave 1 + `v1_rem` at 400 dpi; `gap_*` partial stop; 17 footnote files had no `[^` line diffs in Nov 6–7 audit commits; 2 files (`093`, `101`) fail `strict_markers=True` (ASCII trees).
- **v2p1 (1,709 fns) & v2p2 (1,124 defs / 1,129 refs):** 0 strict failures; `07_Upanayana.md`, `30_darshapUrNamAsa.md`, `33_agniShToma.md` re-verified at 400 dpi on Nov 28; remainder had Waves 1–2 / `v2_rem` + partial `gap_*` stop.
- **v3 (1,984 fns):** Full-page 400 dpi proofread (`5682f72f`, Nov 6; 0 `[[??]]`); no separate bottom-cropped footnote pass; 6 files fail `strict_markers=True` (`Additions_and_Corrections.md`, `Table_of_Cases_Cited.md`, `12_Bhukti.md`, `27_dAyabhAga.md`, `34_Kalivarjya.md`, `Appendix.md`).
- **v4 (1,760 fns):** Full-page 400 dpi proofread (`6d41bba5`, Nov 7–8; no separate bottom-cropped footnote pass); pp. 542–543 (`[^1216]`–`[^1222]`) and pp. 656–657 (`[^1491]`–`[^1496]`) absent from `v4.pdf` scan; 1 `...[[??]]` (`03_prayashchitta.md` `[^139]`); 13 files fail `strict_markers=True`.
- **v5p1 (1,186 fns):** `18_Calendar_and_related_topics.md` (104 fns) bottom-cropped 400 dpi (Nov 28); remaining 17 chapters (1,082 fns, `b41e061ce7` Nov 7) unverified at bottom-cropped 400 dpi; 14 files fail `strict_markers=True`.
- **v5p2 (1,600 defs / 1,601 refs):** `24`, `34`, `35` (374 fns) bottom-cropped 400 dpi (Nov 28); remaining 16 chapters (1,226 fns, `b41e061ce7` Nov 7) unverified at bottom-cropped 400 dpi (known small-print Devanagari misreads & malformed markers); 19 files fail `strict_markers=True`.

</details>
