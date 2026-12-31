---
name: academic-paper-en
description: Draft or review a research paper in English using nine bundled skills. Trace claims to evidence and revise dependent sections when findings change.
---

# Master skill for paper drafting and review

Accept one request. For drafting, apply all nine skills and return a coherent paper. For review, check the supplied text against its evidence and preserve supported passages.

## 1. Shared inputs

Accept the following fields in one message or extract them from supplied files. Do not ask again for information already available.

> **Request** — Draft or review, language and output format  
> **Question** — Population, variables and relationship or contrast  
> **Sources** — Document details, relevant passages and evidence locations for each study  
> **Methods** — Design, selection, tools, collection, exclusions and analysis  
> **Data** — Initial and final counts, measures, units and permitted raw data or actual analysis values for each question  
> **Attachments** — Draft for review, tables, figures, appendices and venue rules as available

### Missing information

- Question unclear? Ask which outcome matters and whether the unit is an image or a person.
- Only a source name supplied? Request the passage or finding that supports the claim.
- Method incomplete? Ask how the sample was selected and the measure derived.
- Only a table number supplied? Request the table or the row with both variables, count, statistic and value.

Group the questions. Continue supported work and never substitute a prior study’s results for current findings.

## 2. Run the nine skills and pass outputs forward

Read the instructions linked in each row. Use the request or an earlier step’s output. Flag any unavailable skill.

| Step | Input | Output | Used in |
|---|---|---|---|
| 1. [Literature Review](references/academic-literature-review-en/SKILL.md) | Question and sources | Comparison and bounded gap | Introduction and discussion |
| 2. [Methodology](references/academic-methodology-en/SKILL.md) | Question, sample and instruments | Reproducible procedure | Methods and results checks |
| 3. [Results](references/academic-results-en/SKILL.md) | Methods, data and tables | Traceable findings | Conclusion and abstract |
| 4. [Introduction](references/academic-introduction-en/SKILL.md) | Context and gap | Aim and question | Opening and abstract |
| 5. [Conclusion](references/academic-conclusion-en/SKILL.md) | Question, findings, limitations | Bounded answer | Closing and abstract |
| 6. [Abstract](references/academic-abstract-en/SKILL.md) | Aim, method, findings, answer | Consistent summary | Opening and title selection |
| 7. [Title](references/academic-title-en/SKILL.md) | Question, abstract and scope | Precise title | Heading and keywords |
| 8. [Keywords](references/academic-keywords-en/SKILL.md) | Title, abstract and method | Distinct search terms | Below abstract |
| 9. [Appendices](references/academic-appendices-en/SKILL.md) | Text, mentions and files | Inventory or reason to omit | End matter |

### How one finding reaches the abstract

In the exercise in section 4, the analysis input gives 200 images, model confidence, Dice score and Pearson r = 0.42.

1. **Methods** — Subtracting 20 missing masks from 220 images gives 200.
2. **Results** — Count, variables and statistic match the design. Accept the estimate as reported. Without raw data, do not claim independent recalculation.
3. **Conclusion** — Greater confidence accompanied higher overlap in this sample.
4. **Abstract** — “Across 200 mammograms, the Pearson correlation between model confidence and Dice score was 0.42.”

These values illustrate the workflow. Never use them to complete a missing input.

### Assemble the paper

Present title, abstract, keywords, introduction, literature review, methods, results, conclusion and applicable appendices. Link the gap to the question, each question to its analysis and each result to a bounded conclusion. Use consistent terms and remove repetition. Separate audit notes from the paper.

## 3. Review and rerun

Check each claim in an existing or generated paper against its question, method and evidence.

- **Question and methods** — Match units, population and variables. Can the design answer the question?
- **Introduction and literature review** — Locate evidence for the gap. Missing input cannot establish a field-wide absence.
- **Results** — Compare the text, tables and figures against primary output. Record both locations and withhold unresolved estimates.
- **Conclusion and title** — Test causal, generalization and superiority claims against design and evidence.
- **Abstract and keywords** — Trace numbers to original rows and terms to distinct concepts. Remove duplicates.
- **Appendices** — Match numbers, titles and files in both directions. Never invent a missing supplement.

### Repair procedure

1. Record location, original wording, evidence and proposed edit. If primary records conflict, request clarification.
2. Start at the earliest affected step. For an abstract-only error, revise the abstract and check the title. For a changed estimate, rerun results, conclusion and abstract. For a changed analysis unit, start with methods.
3. Recheck numbers, scope and meaning throughout. Log resolved edits. Hold unsupported claims and ask for specific evidence.

## 4. Worked example and withdrawal

[Full input](input.md) · [GPT response and nine-step trace](report.md)

The sample asks about heatmap overlap with lesions. Removing the correlation leaves the count recoverable from methods but removes support for the sign and magnitude. Never recover evidence from earlier output.

- **Rewrite** results without the estimate or direction. Withhold the conclusion. Retain only abstract background, purpose and methods.
- **Check** the title and keywords for result claims and review references to withdrawn material.
- **Preserve** the question, methods, prior work and independent supported findings.

For a trial report, give one row per skill with input and actual output. Identify unresolved work and the evidence required.
