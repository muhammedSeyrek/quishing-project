# Quishing Adversarial Robustness — Paper Summary Note

## Working Title
**"On the Adversarial Fragility of Quishing Detection Models: A Cross-Dataset Evaluation and Defense Analysis"**

## Target Venues
- **Primary:** Computers & Security (Elsevier)
- **Alternative:** IEEE Access, Expert Systems with Applications

## Core Thesis
Quishing detection models reported in recent literature (Trad & Chehab 2025, CIC-Trap4Phish 2026) achieve high clean accuracy (>0.90 AUC) but are catastrophically vulnerable to standard adversarial perturbations. Higher clean accuracy correlates with greater adversarial fragility. Adversarial training mitigates this with minimal clean-accuracy cost.

## Key Findings

### Finding 1 — CNN models collapse under FGSM
- Trad dataset: accuracy 0.8128 → 0.1872 (ε=0.10)
- PhiUSIIL real URLs: accuracy 0.9852 → 0.0148 (ε=0.10)
- PGD provides no additional effectiveness over single-step FGSM

### Finding 2 — The "better model, worse under attack" paradox
- Cross-dataset crossover at ε=0.05
- Higher clean accuracy (PhiUSIIL 0.9852 vs Trad 0.8128) yields sharper decision boundaries → more fragile
- Saturation floor 10x lower in PhiUSIIL (0.0148 vs 0.1872)

### Finding 3 — Model family matters
- XGBoost (tree-based) resists gradient-based attacks (ZOO fails completely)
- XGBoost partially resists decision-based attacks (HopSkipJump: 0.85 → 0.53)
- CNN (neural) collapses under gradient-based attacks
- Implication: ensemble of tree + neural may offer natural defense

### Finding 4 — Adversarial training works
- 96-point robustness gain at training ε (0.0148 → 0.9755)
- No clean accuracy loss (0.9852 → 0.9903, slightly higher)
- Generalizes beyond training ε: 0.8717 at ε=0.20 (2x training)
- Breaks at ε=0.30 (3x training): 0.4635 — honest limitation

## Figures Available (in results/)
1. fig1_fgsm_cnn.png — Trad CNN FGSM robustness curve
2. fig2_fgsm_vs_pgd.png — FGSM vs PGD equivalence
3. fig3_clean_vs_adversarial.png — Visual imperceptibility of attacks
4. fig4_fgsm_real_cnn.png — PhiUSIIL CNN FGSM robustness
5. fig5_cross_dataset_comparison.png — **FLAGSHIP**: cross-dataset crossover
6. fig6_adversarial_defense.png — **CLOSING**: 96-point defense gain

## Datasets
- **Trad & Chehab 2025 Quishing Dataset**: 9987 QR codes (69x69), from PhishStorm URLs
- **PhiUSIIL Phishing URL Dataset 2024**: 235K real URLs, sampled 9784 (4892/class)

## Models Trained
- `xgb_baseline.json` — Trad dataset
- `cnn_baseline.pth` — Trad dataset
- `xgb_real.json` — PhiUSIIL
- `cnn_real.pth` — PhiUSIIL
- `cnn_adv_trained.pth` — Adversarial training on PhiUSIIL

## Key References
- **Baseline**: Trad & Chehab (2025), arXiv:2505.03451
- **Dataset**: CIC-Trap4Phish (Nejati et al. 2026); PhiUSIIL (UCI 2024)
- **Attacks**: Goodfellow et al. 2014 (FGSM); Madry et al. 2017 (PGD, adversarial training)
- **User study motivation**: Kowalewski et al., USENIX Security 2025
- **URL adversarial**: Bahnsen et al. 2018; AlEroud & Karabatis 2020

## Paper Structure (draft outline)
1. **Introduction** — Quishing rise, detection advances, hidden vulnerability
2. **Related Work** — Quishing detection, adversarial ML, gap
3. **Threat Model** — Attacker capabilities, realistic scenarios
4. **Methodology** — Datasets, models, attacks, metrics
5. **Results: Visual Adversarial Attacks** — FGSM, PGD, HopSkipJump, ZOO
6. **Results: Cross-Dataset Robustness** — Crossover analysis
7. **Results: Adversarial Defense** — Training approach, evaluation
8. **Discussion** — Implications for practitioners, model selection guidance
9. **Limitations & Future Work** — No URL-modality attacks yet, larger ε untested
10. **Conclusion**

## Honest Limitations to Acknowledge
- URL-modality adversarial attacks not explored (future work)
- Adversarial training only tested with fixed ε=0.1 during training
- ZOO-XGBoost compatibility issue in ART (not a true negative result)
- Single attack per modality; broader attack library would strengthen claims

## Next Session: Writing Plan
1. Draft abstract (150-250 words)
2. Expand Introduction using APWG stats + finding teasers
3. Related Work paragraph per reference cluster
4. Methodology: datasets → models → attacks → evaluation protocol
5. Results: figure-driven narrative, one subsection per finding
