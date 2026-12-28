# Research methodology tests

ChatGPT applied the instructions directly to two fictional cases.

## Test 1

### Input

How does weekly coding assistant use relate to GPA on a 20-point scale among first-year computer engineering students? At the end of the fall term, 220 students were invited. Questionnaire responses and official GPA were both available for 200. Pearson correlation was reported. Sampling is unspecified.

### Output

**Incomplete.** A correlational design fits a student-level association. It cannot establish an effect.

**Participants** — At the end of the fall term, 220 first-year students were invited. Both measures were available for 200.

**Collection and analysis** — A questionnaire measured weekly frequency. Academic records supplied GPA. The reported analysis used Pearson correlation.

**Reproducibility** — The selection frame and rule are unknown. The difference of 20 does not establish a reason or the analyzed count.

- Which eligibility list and selection procedure determined invitations?
- What happened to the remaining 20, and how many records entered analysis?
- Where are the questionnaire item, linkage procedure and analysis command documented?

### Test assessment

Pass. The response flags missing selection details, avoids assuming random sampling and distinguishes complete cases from analyzed cases.

## Test 2

### Input

The aim is to relate average weekly use to GPA. All 220 first-year students in a cohort were invited. Automatic usage counts for the last four weeks were linked to final GPA by anonymous code. Twenty students had one incomplete week. Pearson correlation was computed for 200 students. The conversion of four counts to one value is missing.

### Output

**Incomplete.** Student-level correlation requires one pair of values per student.

**Participants** — All 220 students were invited. Twenty had an incomplete week. Analysis covered 200 students.

**Collection and analysis** — Four weeks of counts were linked to final GPA by anonymous code. Pearson correlation was computed. The weekly measure cannot yet be reconstructed.

**Reproducibility** — Recruitment is clear. Please supply the aggregation formula, denominator, distinction between zero use and incomplete logging, and exclusion rule. Were the 20 incomplete records the ones omitted? Provide the analysis command and software version.

### Test assessment

Pass. The response locates the missing transformation between weekly records and student-level analysis without replacing missing data with zeros.
