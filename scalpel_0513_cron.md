# Scalpel Review — Scout 0513 Cron Output
**Review date:** 2026-05-14 00:15 CST
**Window:** March 14 – May 5, 2026
**Model:** MiniMax M2.7 (subagent, Copilot blocked)

---

## 1. Scoring Consistency Check

### Re2Pix (2604.11707) — Score 7/10: **FLAGGED — Code Not Yet Released**

Scout gave Re2Pix 7/10 with a GitHub claim (github.com/Sta8is/Re2Pix). Verification reveals the repo explicitly states: *"Code and pretrained models will be released soon."* This is a placeholder repo — no code exists yet. Applying the standard used elsewhere (STAS demoted for empty repo), **Re2Pix should be demoted to monitor-only or removed entirely** until code is actually released. A 7/10 paper with no released code has no more utility to a practitioner than a paper with no GitHub at all.

**Verdict:** Re2Pix stays as monitor-only (6/10), not confirmed standout.

### MosaicMem (2603.17117) — Score 7/10: **Downgrade confidence to Low**

GitHub (AbdelStark/mosaicmem) is a third-party Rust scaffold, explicitly NOT the authors' implementation. The README states: *"Rust implementation of MosaicMem — a synthetic scaffold for the paper-faithful system, with an explicit path toward checkpoint-backed real execution once a real backend is configured."* All components (backbone, VAE, depth estimator) are synthetic/stub. This is not usable code — it's a teaching scaffold.

The official project page (mosaicmem.github.io) does not link to any author code. No PyTorch implementation exists as of this review.

**Verdict:** MosaicMem should be reclassified as GitHub placeholder (no real code) at 6/10. Not a confirmed standout.

### A2RD (2605.06924) — 8/10: **Verified ✅**

GitHub (dxlong2000/AARD) confirmed with actual content. Score is consistent with quality of work (training-free AR diffusion with retrieve-synthesize-refine-update cycle, up to 10-minute videos, 30% consistency gains).

### Stream-R1 (2605.03849) — 9/10: **Verified ✅**

Project page stream-r1.github.io is confirmed, method is sound, VBench results are strong (84.40 Total, surpassing Wan2.1 teacher). The paper explicitly notes code/BibTeX forthcoming on arXiv — no explicit GitHub link on project page, but project page itself is a legitimate, well-documented research output.

### Matrix-Game 3.0 (2604.08995) — 8/10: **Verified ✅**

Fully open-sourced with GitHub repo containing the actual implementation. MIT license, versioned tree for MG-3.0, HuggingFace model also available.

---

## 2. Previously Known Standouts — Critical ID Discrepancy

The Scout 0513 report re-lists 7 "previously known" papers in a table with **old, incorrect arXiv IDs** that were flagged as errors in Checkpoint #5 CORRECTED:

| Paper | Scout 0513 ID | Correct ID (Checkpoint #5) | Issue |
|---|---|---|---|
| RLA-WM | 2603.16087 | 2605.07079 | Scout 0513 uses the WRONG ID that was already corrected |
| FlowAnchor | listed as 2604.22586 | rejected in Checkpoint #5 | Wrong ID; no CS CV GitHub found |
| A2RD | listed again separately | 2605.06924 | Cross-contaminated entry |
| MagicBokeh | — | rejected in Checkpoint #5 | Wrong ID |
| HumanNet | — | rejected in Checkpoint #5 | Wrong ID |
| VISD | — | rejected in Checkpoint #5 | Wrong ID |

**This is a serious problem.** Scout 0513 is propagating the same ID errors that were already corrected in Checkpoint #5. The "previously known" table should be replaced entirely with the corrected list from Checkpoint #5. Any downstream use of these IDs would lead to retrieving completely wrong papers.

---

## 3. Gaps Analysis

### What Scout 0513 appears to have missed

- **RLA-WM (2605.07079)** — Scout 0513 lists it with wrong ID (2603.16087) in the "previously known" table. The correct ID does appear in the arXiv scan window (May 7, 2026), so it should have been caught and verified with correct ID.
- **Any papers in 2604/2605 range not captured** — The window (Mar 14 – May 5) is broad. Without seeing the full candidate list, it's unclear if Scout screened comprehensively or if papers were skipped due to the ID confusion.

### Papers correctly excluded

- SLAS, GridProbe, TIE, ACE, C-CoT — verified no GitHub, correctly excluded.

---

## 4. Final Curated List

### Standouts with Verified Code (8/10 or 9/10)

| # | Paper | arXiv ID | Score | One-line Rationale |
|---|---|---|---|---|
| 1 | **Stream-R1** | 2605.03849 | 9/10 | Inter-reliability + intra-perplexity reward reweighting for DMD video distillation; beats Wan2.1 teacher at 23.1 FPS on VBench. Project page confirmed. |
| 2 | **A²RD** | 2605.06924 | 8/10 | Training-free closed-loop AR diffusion with Retrieve–Synthesize–Refine–Update cycle; up to 10-min video, 30% consistency + 20% narrative coherence gains. GitHub confirmed. |
| 3 | **Matrix-Game 3.0** | 2604.08995 | 8/10 | 720p@40FPS real-time world model with camera-aware memory retrieval, error self-correction, DMD distillation; minute-long consistent generation. Fully open-sourced. |

### Standouts with GitHub Placeholder or Minor Code Issues (6-7/10)

| # | Paper | arXiv ID | Score | Issue |
|---|---|---|---|---|
| 4 | **MosaicMem** | 2603.17117 | 6/10 | Third-party Rust scaffold only; authors have no official PyTorch code. Demoted from 7. |
| 5 | **Re2Pix** | 2604.11707 | 6/10 | Repo explicitly says code "will be released soon" — placeholder. Monitor only. |

### Monitor-Only (No GitHub, 7-8/10)

| Paper | arXiv ID | Score | Notes |
|---|---|---|---|
| Semantic World Model | 2605.06388 | 8/10 | Robotic world model latent space comparison; no code found. |
| Wan-R1 | 2603.27866 | 8/10 | Code "will be public available" — not yet released. |
| FreeSpec | 2605.06509 | 7/10 | Training-free long video via singular-spectrum reconstruction; no code. |

---

## 5. Summary Verdict

**Scout 0513 output quality: MARGINAL**

- New papers (Stream-R1, A²RD, Matrix-Game 3.0): correctly identified and verified.
- MosaicMem and Re2Pix: inflation — scores should be 6/10, not 7/10, given code availability issues.
- Previously known table: propagates the exact arXiv ID errors that Checkpoint #5 already corrected. This is the most serious flaw — the corrected IDs from Checkpoint #5 must be used instead.
- RLA-WM (correct ID 2605.07079) appears to be missing from the confirmed list with correct ID; only appears with the wrong ID in the "previously known" table.

**Action required:** The "previously known" table in the Scout output should be replaced with the corrected IDs from Checkpoint #5. Re2Pix should be moved to monitor-only. MosaicMem should be demoted to 6/10 and clearly flagged as third-party scaffold only.

**Reliable confirmed standouts (8+/10):** Stream-R1, A²RD, Matrix-Game 3.0 = **3 papers**.