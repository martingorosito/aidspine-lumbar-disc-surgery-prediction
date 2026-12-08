# Machine learning models for predicting disability and pain after lumbar disc herniation surgery

[![Paper](https://img.shields.io/badge/JAMA%20Netw%20Open-2024-blue)](https://doi.org/10.1001/jamanetworkopen.2023.55024)
[![Calculator](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-calculator-yellow)](https://huggingface.co/spaces/martingorosito/aidspine_hdsurgery_calculator)

Companion repository for the paper:

> Berg B, **Gorosito MA**, Fjeld O, Haugerud H, Storheim K, Solberg TK, Grotle M.
> **Machine Learning Models for Predicting Disability and Pain Following Lumbar Disc Herniation Surgery.**
> *JAMA Network Open*. 2024;7(2):e2355024. doi:[10.1001/jamanetworkopen.2023.55024](https://doi.org/10.1001/jamanetworkopen.2023.55024)
> (open access, CC-BY)

Part of the **AID-Spine** project (Oslo Metropolitan University, funded by the Research Council of Norway,
grant 324915).

## Online calculator

The final models are available as a web calculator:
**https://huggingface.co/spaces/martingorosito/aidspine_hdsurgery_calculator**

Researchers can request access from the authors, as described in the paper.

## At a glance

| | |
|:--|:--|
| **Question** | Can machine learning predict who will not benefit from lumbar disc herniation surgery? |
| **Data** | Norwegian Registry for Spine Surgery (NORspine), all public and private spine surgery hospitals in Norway, 2007–2021 |
| **Sample** | 22,707 surgical cases (21,161 patients) for the disability model |
| **Predictors** | 25 preoperative features: demographics, comorbidity, clinical characteristics, analgesic use, type of operation |
| **Outcomes (12 months)** | Treatment success, defined as at least **22 points** improvement in the Oswestry Disability Index, **2 points** in NRS back pain and **4 points** in NRS leg pain |
| **Algorithms compared** | Logistic regression, linear discriminant analysis, random forest, extra trees, gradient boosting, multilayer perceptron and XGBoost (selected) |
| **Validation** | Internal-external cross-validation across 5 clusters (4 health regions + private hospitals), pooled by random-effects meta-analysis |

## Results

Pooled performance of the XGBoost models when each region is held out in turn:

| Outcome | Non-success rate | C statistic (95% CI) | Calibration slope (95% CI) |
|:--|--:|:--:|:--:|
| Disability (ODI) | 33% | **0.82** (0.81–0.84) | 0.99 (0.93–1.06) |
| Back pain (NRS) | 27% | **0.77** (0.75–0.79) | 1.01 (0.94–1.07) |
| Leg pain (NRS) | 31% | **0.75** (0.74–0.76) | 1.02 (0.92–1.12) |

* Discrimination and calibration were consistent across regions. The models gave a higher net benefit than
  "treat all" or "treat none" across a wide range of decision thresholds.
* The strongest predictors of disability improvement were a higher baseline score, a shorter duration of back pain,
  no previous surgery, and no symptoms of anxiety or depression (SHAP analysis).
* The models have not yet been externally validated outside Norway.

## My contribution

Machine learning pipeline: preprocessing, training and tuning of the seven algorithms, internal-external
cross-validation, calibration and SHAP analyses (Python, scikit-learn, XGBoost). I also built and deployed the
web calculator.

## Code and data

* **Data.** NORspine registry data cannot be shared publicly. See the paper's data sharing statement (Supplement 2).
* **Models.** The trained models are not distributed in this repository.
* **Code.** A cleaned version of the development and validation code, runnable on synthetic data, is planned for
  this repository.

## Citation

```bibtex
@article{berg2024aidspine,
  title   = {Machine Learning Models for Predicting Disability and Pain Following Lumbar Disc Herniation Surgery},
  author  = {Berg, Bj{\o}rnar and Gorosito, Martin A. and Fjeld, Olaf and Haugerud, H{\aa}rek and
             Storheim, Kjersti and Solberg, Tore K. and Grotle, Margreth},
  journal = {JAMA Network Open},
  volume  = {7},
  number  = {2},
  pages   = {e2355024},
  year    = {2024},
  doi     = {10.1001/jamanetworkopen.2023.55024}
}
```
