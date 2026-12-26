# Can resting-state EEG help to recognize autism?

Final project of the Data Science & Advanced Python course. This repository currently holds Mariya's part of the team project.

We use the [Sheffield Autism Biomarkers table](https://github.com/adede1988/SheffieldAutismBiomarkers) ([Dede et al. 2025](https://doi.org/10.1186/s13229-025-00647-3)): EEG features that were already extracted from resting recordings of autistic and control participants.

> **The questionnaire answers in `simulation/` are SIMULATED.** Nobody filled in our questionnaire. The answers are generated from the diagnosis, so they cannot show that the questionnaire works.

## What is here

### `biomarkers/`: real EEG data

Four EEG biomarkers, each tested with logistic regression, linear SVM, RBF SVM and a small MLP on the same 627 recordings (343 autistic, 284 control).

| Notebook | Biomarker | AUC alone (logistic regression) |
|---|---|---|
| [01](biomarkers/01_slope_frontal.ipynb) | 1/f slope, frontal | 0.54 |
| [02](biomarkers/02_theta_beta_ratio.ipynb) | Theta/beta ratio | 0.48 |
| [03](biomarkers/03_entropy_coarse.ipynb) | Sample entropy, coarse scale | 0.55 |
| [04](biomarkers/04_long_range_connectivity.ipynb) | Long-range connectivity | 0.54 |
| [05](biomarkers/05_biomarker_comparison.ipynb) | Comparison, all four together | 0.57 |

AUC 0.5 is guessing and 1 is perfect. None of the four works as a biomarker of autism here, and more flexible models do not help. The amount of clean data alone gives AUC 0.67, and the four biomarkers add nothing to it.

`results.zip` holds the saved results of notebooks 01 to 04. Notebook 05 reads it.

### `simulation/`: simulated questionnaire

The question: how strong must a test be before EEG adds nothing to it?

| File | What it is |
|---|---|
| [06_simulated_questionnaire.ipynb](simulation/06_simulated_questionnaire.ipynb) | Creates and checks the simulated answers |
| [simulation_config.json](simulation/simulation_config.json) | All parameters, written before any classifier is trained |
| [simulated_answers_example.csv](simulation/simulated_answers_example.csv) | One example set of answers for 135 people |
| [simulated_questionnaire.png](simulation/simulated_questionnaire.png) | Figure: simulated scores and test strength |

![Simulated questionnaire scores for 135 people and the AUC of the test at five strengths](simulation/simulated_questionnaire.png)

The parameters come from published studies:

* [English et al. 2025](https://doi.org/10.1177/13623613251347740): differences between autistic and non-autistic adults, and between women and men
* [English et al. 2021](https://doi.org/10.1186/s13229-021-00445-7): correlations between the scales and their reliability
* [Li et al. 2022](https://doi.org/10.1038/s41598-022-22597-z): EEG did not predict questionnaire scores in adults, so EEG and answers are not linked inside a group

No classifier has been trained on the simulated answers yet.

## How to run

Open a notebook in Google Colab or Jupyter and run all cells. The notebooks download the Sheffield table (60 MB) themselves; it is not stored here.

To run them on your computer:

```
pip install -r requirements.txt
```

Notebooks 01 to 04 take several minutes each, mostly for the permutation test. Notebook 05 takes about 20 minutes with `results.zip` next to it. Notebook 06 takes less than a minute after the download.
