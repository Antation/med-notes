# table-notes

**English** · [한국어](README.ko.md)

Give it lecture slides, a lecture transcript and past exam questions, and it makes **table notes that color-code what will be on the exam**.

![Example notes (made-up content)](docs/example.png)

> The content and exam numbers in the image are made up to show the layout.

## Colors

| Color | Meaning |
|---|---|
| 🔴 Red | On past exams, formative tests or quizzes. Tagged in small yellow text with `year-question` |
| 🔵 Blue | Explained out loud by the professor but not on the slides, including analogies |
| ⚫ Black | Everything else |
| ⚪ Gray | On the slides but skipped in the lecture |
| 🟢 Green | On past exams but in neither this year's slides nor the transcript |

After the notes, every past exam question for the unit is printed in full on a new page. The full rules are in [common.md](skills/table-notes/references/common.md) (Korean; Claude reads them and answers in your language).

## Subject templates

| Subject | File |
|---|---|
| Pathology | [pathology.md](skills/table-notes/references/subjects/pathology.md) |
| Pharmacology | [pharmacology.md](skills/table-notes/references/subjects/pharmacology.md) |
| Microbiology | [microbiology.md](skills/table-notes/references/subjects/microbiology.md) |

Other subjects use the common rules. Copy [`_template.md`](skills/table-notes/references/subjects/_template.md) to add one.

## Usage

Attach the slides (PDF, PPT or photos), the transcript and past exams, then ask:

```
Make notes for the lymphoma unit in pathology
```

- The result is a single HTML file. Print it from a browser for an A4 landscape PDF.
- Without a transcript it can't mark blue and gray; without past exams it makes the notes without red and green.
