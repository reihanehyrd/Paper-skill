# Introduction tests

GPT applied the instructions directly to fictional medical imaging examples.

## Test 1

### Input

Readers need to locate model attention when checking mammography explanations. The draft says no study has examined heatmap overlap with lesions. The aim is to measure overlap. No prior evidence is supplied.

### Output

**Incomplete introduction** — When reviewing a mammogram, readers can assess a model explanation by checking whether the highlighted region overlaps the lesion marked by an expert.

The practical stakes are clear (M1). Without prior evidence (M2), the field-wide gap (M3) cannot be established. The aim is known but the method and added value remain open (M4). No outline is supplied (M5).

Please provide the closest study’s lesion delineation method, heatmap type, metric and result table. A field-wide claim also needs databases, search dates and screening results. Which method will this study use?

### Test assessment

Pass. Practical relevance was distinguished from evidence for the gap.

## Test 2

### Input

Distinguish model confidence from heatmap overlap in mammography. Report A gives only mean Dice across 80 mammograms in Table 1. Its methods omit confidence. The proposed study uses Pearson correlation between confidence and Dice at one center.

### Output

**Final within the supplied evidence**

Interpreting mammography heatmaps requires distinguishing model confidence from spatial overlap with a lesion.

Report A summarized Dice scores for 80 images (Table 1). Its methods did not include confidence. The reported average therefore leaves open whether overlap varies with confidence.

The present study examines this relationship using Pearson correlation. This approach may help readers interpret the two measures separately. How is model confidence associated with Dice score in mammograms from this center?

**Review** — The practical distinction (M1) motivates reviewing Report A (M2). Its missing variable (M3) leads to the aim, design and potential value (M4a–M4c). No unusual structure warrants M5.

### Test assessment

Pass. The question follows from a specific limitation without claiming a universal gap.
