# Starting Out with Visual C# — 14-day beginner track

Course built around **Gaddis, *Starting Out with Visual C#, 6th ed.*** (the PDF in `~/Downloads`).
Target: **exam Wed 9 Dec 2026** — 20 questions, multiple choice / multiple select, **12/20 = 60 % to pass**, written in Swedish.
Labs: graded targets unchanged — **Lotto 29 Nov, Text editor 30 Nov, Store 3 Dec, Warehouse 4 Dec** (optional). Calculator is an added formative checkpoint on 27 Nov. Exam drilling: 5–8 Dec.

This is not a tour of the C# language. It is the subset of C# + WinForms that the book teaches, that the labs need, and that the exam asks about. Everything else is deliberately cut.

---

## How to install and do the course

### 1. Install once (~60 minutes)

- **Windows 10/11**.
- **Visual Studio 2022 Community** with the **.NET desktop development** workload and the **.NET 8 SDK** (the workload installs it).
- **Git for Windows**.
- **SQL Server Express LocalDB** only when you reach Ch 13; `docs/14` shows how to check and install it.
- No Node, Python, or extra SDKs are needed.

### 2. Get the repo

```bash
git clone git@github.com:LukasTidenJ/csharp-winforms-course.git
cd csharp-winforms-course
```

If you do not use SSH, copy the HTTPS clone URL from the repository page. The course itself is Markdown — Visual Studio, VS Code, or any editor can read it.

### 3. Make your first project

1. Follow `docs/00` from §1.
2. Create **`Lab1Calculator`** with the plain **Windows Forms App** template, framework **.NET 8**.
3. Put lab projects in `labs\` — one project per lab, not one project for the whole course.
4. Press **F5**. Then do `docs/00` §5–6: add a label and a button, cause the four deliberate errors, and fix them.
5. Read `docs/01` once. It explains every file Visual Studio generated and what F5 actually does.

### 4. Follow the daily loop

For each row in the schedule below:

1. **Read** only the book pages listed for that day.
2. **Read** the matching `docs/NN` brief.
3. **Answer** its `Exam check` questions before looking at the key.
4. **Build** the lab milestone or the day's 20-minute drill.
5. **Tick** the progress log at the bottom only when you can do it without notes.

If the day collapses to 90 minutes: brief → drill → code. Do not try to read the book cover to cover; the schedule is the map.

### 5. Do the labs

- One project per lab: `Lab1Calculator`, `Lab2Lotto`, `Lab3TextEditor`, `Lab4Store`, `Lab5Warehouse`.
- Read the lab file and turn it into a numbered requirements list **before** typing C#.
- Hand in the project folder **without** `bin\` and `obj\`, plus a `README.txt`. Lab 4 and Lab 5 also need `report.md`.
- Rules, deadlines, and the monkey-test script: `labs/README.md`.

### 6. Prepare for the exam

- Do **Mock 1, 2, 3** in order. Each is 20 questions in Swedish, 25 minutes, pass = 12/20.
- After every mock, write each miss in `exam/weak-spots.md` and fix that concept the same day.
- On 8 Dec, rebuild `exam/cheatsheet.md` from memory; use the filled version only to check yourself.
- **Exam: Wednesday 9 December 2026.**

**If setup fails:** read the first error, not the last. Check that the project's `TargetFramework` is `net8.0-windows` and that you did **not** pick “Windows Forms App (.NET Framework)”. Then see `docs/00` §6 and `docs/01` §3. Never edit `Form1.Designer.cs` by hand.

---

## The one rule

> **You write the code. I never hand you a finished method.**

Every lab follows the same loop:

1. **Requirements** — you turn the lab text into a numbered checklist.
2. **Pseudocode** — classes, fields, methods, event-handler order. Plain language.
3. **Incremental build** — smallest runnable slice, run it, next slice. Never 400 lines then F5.
4. **Monkey test** — you attack your own program with the checklist in `labs/README.md`.
5. **Review** — if you cannot explain a line, it is not yours yet.

---

## How each day works

| Step | Time | What |
|---|---|---|
| 1. Read | 60–90 min | The **exact book pages** listed for the day. Not the whole chapter. |
| 2. Brief | 20 min | The matching `docs/` file: rules, traps, Swedish terms, code idioms. |
| 3. Drill | 30 min | the exam-format questions at the end of the brief. Answer before the key. |
| 4. Build | 90–150 min | Lab milestone, or the day's 20-minute exercise. |

If you only have 90 minutes: read the brief, do the drill, write the code. Skip the book pages — the brief is written to survive that, the book is not. If you have 5 hours: book + brief + drill + build + one book Programming Problem.

---

## Schedule (real dates, same deadlines as before)

Today is **Thu 26 Nov 2026**. Exam **Wed 9 Dec**. Graded lab targets **29 Nov, 30 Nov, 3 Dec, 4 Dec** — unchanged from the previous plan.

| Date | Day | Book (printed pages) | Course doc | Lab milestone |
|---|---|---|---|---|
| 26 Nov | Thu | Ch 1 §1.3–1.4, §1.7 (pp. 6–17, 23–26); Ch 2 §2.1–2.5, §2.8–2.10 (pp. 51–87, 101–106) | `00`, `01`, `02`, `03` | VS installs, Hello World runs |
| 27 Nov | Fri | Ch 3 §3.1–3.7, §3.9–3.10 (pp. 115–163, 164–173) | `04` | **Lab 1 due 23:59** (formative) |
| 28 Nov | Sat | Ch 4 all (pp. 199–269); Ch 5 §5.1–5.5, §5.7–5.8 (pp. 271–322, 323–335) | `05`, `06` | Lab 2 assigned |
| 29 Nov | Sun | Ch 6 all (pp. 339–389); Ch 7 §7.1–7.9 (pp. 391–459) | `07`, `08` | **Lab 2 due 23:59** |
| 30 Nov | Mon | Ch 8 §8.1–8.7 (pp. 473–524) | `09` | **Lab 3 due 23:59** |
| 1 Dec | Tue | Ch 9 all (pp. 537–602) | `10` | Lab 4 requirements; design after Ch 10 |
| 2 Dec | Wed | Ch 10 §10.1–10.9 (pp. 605–684) | `11` | Lab 4 design + build |
| 3 Dec | Thu | Ch 11 all (pp. 685–743) | `12` | **Lab 4 due 23:59** (main lab + report); Lab 5 assigned |
| 4 Dec | Fri | Ch 12 all (pp. 745–807) | `13` | **Lab 5 due 23:59** (optional; read Ch 12 on 3 Dec if attempting) |
| 5 Dec | Sat | Ch 13 §13.1–13.4, §13.7 (pp. 809–831, 853–884) | `14` | Consolidate; start Mock 1 |
| 6 Dec | Sun | Ch 14–15 skim (pp. 885–980) | `15` | **Mock 1** |
| 7 Dec | Mon | Nothing new — repair only | `exam/weak-spots` | **Mock 2**, fix every miss |
| 8 Dec | Tue | Cheat sheet + recall | `exam/cheatsheet` | **Mock 3**, then stop |
| 9 Dec | Wed | — | — | **EXAM** |

**Triage if a day slips:** cut Lab 5 first, then the stretch goals in Lab 3/4. Never cut a mock exam. Never cut sleep before 9 Dec.

**Why the reading is compressed:** the old plan started 24 Nov; today is 26 Nov. The two lost days come out of book reading — brief first, book pages second — never out of a lab deadline or a mock. On two-chapter days, read the briefs and the listed pages, skip the rest of the chapters.

---

## The framework decision (read once, then forget it)

Your professor requires **.NET 6 or newer**, so every project in this course targets **.NET 8** (`net8.0-windows`) — a current LTS supported by Visual Studio 2022. Create the plain **Windows Forms App** template, *not* “Windows Forms App (.NET Framework)”.

The book's Chapters 1–12 use the same kind of project (`net6.0-windows`), so its `Program.cs`, designer code, and `ApplicationConfiguration.Initialize()` match yours. Rule: **one template, .NET 8, and never convert a project mid-lab.**

One real book difference: the book's **Ch 13 DataSet designer** and **Ch 15 LINQ to SQL** are .NET Framework-only. On .NET 8 you do the same job with **ADO.NET (`Microsoft.Data.SqlClient`) + a `DataTable`**; `docs/14` gives the replacement, and the exam's SQL/DB concepts are unchanged. Everything else — including §11.6 `init` properties — works in both the book's .NET 6 project and your .NET 8 project.

---

## Repo map

```
README.md                  this file: schedule, rules, progress
docs/00-setup…             Visual Studio, project anatomy, framework decision
docs/01-mental-model…      what is on screen, what F5 actually does
docs/02…15                 book briefs, one per chapter (Ch 14–15 share one): read/skip map, rules,
                           traps, Swedish terms, exam questions + key
docs/16-swedish-terms…     the Swedish↔English vocabulary the exam uses
labs/README…               rules, grading checklist, monkey-test script
labs/lab1…lab5             five labs, in book order, with acceptance tests
exam/quiz-bank…            85 rapid-fire questions by chapter + keys
exam/mock-1…3              three 20-question mocks in Swedish, with keys
exam/cheatsheet…           the one page you rebuild on 8 Dec
exam/weak-spots…           every miss, one line, until it is fixed
```

Book page numbers everywhere are **printed page numbers**, matching the PDF's headers.

---

## What changed from the previous version

- The course now **follows the book's chapter order and page numbers** instead of an invented topic order.
- Each chapter has a **brief with a read/skip map** — the old docs were written from scratch and did not tell you what to read in the book.
- **Deadlines kept**: graded labs 29 Nov, 30 Nov, 3 Dec, 4 Dec; exam 9 Dec. The schedule is re-anchored to today (26 Nov), not 24 Nov. Lab 1 Calculator is an added formative checkpoint on 27 Nov, not a moved deadline.
- Labs are now **book-grounded**: every lab names the book Programming Problems to practise from, so you are never guessing what "good" looks like.
- Exam material expanded: **3 full mocks in Swedish**, an 85-question bank, a filled cheat sheet, and a weak-spot ledger. The old cheat sheet was empty by design; this one is written, with a blank recall version.
- Framework decision made explicit: **.NET 8** (professor requires .NET 6+), with the book-vs-you database difference documented once.
- Dropped from the old plan: `HttpClient`, async/JSON, charts. None of it is in the book, and it is not where the 12/20 comes from. (The one `Timer` in Lab 3 is a WinForms control, not async code.)

---

## Progress log

Tick only when you can do it without notes. This is the only file you edit freely.

**Foundations**
- [ ] 00 Setup — VS opens, project targets .NET 8, Hello World runs
- [ ] 01 Mental model — can name every generated file and explain F5
- [ ] 02 Ch 1 — can explain IL/CLR, binary, compile vs runtime error

**Core C# (book Ch 2–8)**
- [ ] 03 Ch 2 — form, controls, event handler, `this.Close()`
- [ ] 04 Ch 3 — types, Parse/TryParse, integer division, `ToString("N2")`, try/catch, fields
- [ ] 05 Ch 4 — if/else-if, `&&`/`||` short-circuit, `TryParse`, switch, radio/check/list
- [ ] 06 Ch 5 — while/for/do-while, `++` prefix/postfix, files, dialogs, `Random`, Load
- [ ] 07 Ch 6 — void/value-returning methods, value vs `ref`/`out`, scope
- [ ] 08 Ch 7 — arrays, bounds, `Length`, reference semantics, 2-D, `List<T>`, sort/search

**Objects and data (book Ch 9–12)**
- [ ] 09 Ch 8 — interpolation, `Substring`, `IndexOf`, `Split`, `StringBuilder`, immutability
- [ ] 10 Ch 9 — struct vs class, `DateTime`, `enum`, `Dictionary`, tuples
- [ ] 11 Ch 10 — class, field, property, constructor, overloading, static, multiple forms
- [ ] 12 Ch 11 — `ToString`, `null`, `this`, copy constructor, aggregation, immutability
- [ ] 13 Ch 12 — inheritance, `virtual`/`override`, abstract, interface, extension methods
- [ ] 14 Ch 13 — DBMS, table/row/column, `DataGridView`, basic `SELECT`
- [ ] 15 Ch 14–15 — delegate, lambda, `Func`/`Action`, LINQ query vs method syntax

**Labs**
- [ ] Lab 1 Calculator
- [ ] Lab 2 Lotto
- [ ] Lab 3 Text editor
- [ ] Lab 4 Store (main)
- [ ] Lab 5 Warehouse (optional)

**Exam**
- [ ] Mock 1 — score: ___ / 20
- [ ] Mock 2 — score: ___ / 20
- [ ] Mock 3 — score: ___ / 20
- [ ] Weak-spot list empty (every entry explained out loud)
- [ ] Cheat sheet rebuilt from memory
