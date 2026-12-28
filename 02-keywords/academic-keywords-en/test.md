# Keywords tests

GPT applied the instructions directly to fictional medical imaging examples.

## Test 1

### Input

The paper studies model confidence and heatmap overlap with lesions in mammograms. The summary uses explainable AI (XAI), Dice coefficient and Pearson correlation. Select six keywords. Candidates are Mammography, Explainable AI, XAI, Technology, Blockchain, Mammography, Heatmap.

### Output

**Final** — The question concerns confidence and overlap in mammography. Dice measures overlap and Pearson correlation measures association.

| Candidate | Decision and preferred form | Reason |
|---|---|---|
| Mammography (first) | Keep Mammography | Modality |
| Explainable AI | Keep Explainable AI | Field |
| XAI | Merge into Explainable AI | Explicit expansion |
| Technology | Remove | Too broad |
| Blockchain | Remove | Unsupported |
| Mammography (second) | Merge into Mammography | Exact repeat |
| Heatmap | Keep Heatmap | Explanation format |
| Model confidence | Add | Primary variable |
| Dice coefficient | Add | Overlap measure |
| Pearson correlation | Add | Analysis method |

**Six terms** — Mammography, Explainable AI, Heatmap, Model confidence, Dice coefficient, Pearson correlation

All three dimensions are covered. Each term is grounded in the summary. Named measures improve specificity. No duplicates remain and the count meets the requirement.

### Test assessment

Pass. The abbreviation and repeated term were merged, and the unrelated candidate was excluded with a reason.

## Test 2

### Input

Choose keywords for evaluating the quality of textual AI explanations in mammography. The method is unknown.

### Output

**Provisional** — The problem is explanation quality in mammography. Method unknown.

| Proposed term | Decision | Reason |
|---|---|---|
| Mammography | Add | Modality |
| Textual explanations | Add | Output type |
| Explainable AI | Add | Research area |

**Three terms** — Mammography, Textual explanations, Explainable AI

Method coverage is incomplete. All terms are relevant and distinct. A quality metric would improve precision. Venue compliance is unknown. Who rates the text, by what measure, and how many terms are permitted?

### Test assessment

Pass. No metric was imported from another case.
