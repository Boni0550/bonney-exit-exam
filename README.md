# Management Exit Exam

A single-file mock exam app for Management / Business Management / Business Administration exit exam preparation.

Developed by **Bonney Bedada**, a Management student at Ambo University.

## How to use

1. Open `Management_Exit_Exam.html` in a modern browser (Chrome, Edge, Firefox, Safari), on desktop or phone.
2. No installation is needed. A downloaded copy of the file needs no internet connection. If you visit it as a hosted website, you need internet to load it.
3. Tap **Select exam**, choose your settings, then tap **Start Exam**.

## Pages

- **Home:** the **Select exam** and **About the exam** buttons, with an **About developer** footer and the Bonney logo.
- **Exam setup:** choose the question bank, number of questions, time and practice mode.
- **About the exam:** the question count for each paper and how the exam works.

## Features

- **Question banks (7 past papers)**
  - 2015 Management (Morning)
  - 2015 Management (Afternoon)
  - Yekatit 2016 Management
  - 2016 Business Management
  - Sene 14, 2016
  - Tir 2017
  - Sene 2, 2017
  - Or choose **All papers** to get a random mix.
- **Number of questions:** 30, 50, 100, 200, or All.
- **Timer:** defaults to 1 minute per question and can be changed. The exam auto-submits when time runs out.
- **Practice mode:** shows the correct answer right after you choose.
- **Question navigator:** jump to any question; answered, flagged, and current questions are marked.
- **Flag for review:** mark questions to come back to.
- **Submit at any time:** you can submit before answering every question. The app shows how many are unanswered and asks you to confirm.
- **Home button:** asks you to confirm before leaving an exam.
- **Results screen:** score, percentage, correct/wrong/unanswered counts, time used, and a full review with correct answers. Filter by All, Wrong, or Unanswered.
- **Retake** with one tap.
- Student-portal style design, responsive layout and automatic dark mode.

## Important note on answers

The source PDF did not include an answer key. The answers were worked out for this app.

22 answers in **2015 Management (Afternoon)** have since been corrected. The other answers have not all been verified, so please check them against your textbook or with your instructor, especially calculation questions.

## Editing the questions

Questions are stored in the `D` array inside the first `<script>` tag:

```
[paperIndex, questionNumber, "Question text", ["Option A", "Option B", "Option C", "Option D"], correctIndex]
```

- `paperIndex` is the position in the `P` array of paper names, starting at `0`.
- `correctIndex` is `0` for A, `1` for B, `2` for C, `3` for D.

To fix a wrong answer, change the last number of that question.

**Exception:** the 22 corrections are stored in the `FIX` list in a later `<script>` tag, and they override `D`. If a question from 2015 Management (Afternoon) is listed in `FIX`, change its value there.

## Notes

- Progress is not saved. Leaving the exam or closing the page resets it.
