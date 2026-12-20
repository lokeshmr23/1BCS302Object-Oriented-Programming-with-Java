# 1BCS302 · Object Oriented Programming with Java — static website

A single, self-contained study page for **VTU 1BCS302 Object Oriented Programming
with Java** (Semester III, Scheme 2025, IPCC). Every course fact on it — credits,
hours, CIE/SEE split, COs, module topics, the eleven laboratory experiments, both
CIE rubrics and the 420→15 arithmetic — is quoted from the official 2025-scheme
syllabus, and the two things that are easy to misread (this PDF is *notes*, not
the textbook; the `[M]`/`[D]` questions come from an older course) are flagged on
the page instead of being smoothed over.

What is on it: **January 2027 walkthroughs for all five modules** in one shared
player with an M1–M5 playlist, the **50-question practice set with written
answers**, the five-module syllabus table with the Schildt & Coward chapters, the
CO table, the **seven e-resources** the syllabus prints, the **eleven prescribed
experiments** with the record and lab-test rubrics, and a study-time planner.

Same design system as the 1BCS303 / 1BCS304 / 1BCS305 pages — same tokens, same
components, same interactions. No build step, no framework, no dependencies
beyond Google Fonts.

**The page deliberately promises no lecture series.** This course publishes one
walkthrough per module and nothing else, so each module card carries its
walkthrough, its classroom slides and a tick-box that moves the progress bar
(5 walkthroughs, `0 / 5 watched`). There is also no "#resources" section: the
seven e-resources sit under Course Outcomes, the way the rest of the family does
it.

---

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire site — HTML, CSS and JS in one file (~163 KB) |
| `dr_lokesh_professor_new.png` | Profile photo used in the teacher section |
| `render.yaml` | Render Blueprint for a static deploy (`oop-1bcs302`) |
| `robots.txt` | Allows all crawlers |
| `.gitignore` | Local notes / OS files |

Nothing else is required. Open `index.html` in a browser and it works offline
(only the YouTube players and the Drive PDFs need a network).

---

## The documents this page is built from

| Document | What it is | How the page uses it |
| --- | --- | --- |
| `1BCS302.pdf` — the 1BCS302 syllabus | 4 pages (scanned): IPCC, 4 credits, 3:0:2, 42 theory + 28 practical hours (9+8+9+8+8), CO1–CO6, the 11 experiments, the 6-criterion record rubric, the 5-row lab test, CIE 50 / SEE 50 | Quoted verbatim in the course facts, the module table, the CO table and the Practical section |
| The VTU copy | Page **6** of the 59-page VTU 2025-scheme Semester-3 bundle at `vtu.ac.in` (1BCS303 is page 13, 1BCS304 page 18, 1BCS305 page 23) | The "Official syllabus — VTU, p. 6" button, deep-linked to that page |
| *Java: The Complete Reference* — Schildt & Coward, **13e** (McGraw-Hill, 2024) | The prescribed textbook | Named, with each module printing its own chapter numbers — **not** hosted |
| *Core Java Volume I* — Horstmann, **14e** (2026) · *Programming with Java* — Balagurusamy, **7e** (2024) | The two references the syllabus prints | Named in the course facts |
| *Complete Course & Laboratory Notes*, 78 pp — Dr. Lokesh M R | Five module chapters, all eleven experiments with captured `javac`/`java` sessions, a 30-question viva bank, the record rubric | The "Course & lab notes" button, and the lab section |
| Classroom deck, 57 slides | Part A theory, Part B the eleven experiments, Part C appendices | "Classroom slides (57)" — one link per module card and one in the facts panel |
| January 2027 Q&A, 50 questions, 13 pp | Independent practice material, module-tagged, written answers | The January 2027 section: five module ranges, PDF button |

---

## Labels — read this once

The course is **1BCS302, VTU 2025 scheme**: **IPCC, 4 credits, 3:0:2,
42 theory + 28 practical hours**, CIE 50 (25 theory + 25 practical) / SEE 50.
The **laboratory is CIE-only — there is no lab SEE.**

Four passing gates are printed and the page quotes all four: 10/25 in the CIE
theory component, 10/25 in the CIE practical component, 18/50 in the SEE, and
40/100 on CIE + SEE together.

Two things are kept honest on the page rather than hidden:

* the 78-page PDF on it is Dr. Lokesh's **own notes**, not the prescribed
  textbook — that is Schildt & Coward, 13th edition, named but not hosted;
* some practice questions are tagged `[M]` or `[D]` because they come from the
  older **BCS306A** papers (the earlier scheme's Java course). That course is
  named as a source — it is never presented as a 1BCS302 paper, and the question
  set is described as independent practice, **not** an official paper and not a
  prediction. The document itself states that no 1BCS302 2025-scheme SEE paper
  was verified.

---

## Content rules

* **Nothing is invented.** No 1BCS302 question paper is claimed. The eleven
  experiments are the syllabus' own wording, in its own order. The syllabus
  prints **no** theory question-paper pattern, and the page says so.
* **All five walkthroughs are live and embedded** — M1 `24g6lLiv30Y`,
  M2 `wltT2CfTskw`, M3 `92fweayiiQs`, M4 `8dTZFOfBV9k`, M5 `Zf5RBCVFmUQ` — with
  the channel's real titles, one shared player and an M1–M5 playlist.
* **No CO-to-module mapping** is claimed, because the syllabus prints none. The
  CO tags that do exist (in the rubric and in the practice questions) are
  attributed to those documents.
* **No lecture series is claimed.** One walkthrough per module, and the module
  card says so in those words.
* The record arithmetic is printed in full: ten experiment reports of 30 marks
  (six criteria × 5) plus a 120-mark micro project = 420, scaled to **15**; the
  3-hour lab test is 50 scaled to **10**; practical CIE = **25**.

---

## Sections

1. **Hero** — the Module 1 walkthrough player, the facts, and module chips that
   open the matching accordion item.
2. **Why** — what the page is built around.
3. **The series** — a five-module accordion (syllabus topics, Schildt chapters,
   walkthrough, classroom slides, tick-box progress), the course-facts panel, the
   one flag box, and the five-module syllabus table.
4. **January 2027** — the 50-question set with its module ranges, and the five
   in-page walkthrough players with an M1–M5 playlist.
5. **Practical work** — the IPCC laboratory: where it sits, the 11 experiments,
   the 420→15 table, the six-criterion record rubric and the five-row lab test.
6. **Study time planner** — days, hours per day, module selection, day-by-day
   schedule.
7. **Course outcomes** — CO1–CO6 verbatim plus the seven e-resources the syllabus
   prints (Oracle, dev.java, W3Schools, GeeksforGeeks, Infosys Springboard,
   HackerRank, NPTEL).
8. **Exam guide** — the printed assessment structure, what the syllabus does not
   print, a four-step routine and a final-week plan.
9. **Teacher**, **FAQ**, **start CTA**, **footer**.

---

## Editing

Everything lives in `oop302_data.py`; `build_oop302.py` turns it into
`oop-site/index.html`.

```bash
python3 build_oop302.py                                      # rebuild
python3 -m http.server 8213 --bind 0.0.0.0 --directory oop-site
python3 verify_oop302.py http://127.0.0.1:8213/index.html    # 305 checks
```

| You want to… | Change |
| --- | --- |
| Swap a walkthrough | edit the `JAN2027["videos"]` tuple — player, playlist and YouTube link follow |
| Replace the practice PDF | `JAN2027["pdf"]` |
| Update the question ranges | `JAN2027["ranges"]` |
| Replace the syllabus PDF | `SYLLABUS_PDF` |
| Replace the notes PDF / the deck | `NOTES_PDF`, `SLIDES_URL` |
| Point the official link elsewhere | `OFFICIAL_SYLLABUS` (currently `…34cscommsyll.pdf#page=6`) |
| Change an experiment | `LAB["programs"]` (eleven, syllabus order) |
| Change a rubric row | `LAB["rubric"]` (six criteria) or `LAB["test_rubric"]` (weights 2/1/3/2/2) |
| Change a CO | `OUTCOMES` |
| Change module topics / chapters | that module in `MODULES` |
| Fill the institution | search `[Add institution]` — two places |

---

## Licence / reuse

Teaching material for students. The videos are the channel's own; the syllabus,
the notes book, the deck and the practice PDF open from Google Drive; the
2025-scheme document is also linked at `vtu.ac.in` (page 6 of the Semester-3
bundle).
