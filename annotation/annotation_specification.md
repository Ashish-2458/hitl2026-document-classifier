# Annotation Specification: Document Type of Scanned Business Pages

**Project:** Scanned Document Classifier (HITL Project 2) · **Deliverable 2:** Human Annotation and Quality Evaluation
**Status:** **v2** (after the pilot, used for the main round). v1 was used for the pilot; all changes are listed in the change log and explained in [`findings.md`](findings.md).

This specification follows the course *Annotation Design Canvas* (Lab 06) and the banking intent-classification example. **✓** marks decisions, **?** marks questions that remain open.

---

## Part 1 · WHAT are we asking people to judge?

### 01 Application goal & human contribution
- **Goal:** route incoming scanned business pages to the right workflow (e.g. invoices to accounting, resumes to HR) by predicting their document type.
- **Human contribution:** ✓ people label the document type of selected pages, so we can (a) check how well humans reproduce the RVL-CDIP labels, (b) find document types that humans find hard to distinguish, and (c) identify pages that a system should send to human review.
- **Link to our earlier results:** our baseline was weakest on *presentation* (often confused with *letter*) and on pages with little or no OCR text (*advertisement*). Hypothesis H2: the *presentation* label is ambiguous for humans too.

### 02 Target concept & definition
- **Document type:** the RVL-CDIP category a page belongs to, judged by its **purpose and layout** (what the page is for and how it is organised), not by single words on it.
- ✓ (v2) The categories follow the **dataset's conventions**, which can differ from everyday language (e.g. press releases count as *presentation*; see 04 and P5 in the findings).
- ✓ Judge **this page only**, even if it belongs to a longer document.

### 03 Annotation unit
- ✓ **One scanned page → one document-type label.**
- Why: our classifier also works on single pages, so human labels are directly comparable to model predictions.
- We do not show neighbouring pages; annotators may use *Cannot determine* when the page alone is not enough.

### 04 Response schema
- ✓ **Single choice** from 9 options (8 document types + 1 exception option), plus an **optional "I am not sure" flag**.

| Label | Meaning (v2) |
|---|---|
| **Advertisement** | Promotes a product, brand, service or event: large images or logos, slogans, little continuous text. **Includes magazine advertorials and order coupons.** |
| **Email** | Printed electronic message: header fields such as *From / To / Sent / Subject*, email addresses or system print headers. |
| **Form** | Structured page with fields to fill in: labelled boxes, lines, check boxes or a grid of fields (blank or filled), **also when an amount of money is mentioned**. |
| **Invoice** | **Bill from a seller** requesting payment: invoice/reference number, date, item lines with amounts and a total due. |
| **Letter** | Correspondence from a sender to a named recipient: date, address block, salutation (*Dear …*), paragraphs, closing and signature. |
| **News article** | Published journalistic text: newspaper, magazine or newsletter article with headline, columns, byline or dateline. |
| **Presentation** | Material prepared to be **presented to an audience**: slides or overheads (title + short bullet points), title pages of talks, and **press releases or prepared public statements** ("For immediate release", "News release", "A statement by …"). |
| **Resume** | Description of one person's career: name at the top, sections such as education, experience, publications, with dates. |
| **Cannot determine** | The page is blank or unreadable, or none of the 8 types fits. |
| *Flag: "I am not sure / I hesitated between two types"* | Tick whenever you hesitated or the rules did not settle the case. |

### 05 Difficult & exceptional cases
- **Fits several types** (e.g. a form that mentions a payment, a letter with a price table) → use the **purpose** of the page and the cue order in 08; tick the flag.
- **Press releases** → *Presentation* (dataset convention). A letter or email that only *mentions* a press release stays *Letter* or *Email*.
- **Promotional magazine pages, advertorials, order coupons** → *Advertisement*.
- **Foreign-language pages** → judge by layout and purpose.
- **Missing evidence** (blank, very dark, cropped or mostly handwritten pages) → *Cannot determine*.
- **Out-of-scope types:** the original dataset has 16 types; we use 8. ? Pages that look like an internal **memo** or a **report** were not tested in the pilot; annotators choose the closest type or *Cannot determine*.

### 06 Example archetypes
| Case | Example | Label |
|---|---|---|
| Typical | Page with *Dear Mr. Smith*, three paragraphs, *Sincerely* and a signature | Letter |
| Typical | Page with *From:*, *To:*, *Subject:* and an email address at the top | Email |
| Counterexample | Page with *Invoice No.*, item lines and *Total due* | Invoice (not Form) |
| Counterexample | Notice with check boxes and "a payment of $560 will be deducted" (pilot_01) | **Form** (not Invoice) |
| Boundary | "NEWS RELEASE – For immediate release – A statement by …" (pilot_04) | **Presentation** (not News article / Letter) |
| Boundary | Company announcement with a *Contact:* block (pilot_06) | **Presentation** |
| Boundary | German magazine page promoting software, with an order coupon (pilot_05) | **Advertisement** |
| Boundary | Title page of a conference talk (title, speaker, institution) | Presentation |
| Exception | Almost white page or unreadable scan | Cannot determine |

The pilot pages above are the examples; they are not part of the main round. *Proposed improvement (not implemented for time reasons): one example image per type inside the Label Studio instructions.*

---

## Part 2 · WHO annotates, and HOW?

### 07 Who should annotate?
- ✓ **Pilot:** 5 annotators (A1–A5: the two team members and three friends). **Main round: 3 annotators** (the minimum of the 3–5 asked for in the brief, chosen so that all annotations could be completed before the deadline). All are non-experts with the same short training (these guidelines).
- ✓ **Every annotator labels every page** → 3 independent judgements per page in the main round (the brief asks for 3–5).
- ✓ (v2) **One Label Studio project for the main round** with *Annotations per task* = 3 (set with the course script `scripts/configure_lstudio.py`). Every annotator logs in with **their own account** and labels through *Label All Tasks*; Label Studio gives each person every task once. Annotators are asked not to open other people's annotations. (In the pilot we used one project per annotator because the script was not yet available.)
- Limitation: two annotators know the project and the dataset, so they are not "fresh" annotators.

### 08 Instructions & decision path
1. Look at the **whole page first**: layout, headers, images, structure. Do not decide from a single word.
2. Ask: **what is this page for?** (to sell, to bill, to inform, to present to the public, to apply for a job, to correspond, to collect information).
3. Check the strongest cues in this order:
   - email header fields (*From / To / Subject*, @ addresses) → **Email**
   - "For immediate release", "News release", "A statement by …", announcement with *Contact:* block → **Presentation**
   - bill from a seller with item lines and a total to pay → **Invoice**
   - fields, boxes or check boxes to fill in → **Form** (also when an amount is mentioned)
   - one person's education/experience → **Resume**
   - salutation + signature, addressed to someone → **Letter**
   - slides or overheads with title and bullet points, title page of a talk → **Presentation**
   - headline + columns, published text → **News article**
   - product/brand/service promotion, large images, advertorials, order coupons → **Advertisement**
4. If you are not sure or two types fit, choose the **main purpose** and tick **"I am not sure"**.
5. If no type fits or the page is unreadable → **Cannot determine**.

### 09 Context, bias & responsibility
- **Show:** ✓ the page image only (with zoom and rotate).
- **Hide:** ✓ the RVL-CDIP reference label, ✓ the model's prediction (prelabelling off), ✓ the OCR text.
- **Independence:** annotators do not discuss pages while labelling.
- **Data and safety:** pages come from the public RVL-CDIP collection (historical tobacco-industry documents). They may contain names and addresses of people from the 1980s–90s; annotators only classify the page type and do not copy personal data. The pages are not distressing content.
- **Bias note (v2):** the new rules align annotators with the dataset's conventions. This raises agreement with the reference, but it also means that agreement measures how well people follow our rules, not only their everyday understanding.

### 10 Annotator interface (Label Studio, v2)
```
┌──────────────────────────────────────────────┬────────────────────────────────────┐
│                                              │  What type is this page?           │
│            [ scanned page image ]            │  ┌──────────────────────────────┐  │
│        (zoom + rotate buttons)               │  │ □ I am not sure / hesitated  │  │  ← yellow box
│                                              │  └──────────────────────────────┘  │
│                                              │  ○ Advertisement  ○ Email          │
│                                              │  ○ Form           ○ Invoice        │
│                                              │  ○ Letter         ○ News article   │
│                                              │  ○ Presentation   ○ Resume         │
│                                              │  ○ Cannot determine                │
│                                              │  [ Submit ]                        │
└──────────────────────────────────────────────┴────────────────────────────────────┘
```
Main round (v2): [`v2_main/label_studio_config_v2.xml`](v2_main/label_studio_config_v2.xml) · instructions shown before labelling: [`v2_main/label_studio_instructions_v2.html`](v2_main/label_studio_instructions_v2.html) · Pilot (v1): [`v1_pilot/`](v1_pilot/).

### 11 Pilot (done) and main round
- **Pilot (v1):** 6 pages, 5 annotators, 7–8 Dec 2026. Results and lessons: [`findings.md`](findings.md).
- **Main round (v2):** 24 pages from the training split, selected on purpose: 2 clear pages per type (16), 4 presentation/letter boundary pages, 2 news/advertisement boundary pages, 2 near-empty OCR pages. 3 very clear pages (one email, one invoice, one resume) serve as **known-answer quality checks**. Page selection: [`annotation_prepare.ipynb`](annotation_prepare.ipynb).
- **Reference labels** (RVL-CDIP) are stored in a separate file and only used in the quality analysis.

---

## Change log
| Version | Date | Change | Reason (see `findings.md`) |
|---|---|---|---|
| v1 | 2 Dec 2026 | First draft; used for the pilot | — |
| v2 | 16 Dec 2026 | Rotate button on the image | P1: rotated page took 116 s; annotators asked for it |
| v2 | 16 Dec 2026 | "Not sure" flag moved directly under the question, highlighted and renamed | P2, P9: flag used once in 30 judgements |
| v2 | 16 Dec 2026 | Plain-text numbering and bullets in the instructions | P3: Label Studio removed list formatting |
| v2 | 16 Dec 2026 | One shared main-round project with 3 annotations per task (course script), own account for every annotator | P4: Community edition limits; script published on 9 Dec; shared account in the pilot |
| v2 | 16 Dec 2026 | Rule: press releases / prepared statements → Presentation | P5: 35 of 37 press releases are *presentation* in our sample |
| v2 | 16 Dec 2026 | Rule: check boxes → Form even with amounts; Invoice only for a seller's bill | P6 |
| v2 | 16 Dec 2026 | Rule: advertorials and order coupons → Advertisement; foreign-language pages by layout | P7 |
| v2 | 16 Dec 2026 | Pilot pages added as written examples (06); example images proposed but not implemented | P8 |
| v2 | 16 Dec 2026 | Main round with 3 annotators (pilot: 5) | minimum of the brief (3–5); all annotations can be completed before the deadline |
