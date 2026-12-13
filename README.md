# IDH prediction from brain MRI: testing the grade shortcut

Can a model predict glioma IDH status from MRI, or does it mainly learn tumor grade?

## Data
[UCSF-PDGM, Hugging Face version](https://huggingface.co/datasets/chehablab/UCSF_PDGM), CC-BY-4.0.
Original dataset: Calabrese et al., *Radiology: Artificial Intelligence*, 2022 (TCIA, doi:10.7937/tcia.bdgf-8v37).
The data is not included in this repository.

414 of 501 patients had IDH and grade labels (96 mutant, 318 wildtype).

## Method
- Up to 8 tumor slices per patient; T1, T1c and T2 as the three image channels
- Pretrained EfficientNet-B0, 12 epochs, fixed settings
- 5-fold patient-level cross-validation; patient score is the mean over slices
- Baselines: logistic regression on clinical variables, using the same folds

## Results (AUC, 95% bootstrap CI)

| Patients | MRI | Age + sex | Grade + age + sex | MRI + age + sex |
|---|---|---|---|---|
| All (96 mutant / 318 wildtype) | 0.889 (0.85–0.93) | 0.898 (0.86–0.93) | 0.956 (0.93–0.98) | 0.905 (0.86–0.94) |
| Grade 2 (46 / 10) | 0.813 (0.70–0.92) | 0.857 (0.72–0.96) | 0.850 (0.69–0.96) | 0.859 (0.76–0.95) |
| Grade 3 (29 / 14) | 0.788 (0.63–0.93) | 0.877 (0.75–0.96) | 0.882 (0.77–0.97) | 0.820 (0.67–0.95) |
| Grade 4 (21 / 294) | 0.873 (0.78–0.96) | 0.906 (0.82–0.97) | 0.909 (0.82–0.97) | 0.916 (0.84–0.98) |

Grade alone reached 0.854 (0.80–0.90) on all patients.

The age + sex and MRI + age + sex comparisons were added after seeing the first results, so they are exploratory.

**Conclusion:** the MRI model predicted IDH status within each grade, but showed no clear benefit over age and sex.

## Confidence check
Accuracy at a 0.5 threshold, by thirds of model confidence: low 81.9%, medium 89.9%, high 97.1%.
Some errors were still made with scores near 0 or 1, so a high-confidence score is not a guarantee.

## Grad-CAM
![Grad-CAM examples](gradcam_examples.png)

These are the most extreme correct and wrong cases, one middle slice each. In the two correct examples, attention was on or near abnormal tissue. In the two wrong examples, it was diffuse or partly outside the brain. Four examples cannot show what the model relies on in general.

## Limitations
- Grade comes from tissue analysis and is partly tied to IDH status by definition
- Slice selection uses the tumor mask, so the tumor must already be outlined
- One dataset, no external validation
- 87 patients without labels were excluded
- Small wildtype or mutant groups within grades
- Research project only, not for clinical use
