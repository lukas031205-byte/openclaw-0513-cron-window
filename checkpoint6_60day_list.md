# 60-Day Standout List — Checkpoint #6 (2026-05-14 00:20 CST)

**Scope:** Feb 27 – May 13, 2026 cs.CV
**Source:** Checkpoint #5 CORRECTED + Scout 0513 + Scalpel 0513 review
**Model:** MiniMax M2.7 (Copilot blocked in subagent)

---

## ✅ Confirmed Standouts with Real Code (8/10 or 9/10)

| # | Paper | arXiv ID | Score | GitHub/Project | Notes |
|---|---|---|---|---|---|
| 1 | **Stream-R1** | 2605.03849 | 9/10 | Project page (stream-r1.github.io) | DMD inter-reliability + intra-perplexity reward reweighting; beats Wan2.1 teacher at 23.1 FPS on VBench |
| 2 | **RLA-WM** | 2605.07079 | 8/10 | GitHub: mlzxy/rla-wm | Residual Latent Action world model; flow matching; outperforms feature-based and video-diffusion WMs |
| 3 | **Matrix-Game 3.0** | 2604.08995 | 8/10 | GitHub: SkyworkAI/Matrix-Game + HuggingFace | 720p@40FPS real-time world model; 5B DiT; minute-long consistent generation; MIT license |
| 4 | **A²RD** | 2605.06924 | 8/10 | GitHub: dxlong2000/AARD + project page | Training-free closed-loop AR diffusion; Retrieve–Synthesize–Refine–Update; up to 10-min video; 30% consistency + 20% narrative coherence gains |
| 5 | **PixelREPA** | 2603.14366 | 7/10 | GitHub: kaist-cvml/PixelREPA (30⭐ MIT) | REPA in pixel DiT; FID 3.66→3.17 |
| 6 | **MegaStyle** | 2604.08364 | 7/10 | GitHub: Tencent/MegaStyle (101⭐) | FLUX style transfer; 1.4M dataset |
| 7 | **UniDoc-RL** | 2604.14967 | 7/10 | GitHub: deepglint/UniDoc-RL | PKU + DeepGlint; RL + LVLM + RAG for doc understanding |
| 8 | **NearID** | 2604.01973 | 7/10 | GitHub: Gorluxor/NearID (5⭐ Apache-2.0) | KAUST identity separation; SSR 30.7%→99.2% |

---

## ⚠️ GitHub Placeholder (Code Pending / Third-party)

| Paper | arXiv ID | Score | Issue |
|---|---|---|---|
| **STAS** | 2603.17825 | 7/10 | Official repo exists but empty ("Coming soon"). Training-free DiT activation steering. Project page confirmed but no code. |
| **MosaicMem** | 2603.17117 | 6/10 | Third-party Rust scaffold only (AbdelStark/mosaicmem); authors have no official PyTorch code. |

---

## ❌ Monitor Only (7-8/10, No GitHub)

| Paper | arXiv ID | Score | Notes |
|---|---|---|---|
| Semantic World Model | 2605.06388 | 8/10 | Robotic world model latent space comparison; no code found |
| Wan-R1 | 2603.27866 | 8/10 | Verifiable RL for video reasoning; code "will be public available" |
| FreeSpec | 2605.06509 | 7/10 | Training-free long video via singular-spectrum reconstruction; no code |

---

## Rejected (Verified No GitHub or Wrong ID)

- SLAS (2605.10937) — no GitHub
- GridProbe (2605.10762) — no GitHub
- TIE (2605.10543) — no GitHub
- ACE (2605.10676) — found unrelated ACE-Hallucinations repo
- C-CoT (2605.10744) — no GitHub
- FlowAnchor, MagicBokeh, HumanNet, VISD — rejected in Checkpoint #5 (wrong arXiv IDs or topic mismatch)
- Re2Pix (2604.11707) — placeholder repo; code "will be released soon"

---

## Summary

| Category | Count |
|---|---|
| Confirmed standouts (8+/10, real code) | 4 |
| Confirmed standouts (7/10, real code) | 4 |
| GitHub placeholder / third-party | 2 |
| Monitor only (no GH, 7-8/10) | 3 |
| **Total 60-day window** | **~13 papers** |

**Key additions this window (Checkpoint #6):** Matrix-Game 3.0, A²RD, Stream-R1 (confirmed).

**Next steps:** GitHub publish → memory candidate → Synapse retrospective.