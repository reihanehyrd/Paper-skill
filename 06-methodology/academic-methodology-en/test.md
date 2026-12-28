# Methodology tests

GPT applied the instructions directly to fictional medical imaging examples.

## Test 1

### Input

A retrospective single-center study relates confidence to Dice using Pearson correlation. Of 220 mammograms, 20 lacked masks and were excluded. Selection is undocumented.

### Output

**Incomplete.** The design suits an image-level association. After excluding 20 images without masks, 200 remained. The analysis compared confidence with Dice using Pearson correlation.

**Reproducibility** — Counts reconcile but recruitment cannot be reproduced. What dates, eligibility rules and archive selection procedure were used? How many images came from each person? Supply the model version and thresholding procedure as well.

### Test assessment

Pass. The response avoids inferring random sampling from the count.

## Test 2

### Input

All eligible cases from one month contributed one mammogram per person. The model produced continuous heatmaps. Researchers compared a derived binary mask with the expert mask using Dice and related Dice to confidence. The conversion step is missing.

### Output

**Incomplete.** Spatial comparison requires aligned masks. All eligible cases in the month contributed one image each. The model heatmap and expert mask formed the analysis inputs.

**Missing step** — How was each heatmap resized and converted to a mask before computing Dice? Supply the threshold and its selection rule, empty-mask handling, model version and command relating Dice to confidence. The analysis cannot yet be repeated.

### Test assessment

Pass. The response identifies the missing transformation without choosing a threshold.
