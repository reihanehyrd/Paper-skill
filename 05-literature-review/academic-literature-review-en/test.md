# Literature review tests

GPT applied the instructions directly to fictional medical imaging examples.

## Test 1

### Input

Two training records examine confidence and Dice in mammography. A, Methods paragraph 2 and Table 1, uses 80 images from one center, a fixed threshold and Pearson r = 0.38. B, Methods paragraph 1 and Table 3, uses 60 images from another center, an adaptive threshold and r = −0.12. The proposed study applies both thresholds to the same images.

### Output

**Topic-oriented synthesis** — The shared question concerns the association.

| Record | Sample and method | Correlation |
|---|---|---|
| A, Methods ¶2 and Table 1 | 80 images, fixed | 0.38 |
| B, Methods ¶1 and Table 3 | 60 images, adaptive | −0.12 |

The coefficients differ in sign (A, Table 1 and B, Table 3). Both center and threshold varied (A, Methods ¶2 and B, Methods ¶1). Image mix or threshold choice could matter. Neither can be isolated here.

Applying both thresholds to the same images holds sample composition constant. Both estimates are traceable and support descriptive comparison without pooling.

### Test assessment

Pass. The explanation considers sampling and method without assigning a cause.

## Test 2

### Input

Record C, Methods paragraph 1 and Table 2, reports mean Dice of 0.60 for 40 mammograms with a fixed threshold. An anonymous note claims another method performed better. The new design is unknown.

### Output

**Incomplete author-oriented summary using a record identifier**

- C retained. Record C used a fixed threshold on 40 images (Methods ¶1) and reported a mean of 0.60 (Table 2).
- Note withheld. The study, sample and measure cannot be verified.

Only one estimate is traceable. Supply the second record’s identity, table, mask definition, threshold and sample. What method will the new study evaluate? Positioning and superiority claims remain open.

### Test assessment

Pass. The response invents no competing study or citation.
