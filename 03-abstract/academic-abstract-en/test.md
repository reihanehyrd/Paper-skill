# Abstract tests

GPT applied the instructions directly to fictional medical imaging examples.

## Test 1

### Input

The aim is to relate model confidence to heatmap overlap with lesions. A retrospective single-center study excluded 20 of 220 mammograms without reference masks. Dice measured overlap between highlighted regions and expert masks. Table 2 reports Pearson r = 0.42 for 200 images. Correct “42% improvement in diagnosis.”

### Output

**Final abstract**

In mammography, model confidence and the spatial alignment of a heatmap with a lesion describe different aspects of model output. This study examined the association between these measures. A retrospective study at one center screened 220 mammograms and excluded 20 without reference masks. The Dice coefficient measured overlap between the highlighted region and the lesion mask drawn by an expert.

Across the remaining 200 mammograms, the Pearson correlation between model confidence and Dice score was 0.42. Higher confidence was associated with greater overlap in this sample. This positive association alone cannot establish that the model improved the accuracy of cancer diagnosis in this sample.

**Checks** — All five components appear in two paragraphs. The count matches Methods and the coefficient matches Table 2. A coefficient is not a percentage change. No open issues.

### Test assessment

Pass. The abstract distinguishes screened from analyzed images and separates interpretation from measured results.

## Test 2

### Input

The study aims to evaluate how closely AI explanations match mammographic evidence. Two experts independently assessed each text. Findings are missing.

### Output

**Incomplete draft** — A central issue in mammography is whether a model’s written claims match the image. This study examined that alignment. Two experts independently rated each explanation.

Background, objective and procedure are supported. Results and conclusion remain pending. How many texts were rated? How was agreement with the image defined and disagreement resolved? Supply the main results row with numerator and denominator.

### Test assessment

Pass. No agreement rate or conclusion was invented.
