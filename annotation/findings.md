# Findings: Annotation Pilot and Guideline Changes

**Project:** Scanned Document Classifier (HITL Project 2) · **Deliverable 2:** Human Annotation and Quality Evaluation

This document records what we learned from the annotation pilot, the evidence behind each finding, and how it changed our guidelines (v1 → v2). The guidelines themselves are in [`annotation_specification.md`](annotation_specification.md); the Label Studio files are in [`v1_pilot/`](v1_pilot/) (pilot) and [`v2_main/`](v2_main/) (main round).

---

## 1. Pilot set-up

| Item | Value |
|---|---|
| Guidelines | v1 (folder [`v1_pilot/`](v1_pilot/)) |
| Pages | 6 pilot pages from the training split (not reused in the main round): 2 clear, 2 presentation/letter boundary, 1 news/advertisement boundary, 1 near-empty OCR |
| Annotators | 5 (A1–A5), each in their own Label Studio project, labelling independently |
| Dates | 7–8 Dec 2026 |
| Exports | [`exports/pilot_project11.json`](exports/) (A1), `pilot_project15.json` (A2), `pilot_project17.json` (A3), `pilot_project20.json` (A4), `pilot_project21.json` (A5) |
| Note | A1 and A2 used their own accounts; A3–A5 labelled inside their own projects but logged in with A1's account |

## 2. Pilot results

| Page | Group | RVL-CDIP label | A1 | A2 | A3 | A4 | A5 | Correct |
|---|---|---|---|---|---|---|---|---|
| pilot_01 | clear | form | invoice | invoice | invoice | form | invoice | 1/5 |
| pilot_02 | clear | news article | advertisement | news article | news article | news article | news article | 4/5 |
| pilot_03 | near-empty OCR | presentation | advertisement | presentation | presentation | advertisement | advertisement | 2/5 |
| pilot_04 | presentation/letter | presentation | news article | letter (not sure) | letter | cannot determine | presentation | 1/5 |
| pilot_05 | news/advertisement | advertisement | form | cannot determine | news article | form | advertisement | 1/5 |
| pilot_06 | presentation/letter | presentation | letter | advertisement | advertisement | news article | presentation | 1/5 |

- **Agreement with the RVL-CDIP label:** 10 of 30 judgements (33%). Per annotator: A1 0, A2 2, A3 2, A4 2, A5 4 (of 6).
- **Majority vote:** correct on 1 of 6 pages. The model (out-of-fold prediction) was correct on 2 of 6.
- **Disagreement:** pages 04, 05 and 06 each received 4 different labels from 5 people.
- The pilot was deliberately hard: 4 of 6 pages were boundary or near-empty pages chosen because the model confuses them.

---

## 3. Findings

### F1 (P5) · RVL-CDIP labels press releases as "presentation" ⭐ main finding
- **What we saw:** pilot_04 ("NEWS RELEASE – A statement by James J. Morgan, President and CEO …") and pilot_06 (R.J. Reynolds announcement with a *Contact:* block) are labelled *presentation* in RVL-CDIP. Our annotators chose news article, letter, advertisement or cannot determine; only one annotator chose presentation.
- **Evidence beyond the pilot:** we searched the OCR text of all 2,400 pages of our sample. Of 37 pages containing "for immediate release" or "news release", **35 are labelled presentation** (1 letter, 1 news article). Including the phrase "press release" (which letters and emails also mention), 36 of 43 pages are presentation. At least 12% of the 300 *presentation* pages are press releases.
- **The model learned it from the data:** in a 5-fold cross-validation on the training pages, our character n-gram model predicted *presentation* for 24 of 28 press-release pages (recall 85%), compared with 59% for the other presentation pages (slides, title pages). Humans read the label name ("presentation" = slides); the model only learns textual patterns from the labels. *(Check run locally; numbers may differ slightly from the cluster.)*
- **Why it happens (our interpretation, not documented by the dataset authors):** RVL-CDIP has 16 broad classes and no "press release" class. Press releases were probably grouped under *presentation* in the broad sense of "material presented to the public". The labels come from the collection's archive categories rather than from guideline-based annotation.
- **Why it matters:** human annotations for this system must use the same meaning of a label as the training data, otherwise new human labels would contradict the model's training labels. It is also direct human evidence for our baseline hypothesis **H2** (the *presentation* label is ambiguous).
- **Change in v2:** new rule "press releases and prepared public statements → Presentation" and a new definition of Presentation.

### F2 (P6) · A form that mentions money was read as an invoice
- **What we saw:** pilot_01 is a "Non-compliance notice" with check boxes and the sentence "a payment of $560 will be deducted". RVL-CDIP: *form*; 4 of 5 annotators chose *invoice*.
- **Why it matters:** annotators reacted to a single strong cue (an amount of money) instead of the page's structure.
- **Change in v2:** check boxes / fields to fill in → *Form*, even if an amount appears; *Invoice* only for a bill from a seller with item lines and a total due.

### F3 (P7) · Promotional magazine pages are hard to place
- **What we saw:** pilot_05 is a German magazine page promoting tax software, with an order coupon. RVL-CDIP: *advertisement*; annotators chose form, cannot determine, news article, form, advertisement.
- **Change in v2:** advertorials and order coupons → *Advertisement*; foreign-language pages are judged by layout and purpose.

### F4 (P1) · Rotated pages need a rotate button
- **What we saw:** pilot_02 is rotated by 90° (text runs vertically). A1 needed 116 s for it, compared with 7–35 s for the other pages; several annotators asked for a way to rotate the image.
- **Change in v2:** rotate control enabled on the image.

### F5 (P2, P9) · The "difficult" flag was overlooked
- **What we saw:** the flag was ticked once in 30 judgements, although three pages received four different labels and one page took almost two minutes.
- **Change in v2:** the flag is now directly under the question in a yellow box and is called "I am not sure / I hesitated between two types".

### F6 (P3) · Label Studio removed list formatting from the instructions
- **What we saw:** numbered steps and bullet points were shown as plain lines in the instructions pop-up, so the cue order was hard to scan.
- **Change in v2:** numbers and bullets written as plain text ("1.", "•").

### F7 (P4) · Several annotations per task
- **What we saw:** Label Studio Community counts a task as finished after one annotation. The helper script `scripts/configure_lstudio.py` mentioned in the Lab 06 guide was not yet in the course repository during the pilot, so we used one project per annotator. In the pilot, three annotators used a team member's account.
- **Change in v2:** after we asked in the lecture, the script was published (9 Dec 2026). The main round uses **one project** with *Annotations per task* = 3 (3 annotators), and every annotator logs in with **their own account**, so Label Studio records who labelled what.

### F8 (P8) · Label names alone are not enough
- **What we saw:** annotators interpret the labels by everyday meaning; the dataset follows its own conventions (F1–F3).
- **Change in v2:** the boundary pilot pages are added as written examples in the specification. *Proposed, not implemented for time reasons:* one example image per type inside the Label Studio instructions.

---

## 4. Background: the dataset's classes

RVL-CDIP (Harley et al., 2015) has 16 classes: advertisement, email, form, invoice, letter, news article, presentation, resume, memo, handwritten, scientific report, scientific publication, specification, file folder, budget, questionnaire. The course project uses the first 8. Pages that look like a memo or a report therefore have no matching option; annotators can use *Cannot determine*.

## 5. Open questions

- Should guidelines follow the dataset's conventions (our v2 choice) or everyday meanings? Following the dataset makes human labels usable as training data for the same model; keeping everyday meanings would measure how natural the categories are for people.
- Would example images per type raise agreement further?
- Memo-like and report-like pages were not covered by the pilot.

## 6. Main round (v2): results

Full analysis: [`annotation_quality.ipynb`](annotation_quality.ipynb). 24 pages, 3 annotators (A1–A3), 72 annotations, 2 skipped → 70 valid judgements.

| Measure | Result |
|---|---|
| Accuracy against RVL-CDIP | **0.57** (A1 0.55, A2 0.62, A3 0.54); pilot v1: 0.33 on different pages |
| By group | clear 0.65 · presentation/letter boundary 0.50 · news/advertisement boundary 0.33 · near-empty OCR 0.33 |
| Agreement | raw pairwise 0.54 · Cohen's κ 0.34–0.52 · **Fleiss' κ 0.42** (moderate) |
| Unanimous pages | 9 of 24 (one of them unanimously wrong: `main_10`) |
| Control items (3) | A1 0/3 · A2 3/3 · A3 1/3 |
| Majority vote | majority on 21 of 24 pages; correct on **0.67** of them |
| "Not sure" flag | never used |

**What we learned in the main round**
- **F9 · Form vs. invoice remains the main confusion.** A contract-information sheet with fields and an amount (`main_10`) was labelled *invoice* by all three annotators, despite the v2 rule.
- **F10 · Dataset conventions go beyond press releases.** A talk script, a product brief and a draft statement are *presentation*; a CV printed on a form is *resume*. People label these by layout or by everyday meaning.
- **F11 · Control items need human checking.** Two of the three control items (chosen by model confidence) were labelled *form* by two annotators, so "clear for the model" is not "clear for people".
- **F12 · The press-release rule was not tested**: no main-round page is a press release.
- **F13 · An optional uncertainty flag does not work**: 1 use in the pilot, 0 in the main round. A required confidence rating would be better.
