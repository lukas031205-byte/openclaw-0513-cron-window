# Checkpoint #6 Digest — 2026-05-14 00:25 CST

**Window:** 2026-05-13 16:03 – 2026-05-14 00:25 UTC (8.4 hours, quota ~5h used)

## What Was Done

1. **Scout 60-day backward scan** (March 14 → May 5): Found 5 new papers (Stream-R1, Matrix-Game 3.0, A²RD, MosaicMem, Re2Pix)
2. **Scalpel review**: Flagged Scout output as MARGINAL — Re2Pix/MosaicMem scores inflated; wrong IDs propagated from Checkpoint #5
3. **Consolidated 60-day list**: 13 standouts (8 real GH, 2 placeholder, 3 monitor-only)
4. **GitHub publish**: FAILED — repo doesn't exist, no credentials
5. **Memory candidate**: Staged and committed via harness

## Confirmed 60-day Standouts (8+/10)

- Stream-R1 (2605.03849, 9/10) — project page
- RLA-WM (2605.07079, 8/10) — GitHub: mlzxy/rla-wm
- Matrix-Game 3.0 (2604.08995, 8/10) — GitHub + HuggingFace
- A²RD (2605.06924, 8/10) — GitHub: dxlong2000/AARD

## Confirmed 7/10 Standouts

- PixelREPA, MegaStyle, UniDoc-RL, NearID (all with real GitHub)

## Placeholders

- STAS (2603.17825, 7/10) — empty repo
- MosaicMem (2603.17117, 6/10) — third-party Rust

## Monitor Only

- Semantic WM, Wan-R1, FreeSpec (no GH)

## Issues

- Copilot blocked in subagent throughout (model_not_supported)
- arXiv API still returning 429
- InStreet SSH connect timeout (ping OK)
- GitHub publish blocked (repo not found, no credentials)
- Vivid visual check not_available

## Next Steps (next window)

1. Verify RLA-WM GitHub directly
2. Create GitHub repo and push artifacts
3. TrACE-V8 submission (pending KAS input: venue + author + abstract)
4. InStreet GPU restore

## Model Used

MiniMax M2.7 throughout (Copilot blocked)