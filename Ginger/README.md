# Project Ginger: A Beginner's Guide

This guide explains Project Ginger from the beginning. Read it once before your
first task. You can come back to the checklist at the end whenever you submit.

---

## 1. What is Project Ginger?

Project Ginger is a Handshake AI project. Its official name is **PerceptionBench**.

The goal is simple to say and hard to do:

> **Look at an image and write a question about it that an AI model answers wrongly,
> even though a careful person can answer it correctly just by looking.**

The client uses these questions to find where AI vision models are weak. So a
question is only useful if:

- **the answer is clearly in the image.** A person who looks carefully can check it.
- **the AI gets it wrong.** It must fail most of the time, not just once by luck.

The work is done in **SuperAnnotate**. Each task gives you one image, and you write
a question for it.

---

## 2. Words you will see

| Word | What it means |
|---|---|
| **Annotation** | One question you write for the image, plus its correct answer. |
| **Model** | The AI that tries to answer your question. |
| **MGA** (Model Generated Answer) | The answer the model gave. |
| **Rewrite Answer** | *Your* correct answer to the question. |
| **Stump** | To make the model answer wrongly. A good question "stumps" the model. |
| **Shadow test / Model Stump Check** | The platform asks the question to **5 models**. At least **3 must fail**, or the question is rejected. |
| **Judge findings** | Automatic checks shown when you click *Check my work*. They point out format problems. |
| **QC** | Quality Control, the first human reviewer. |
| **Audit** | A second human review after QC. |
| **SQS** | The score a reviewer gives your work, from 1 (bad) to 5 (perfect). **You are paid only for SQS 5.** |
| **Returned task** | A task a reviewer sent back to you with feedback. You must fix it; **you cannot skip it.** |

---

## 3. How one task works, step by step

1. **Open the task** in SuperAnnotate and look at the image carefully. Zoom in.
2. **Find a hard detail.** This is something small, easy to miss, or easy to misread
   (see section 7).
3. **Write the question** and choose its **Category** and **Question Type**.
4. **Write your Rewrite Answer** and check it against the image yourself.
5. **Run the model.**
   - If the model answers **correctly**, your question is too easy. Change it.
   - If the model answers **wrongly**, rate its answer thumbs-down and continue.
6. **Pass the Model Stump Check** (shadow test). At least 3 of 5 models must fail.
   If you see *"Your prompt must make at least 3 models fail"*, make the question harder.
7. **Click "Check my work"** and fix any judge findings (see section 8).
8. **Run Verify Submission** after your *last* model run, then submit.
9. **Wait for review:** QC, then Audit, then the client's own test, then payment.

---

## 4. The four fields you fill in

| Field | What to write | Example |
|---|---|---|
| **Annotator Question** | The question, ending with an answer-format sentence. | "...Answer with the letters in order, with no spaces (e.g., ABCD)." |
| **Category** | The one skill the question tests (section 5). Tick **exactly one**. | Visual Relation |
| **Question Type** | *Short answer* or *MCQ* (multiple choice). | Short answer |
| **Rewrite Answer** | Only the final answer, in exactly the format you asked for. | Octagon |

Two rules people often break:

- **Leave the Explanation field empty.** Anything written there caps your score at SQS 4.
- **The Rewrite Answer holds only the answer.** No notes, no brackets, nothing like
  "B (see feedback)".

---

## 5. The categories (skills)

Choose the skill that makes the question **hard**, not the subject of the image.
The image's file name sometimes hints at a category, but you are not bound by it.

| Category | The question asks... | Example idea |
|---|---|---|
| **Visual Localization** | *Where* something is. | "Give the row and column where the word KEYSTONE starts." |
| **Visual Relation** | Which line, arrow or label belongs to what; what touches or crosses what. | "Which object sits directly below the arch of string lights?" |
| **Fine-Grained Recognition** | Telling apart near-identical things by a small feature. | "What shape are the large rug motifs?" (octagon, not hexagon) |
| **Visual Attribute** | One object's visible property. | "What is printed on the small tag?" |
| **Visual Comparison** | The same property compared across a defined set. | "Which bar in the group is shortest?" |
| **Depth 3D Perception** | What is in front or behind, from the camera's view. | "Order these 4 objects from nearest to farthest." |
| **OCR** | Reading text exactly as printed. | "Transcribe the label under the arrow." (Answer: *Mitochondrium*) |
| **Context Integration** | Linking two separate regions of the image. | Matching a legend to a distant panel. |
| **Hallucination** | Whether something is really there (an absence check). | "If the house has a chimney, where is it? Otherwise answer Not present." |
| **Visual Counting** | How many. **Not accepted in Batch 61**, so do not use it. | — |

---

## 6. Rules you must follow

**About the question**

- Test **one** skill, with **one** correct answer that anyone can check in the image.
- The difficulty must be in **seeing**, not in thinking. No maths, no outside
  knowledge, no imagined viewpoints, no multi-step puzzles.
- Describe exactly which object or region you mean, so the question has only one reading.
- Don't give away the key observation in the question.
- **No Yes/No or True/False questions.**

**About the answer format**

- **Short answers are at most 5 words.**
- End the question with a format sentence that includes an **example in the same
  style as your answer**, e.g. `(e.g., Pentagon)` when your answer is `Octagon`.
  The example must **not** be the correct answer.
- **OCR is the exception:** don't give an example. Write
  "Answer with the text exactly as printed."
- **MCQ:** 2–5 options, labelled `A.` `B.` `C.` on separate lines, plus
  "Answer with a single letter (e.g., A)." The Rewrite Answer is just the letter.
- **No color as the answer.** You may use color to point at something
  ("the yellow curtain"), but the answer itself must not be a color.
- **Counting:** avoid it in Batch 61. If a question ever involves a count, say
  whether partly hidden items are included.

**About the workflow**

- You get **one question plus five revisions per task** (six questions in total).
- A **returned task cannot be skipped**. Keep revising it.
- You may use AI tools to help, but **every answer must be checked against the
  image yourself.**

---

## 7. How to write a question the model gets wrong

These patterns worked best in our own tasks:

**Use Short answer, not multiple choice.** Of 34 questions that stumped the
model, 33 were Short answer. With 3–4 options the model can often eliminate or
guess its way to the right one.

**What tends to work:**

- **A printed word that breaks expectations.** A diagram said *"Mitochondrium"*
  and the model "corrected" it to *Mitochondrion*.
- **The far end of a thin line.** Follow a line or arrow through clutter to the
  label at its end.
- **The odd item in a repeated pattern.** In two 8-cell bars, the highlighted
  cells sat in mirrored positions (3 and 6).
- **A long, exact trace.** Read 7 letters along a diagonal of a word-search grid;
  one slip and the answer is wrong.
- **Tiny, dense details.** Small text in a busy map, a small mark in a crowded figure.

**What tends to fail (the model gets it right):**

- Big, obvious objects, and plain chart reading such as which bar is tallest.
- Multiple-choice and left/right or front/back choices.
- Simple absence questions ("Is there a clock?"). Models usually answer
  "Not present" correctly.
- Clean, sharp photos with few small details. These are the hardest images to
  stump with.

**Build in a trap.** Put a lookalike next to the target, or pick something whose
real appearance contradicts what people expect, for example a lamp that looks
symmetrical but isn't.

---

## 8. Common rejections and how to fix them

These are real messages from our tasks.

| Message | What it means | Fix |
|---|---|---|
| **answer_format_validity**: missing example format | The final sentence has no `(e.g., ...)`. | Add an example in the same style as your answer. |
| **answer_format_validity**: exceeds 5-word limit | Your Rewrite Answer is too long. | Shorten it, e.g. "The shallow copper pan with the long handle (right side...)" → "Shallow copper pan". |
| **ontology_alignment**: more than one capability checked | Two categories are ticked. | Untick all but one. |
| **answer_correctness**: answer contains a note | The Rewrite Answer has extra text. | Leave only the answer ("B", not "B (see feedback)"). |
| **"Your prompt must make at least 3 models fail"** | Fewer than 3 of the 5 shadow models got it wrong. | Make the question harder: a smaller detail, a stronger trap, a longer exact answer. |
| **Trivial Questions** | The question is too easy. | Choose a harder detail. Changing Short answer to MCQ makes it *easier*, not harder. |
| **Ambiguous answer** | Several answers could be right (e.g. "rings" / "clips" / "hooks"). | Ask about something with exactly one correct name or value. |
| **Minimum Annotation Requirements** | The scope is too large, e.g. "find every word that crosses X". | Ask about **one** target, as in "Ask about one word". |
| **Counting returned** | The answer is a count. | Rework it into another skill: position, relation, shape, text. |

---

## 9. After you submit

Each stage is separate. Passing one does not mean the next one is done.

```
Verify Submission → QC review → Audit → Ready for delivery → Client test → Accepted → Paid
```

- **QC and Audit** give an SQS score. Only **SQS 5** gets paid.
- **The client test** asks the model your question many times. If the model is
  right **more than 40%** of the time, the question is rejected.
- **Task status** is shown in **SuperAnnotate**. *Handshake AI Shadow Tasks* is
  used for tracking and payment.

---

## 10. Where things are in this folder

```
Ginger/
├── README-Ginger-Project.md        ← this guide
├── AGENTS.md                       ← detailed working rules (for the assistant and power users)
├── 0.Hint from Slack/
│   ├── announcement.md             ← every Slack announcement, with dates
│   └── [INT] PerceptionBench Examples.pdf   ← teaching examples
├── dashboard/
│   ├── GUIDANCE.md                 ← the full rulebook, merged from all guides
│   └── (local dashboard app; see README.md)
├── history/
│   ├── README.md                   ← readable summary of every task and attempt
│   ├── tasks.json                  ← list of tasks and their images
│   └── events.jsonl                ← complete record of every attempt and result
├── <Annotator>/<number>/           ← task images, one folder per annotator and task
└── *.zip                           ← original saved copies of the official guides
```

If two sources disagree, the **newest** official update wins:
Slack announcements > December 3 guide > November 24 guide > knowledge check.

---

## 11. Checklist before you submit

- [ ] The answer is clearly visible in the image, and I checked it myself.
- [ ] The question tests **one** skill and has **one** correct answer.
- [ ] **Exactly one** category is ticked, and it is not Visual Counting.
- [ ] Question Type is right (Short answer or MCQ).
- [ ] The question ends with a format sentence and an `(e.g., ...)` example
      (no example for OCR).
- [ ] The Rewrite Answer is at most 5 words, with no notes or brackets.
- [ ] The answer is not a color, not Yes/No, and not a count.
- [ ] The model answered **wrongly**, and I rated its answer thumbs-down.
- [ ] The Model Stump Check passed (at least 3 of 5 models failed).
- [ ] The Explanation field is **empty**.
- [ ] I ran **Verify Submission** after my last model run.
