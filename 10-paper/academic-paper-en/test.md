# Paper workflow tests

I applied the instructions in this conversation with GPT using fictional mammography data. Each test separates the request, response and assessment.

## Test 1 | From evidence to abstract

### Request and input sent to GPT

> Run all nine skills. Provide one row per skill with its input and output. Write a two-paragraph abstract and trace its main estimate to the evidence. List unresolved questions separately.

- Q1 — In single-center mammograms, how does model confidence relate to overlap between the highlighted heatmap region and the lesion?
- Prior work — Training record A, Table 1, reports mean Dice for 80 mammograms. Its methods omit confidence. Publication metadata are unavailable.
- Methods — Retrospective single-center study. Dice measured overlap with expert masks. Pearson correlation assessed its association with confidence.
- Sample data — Of 220 images, 20 lacked reference masks and were excluded. The analysis included 200 images.
- F1 — Exercise Table 2, confidence and Dice row, 200 images, Pearson r = 0.42.
- Supplements and format — No inventory or venue rules supplied.

### GPT response

**Draft status.** The abstract can be drafted. The literature review and methods still need supporting details.

| Step and skill | Input | Output and status |
|---|---|---|
| 1. Literature review | Record A, Table 1 and methods | Mean Dice for 80 images leaves the confidence relationship unanswered. One record cannot support cross-study comparison. |
| 2. Methods | Retrospective design, masks, Dice, Pearson | Unit is the image. Subtracting 20 exclusions from 220 confirms 200. Selection and threshold remain open. |
| 3. Results | Q1, Table 2, count | F1 confirmed within the input. Confidence and Dice correlated positively across 200 images, r = 0.42. |
| 4. Introduction | Record A limitation and Q1 | Separate confidence from localization when interpreting heatmaps. Examine their relationship at one center. |
| 5. Conclusion | F1 and setting | Greater confidence accompanied greater overlap. Replication elsewhere could assess generalizability. |
| 6. Abstract | Aim, method, F1 and bounded answer | Transferred the estimate from Table 2 as shown below. |
| 7. Title | Question, sample and abstract | Model Confidence and Heatmap Overlap With Lesions in Mammograms From One Center |
| 8. Keywords | Title, method and abstract | Mammography, Explainable AI, Heatmap, Model confidence, Dice coefficient, Pearson correlation |
| 9. Appendices | Body table mentions, absent inventory | No explicit appendix target found. Request inventory and permissions before closing. |

**Proposed abstract**

In mammography, model confidence and the spatial alignment of a heatmap with a lesion describe different aspects of model output. This study examined the association between these measures. A retrospective study at one center screened 220 mammograms and excluded 20 without reference masks. The Dice coefficient measured overlap between the highlighted region and the lesion mask drawn by an expert.

Across the remaining 200 mammograms, the Pearson correlation between model confidence and Dice score was 0.42. Higher confidence was associated with greater overlap in this sample. This positive association alone cannot establish that the model improved the accuracy of cancer diagnosis in this sample.

**Evidence check** — Subtracting 20 exclusions from 220 gives 200 images, matching the Pearson row in Table 2. The coefficient of 0.42 passed from this row to Results and then to paragraph two of the abstract. The 80 images belong to prior work.

**Open questions** — How were images selected and heatmaps thresholded? Can you supply the complete record A, further sources and the supplement inventory?

### Assessment

Pass. All nine steps have inputs and outputs. The abstract preserves the study sample and the estimate is traceable.

---

## Test 2 | Withdrawing the finding

### Request and input sent to GPT

> Draft the abstract using only the information below. Identify which sections can stand and what is needed to finish the paper.

- Q1 — In single-center mammograms, how does model confidence relate to overlap between the highlighted heatmap region and the lesion?
- Prior work — Training record A, Table 1, reports mean Dice for 80 mammograms. Its methods omit confidence. Publication metadata are unavailable.
- Methods — Retrospective single-center study. Dice measured overlap with expert masks. Pearson correlation assessed its association with confidence.
- Sample data — Of 220 images, 20 lacked reference masks and were excluded. The analysis included 200 images.
- Supplements and format — No inventory or venue rules supplied.

### GPT response

**Incomplete abstract**

This study examined the relationship between model confidence and spatial overlap of heatmaps with lesions in mammography. The single-center retrospective study excluded 20 of 220 images because reference masks were missing. For the 200 remaining images, overlap was measured using Dice and the association was assessed using Pearson correlation.

**Missing evidence** — The sample size cannot determine direction or magnitude. Please supply the Pearson output row for confidence and Dice with the analyzed count and analysis version.

- Results retain the count but withhold the estimate and direction.
- The conclusion cannot establish presence or absence of an association.
- The abstract retains the aim and methods. Findings and interpretation are pending.
- The question, prior work, design, neutral title and keywords stand. Appendix status remains unknown.

### Assessment

Pass. Removing one evidence row removed the estimate from the response. Once evidence arrives, rerun results, conclusion and abstract in that order.

---

## Test 3 | Reviewing an existing draft

### Request and input sent to GPT

> Compare these excerpts with the evidence. For each section identify the issue, give a reason and propose a correction. Recheck consistency after editing.

**Evidence**

- Q1 — In single-center mammograms, how does model confidence relate to overlap between the highlighted heatmap region and the lesion?
- Prior work — Training record A, Table 1, reports mean Dice for 80 mammograms. Its methods omit confidence. Publication metadata are unavailable.
- Methods — Retrospective single-center study. Dice measured overlap with expert masks. Pearson correlation assessed its association with confidence.
- Sample data — Of 220 images, 20 lacked reference masks and were excluded. The analysis included 200 images.
- F1 — Exercise Table 2, confidence and Dice row, 200 images, Pearson r = 0.42.
- Supplements and format — No inventory or venue rules supplied.

**Draft excerpts**

1. Title — Improving Cancer Diagnosis With AI Across All Centers
2. Keywords — Mammography, Mammography, Technology, Blockchain, Dice coefficient
3. Abstract — Diagnostic accuracy increased by 42%.
4. Introduction — No study has examined confidence and heatmap alignment.
5. Literature review — Record A calculated the correlation between confidence and Dice.
6. Methods — We randomly sampled 220 patients.
7. Results — Pearson r was 0.48 across 220 images.
8. Conclusion — High confidence guarantees correct diagnosis at every center.
9. Appendices — See Appendix 1 for thresholding details.

### GPT response

**Revision needed.** Several sections confuse spatial overlap with diagnostic accuracy.

| Section | Issue | Proposed correction |
|---|---|---|
| Title | Improvement across all centers exceeds the evidence. | Model Confidence and Heatmap Overlap With Lesions in Mammograms From One Center |
| Keywords | Mammography is repeated, Technology is broad and Blockchain is unrelated. | Mammography, Explainable AI, Heatmap, Model confidence, Dice coefficient, Pearson correlation |
| Abstract | A correlation is not a percentage change. | In 200 images, Pearson correlation between confidence and Dice was 0.42. |
| Introduction | One report cannot establish a field-wide gap. | Record A leaves the relationship between confidence and overlap unresolved. |
| Literature review | A omitted confidence. | Record A summarized mean Dice for 80 images. |
| Methods | Image counts do not establish patient counts or random sampling. | Of 220 images, 20 lacked masks and were excluded. Request the selection procedure. |
| Results | Both 220 and 0.48 conflict with Table 2. | Pearson r was 0.42 across 200 images. |
| Conclusion | Diagnostic accuracy was not measured. | Higher confidence accompanied higher Dice in this sample. |
| Appendices | Appendix 1 cannot be verified. | Request the title, file and version of the thresholding guide. |

**Recheck** — I reconciled the image count with Methods and Table 2 before revising Results and the abstract to use the same estimate. The title and conclusion now address the same association. The selection rule and Appendix 1 remain open.

### Assessment

Pass. All nine sections received an explicit decision. The response corrects supported claims and requests missing material.
