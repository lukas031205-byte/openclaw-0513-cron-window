# Nova Synthesis — 60-Day Research Narrative (Feb 27–May 13 2026)

## Research Themes (5)

**Theme A: Real-Time World Models as Infrastructure**
Matrix-Game 3.0 (8/10), RLA-WM (8/10), Semantic WM (monitor) — The field is converging on world models as predict-before-acting infrastructure. Matrix-Game 3.0 explicitly targets real-time operation, which is the real bottleneck. RLA-WM grounds it in robotics.

**Theme B: RL-Driven Spatiotemporal Generation**
Stream-R1 (9/10) leads, Wan-R1 (monitor) follows. The core insight: apply RL not to language or robotics but to video frame sequence quality. Intra-Perplexity spatiotemporal weight design treats video not as frames but as weight-optimized trajectories. Most technically sophisticated paper in the set.

**Theme C: Training-Free Intervention in Activation Space**
A²RD (8/10), FlowAnchor (8/10), STAS (8/10 but empty repo) — Three papers, one direction: don't fine-tune, steer. Mechanisms differ (gradient anchor vs. massive activation patterns vs. geometric interpolation) but philosophy is identical.

**Theme D: Latent Reward替代Pixel Reward**
LatSearch (8/10, post-scan) is the most important paper nearly missed. RGRP latent reward mechanism using frozen ViT (DINOv2) as reward backbone — directly addresses pixel-space RL inefficiency. Swappable interface makes it plug-and-play for any RL pipeline.

**Theme E: Perception as a Separate, Fusable Module**
PixelREPA (7/10), NearID (7/10), UniDoc-RL (7/10) — Treat perception as a module that can be aligned, separated, or fused independently from generation. Modularize perception, then optimize with RL or contrastive signals.

---

## Key Trends (What's Actually Working)

- **Training-free > fine-tuning** for steering/control tasks. Steering via activation arithmetic is cheap and generalizable.
- **Frozen ViT as reward backbone** is viable. LatSearch validates this cleanly.
- **Real-time world models** are the infrastructure gap. Matrix-Game 3.0 proves it's possible.
- **Spatiotemporal weight optimization** (Stream-R1) outperforms frame-by-frame generation.
- **Cross-modal latent alignment** (PixelREPA, A²RD) gets most benefit at fraction of the cost.

---

## Gaps & Opportunities

**Gap 1: RL+Vision for generative tasks is severely underexplored.**
Stream-R1 is the ONLY paper applying RL to video generation quality. Wide-open problem: how to define and optimize reward for visual aesthetic quality without human labels?

**Gap 2: Latent reward models lack benchmark infrastructure.**
LatSearch proves the mechanism works, but no standard benchmark exists. Meta-contribution waiting to happen.

**Gap 3: Real-time world models have no established evaluation protocol.**
How to measure "real-time"? Matrix-Game 3.0 claims it but metric isn't standardized.

**Gap 4: Training-free methods need stronger theoretical grounding.**
Activation steering works empirically but lacks principled theoretical analysis. This is both a gap and an opportunity.

---

## Strategic Recommendations for KAS PhD

1. **Latent reward models + frozen ViT** — cleanest RL+Vision architecture, wide open
2. **Real-time world models** — infrastructure play, whoever defines the benchmark wins
3. **RL for visual generation quality** — Stream-R1 opened this door, nobody following yet
4. **Training-free theoretical foundations** — currently empirical, needs theory
