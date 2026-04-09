# Detecting Quishing Attacks with Machine Learning: Adversarial Robustness Analysis

A comprehensive empirical study on the adversarial fragility of quishing detection models and defense mechanisms through adversarial training.

## Overview

This project investigates the robustness of machine learning models for detecting quishing attacks (QR code-based phishing). While recent detection models achieve high accuracy on clean data, we demonstrate that they are catastrophically vulnerable to standard adversarial perturbations. Our findings reveal a critical paradox: models with higher clean accuracy are more fragile under attack, with vulnerabilities that can be mitigated through adversarial training.

## Key Findings

1. **CNN models collapse under FGSM attacks**: Clean accuracy drops from >0.98 to near 0.01 with small perturbations (ε=0.10)
2. **The "better model, worse under attack" paradox**: Higher clean accuracy correlates with sharper decision boundaries and greater vulnerability
3. **Model family matters**: Tree-based models (XGBoost) show inherent resilience to gradient-based attacks, while neural networks do not
4. **Adversarial training is effective**: Achieves 96-point robustness gain with no clean accuracy loss

## Repository Structure

```
├── dataset/
│   ├── synthetic_urls.csv
│   └── real_urls/
│       └── PhiUSIIL_Phishing_URL_Dataset.csv
├── models/
│   ├── cnn_baseline.pth
│   ├── cnn_real.pth
│   ├── cnn_adv_trained.pth
│   ├── xgb_baseline.json
│   ├── xgb_real.json
│   └── xgb_url.json
├── notebooks/
│   └── 01_baseline_replication.ipynb
├── results/
│   └── master_results.csv
└── README.md
```

## Datasets

- **Trad & Chehab (2025) Quishing Dataset**: 9,987 QR codes (69×69 pixels) generated from PhishStorm URLs
- **PhiUSIIL Phishing URL Dataset (2024)**: 235K real phishing URLs; sampled 9,784 for this study

## Models

Four trained models are provided:

| Model | Dataset | Type | Clean Accuracy |
|-------|---------|------|---|
| `cnn_baseline.pth` | Trad | CNN | 0.8128 |
| `cnn_real.pth` | PhiUSIIL | CNN | 0.9852 |
| `cnn_adv_trained.pth` | PhiUSIIL | CNN (Adversarially Trained) | 0.9903 |
| `xgb_baseline.json` | Trad | XGBoost | 0.78 |
| `xgb_real.json` | PhiUSIIL | XGBoost | 0.85 |

## Attack Methods

This study evaluates the following adversarial attacks:

- **FGSM** (Fast Gradient Sign Method): Single-step gradient-based attack
- **PGD** (Projected Gradient Descent): Iterative gradient-based attack
- **HopSkipJump**: Decision-based attack (black-box)
- **ZOO** (Zeroth Order Optimization): Query-efficient attack

## Requirements

- Python 3.8+
- PyTorch
- XGBoost
- NumPy, Pandas, Matplotlib
- ART (Adversarial Robustness Toolbox)

## Usage

### Loading a Model

```python
import torch
from models import CNNQuishingDetector

# Load CNN model
model = torch.load('models/cnn_real.pth')
model.eval()

# Load XGBoost model
import json
import xgboost as xgb
with open('models/xgb_real.json', 'r') as f:
    xgb_model = xgb.Booster(model_file='models/xgb_real.json')
```

### Evaluating Robustness

See `notebooks/01_baseline_replication.ipynb` for complete examples of:
- Baseline model evaluation
- Adversarial attack generation and evaluation
- Cross-dataset comparison
- Adversarial training procedures

## Citation

If you use this work in your research, please cite:

```bibtex
@article{seyrek2025quishing,
  title={On the Adversarial Fragility of Quishing Detection Models: A Cross-Dataset Evaluation and Defense Analysis},
  author={Seyrek, [Your Name]},
  journal={Computers \& Security},
  year={2025},
  note={Under Review}
}
```

Additionally, please cite the baseline work and datasets:

```bibtex
@article{trad2025quishing,
  title={Quishing Attack Detection},
  author={Trad, Fouad and Chehab, Ali},
  journal={arXiv preprint arXiv:2505.03451},
  year={2025}
}

@misc{nejati2026cic,
  title={CIC-Trap4Phish Dataset},
  author={Nejati, Peyman and others},
  year={2026}
}

@misc{phiusiil2024,
  title={PhiUSIIL Phishing URL Dataset},
  author={UCI Machine Learning Repository},
  year={2024}
}
```

## License

This project is provided under the MIT License. See LICENSE file for details.

## References

- Goodfellow, I. J., Shlens, J., & Szegedy, C. (2014). Explaining and Harnessing Adversarial Examples. *ICLR*
- Madry, A., Makelov, A., Schmidt, L., Tsipras, D., & Vladu, A. (2017). Towards Deep Learning Models Resistant to Adversarial Attacks. *ICLR*
- Trad, F., & Chehab, A. (2025). Quishing Attack Detection. arXiv:2505.03451
- Kowalewski, J., et al. (2025). User Studies on Phishing. *USENIX Security*

## Contact

For questions or issues, please open an issue on GitHub or contact the repository maintainer.

---

**Last Updated**: April 2026
