# Starting Out with Visual C# — 14-day beginner track

Course built around **Gaddis, *Starting Out with Visual C#, 6th ed.*** (the PDF in `~/Downloads`).
Target: **exam Wed 9 Dec 2026** — 20 questions, multiple choice / multiple select, **12/20 = 60 % to pass**, written in Swedish.
Labs: graded targets unchanged — **Lotto 29 Nov, Text editor 30 Nov, Store 3 Dec, Warehouse 4 Dec** (optional). Calculator is an added formative checkpoint on 27 Nov. Exam drilling: 5–8 Dec.

This is not a tour of the C# language. It is the subset of C# + WinForms that the book teaches, that the labs need, and that the exam asks about. Everything else is deliberately cut.

The course is **read-then-build**: every chapter explains the idea first in plain language, then gives you a small program to build. The `docs/` files are your textbook; the book's pages are optional depth, not required reading.

---

## How to install and do the course

### 1. Install once (~60 minutes)

- **Windows 10/11**.
- **Visual Studio 2022 Community or newer** with the **.NET desktop development** workload and the **.NET 8 SDK or newer** (the workload installs one; .NET 10 is fine, and VS 2026 works too).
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
2. Create **`Lab1Calculator`** with the plain **Windows Forms App** template, framework **.NET 8 or newer** (`.NET 10` works; use `net10.0-windows`).
3. Put lab projects in `labs\` — one project per lab, not one project for the whole course.
4. Press **F5**. Then do `docs/00` §5–6: add a label and a button, cause the four deliberate errors, and fix them.
5. Read `docs/01`, then do its 20-minute mini-project. It explains every file Visual Studio generated and what F5 actually does.

### 4. Follow the daily loop — read first

The `docs/` files are your textbook. The book is optional; you never need it to follow a day. Every chapter brief starts with a **chapter summary**, then the explanation, then an exercise.

For each row in the schedule below:

1. **Read (20–30 min).** Open the day's `docs/NN` file. Read the **chapter summary** and the explanation sections. Do not skim past the code examples — type the short ones.
2. **Build (45–90 min).** Now do the **Exercise** at the end of the same brief. Run it. Break it. Fix it. The exercise assumes only what the brief just taught.
3. **Check (15 min).** Answer the brief's `Exam check` questions before looking at the key.
4. **Lab (90–150 min).** Build the lab milestone, or a slice of it.
5. **Tick** the progress log at the bottom only when you can do it without notes.

If the day collapses to 90 minutes: **read the chapter summary → do the exercise → one lab slice**. If you have 5 hours: read → exercise → lab → one optional book Programming Problem.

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

**If setup fails:** read the first error, not the last. Check that the project's `TargetFramework` is `net8.0-windows` (or `net10.0-windows`) and that you did **not** pick “Windows Forms App (.NET Framework)”. Then see `docs/00` §6 and `docs/01` §3. Never edit `Form1.Designer.cs` by hand.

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
| 1. Read | 20–30 min | The chapter summary + explanation in the doc. This is your textbook. |
| 2. Build | 45–90 min | The **Exercise** at the end of the same doc. Run it, break it, fix it. |
| 3. Check | 15 min | The doc's `Exam check`. Answer before the key. |
| 4. Lab | 90–150 min | Lab milestone, or the day's build. |

The book's pages appear in each doc under **Optional book reference** only. Use them when you want a second explanation of something that did not click — never as the day's starting point. The docs cover everything the exam asks.

---

## Schedule (real dates, same deadlines as before)

Plan anchor: **Thu 26 Nov 2026**. Exam **Wed 9 Dec**. Graded lab targets **29 Nov, 30 Nov, 3 Dec, 4 Dec** — unchanged from the previous plan. If you start on 27 Nov, do the 26 Nov build and the 27 Nov build in one sitting; the first deadline is still Lab 1 on 27 Nov.

| Date | Day | Build after reading (45–90 min) | Course doc | Lab milestone |
|---|---|---|---|---|
| 26 Nov | Thu | HelloForm: label, three buttons, `MessageBox`; break the event wiring and fix it | `00`, `01`, `02`, `03` | VS installs, Hello World runs |
| 27 Nov | Fri | Kvitto: parse three inputs, VAT, `ToString("C")`, then catch `FormatException` | `04` | **Lab 1 due 23:59** (formative) |
| 28 Nov | Sat | Prisberäknare (radios + `TryParse`) and Tärningsspelet (loop + `Random` + file) | `05`, `06` | Lab 2 assigned |
| 29 Nov | Sun | Refactor the calculator into methods; Statistik with `List<int>` | `07`, `08` | **Lab 2 due 23:59** |
| 30 Nov | Mon | Textverktyg: open/save, word/char/line count, find & replace | `09` | **Lab 3 due 23:59** |
| 1 Dec | Tue | Bokhandel: `struct`, `enum`, `Dictionary`, `DateTime` in one form | `10` | Lab 4 requirements |
| 2 Dec | Wed | `Product` class + form: properties, constructors, `List<Product>` | `11` | Lab 4 design + build |
| 3 Dec | Thu | Upgrade `Product`: `ToString`, clone, `Order` aggregate | `12` | **Lab 4 due 23:59** (main lab + report); Lab 5 assigned |
| 4 Dec | Fri | Ship/CruiseShip/CargoShip in one `List<Ship>`; interface + extension | `13` | **Lab 5 due 23:59** (optional; do `docs/13` on 3 Dec if attempting) |
| 5 Dec | Sat | LocalDB → `Products` table → `DataGridView` → Save | `14` | Consolidate; start Mock 1 |
| 6 Dec | Sun | LINQ drills on `List<Product>`: `Where`, `Select`, `GroupBy`, `Any` | `15` | **Mock 1** |
| 7 Dec | Mon | Rebuild every weak spot as a tiny running example | `exam/weak-spots` | **Mock 2**, fix every miss |
| 8 Dec | Tue | Rebuild the cheat sheet from memory; one last code recall | `exam/cheatsheet` | **Mock 3**, then stop |
| 9 Dec | Wed | — | — | **EXAM** |

**Triage if a day slips:** cut Lab 5 first, then the stretch goals in Lab 3/4. Never cut a mock exam. Never cut sleep before 9 Dec.

**Why the days are built this way:** the old plan started 24 Nov; this one anchors on 26 Nov. The two lost days come out of reading, never out of a lab deadline or a mock. Each day now starts with a short explanation you can read on GitHub, then a small program that makes the explanation stick. The book is optional depth; the docs are the required text.

---

## The framework decision (read once, then forget it)

Your professor requires **.NET 6 or newer**, so every project targets **.NET 8 or newer** — `net8.0-windows` is the reference target, and `net10.0-windows` works the same. Use whatever current SDK your Visual Studio offers. Create the plain **Windows Forms App** template, *not* “Windows Forms App (.NET Framework)”.

The book's Chapters 1–12 use the same kind of project (`net6.0-windows`), so its `Program.cs`, designer code, and `ApplicationConfiguration.Initialize()` match yours. Rule: **one template, .NET 8+, and never convert a project mid-lab.**

One real book difference: the book's **Ch 13 DataSet designer** and **Ch 15 LINQ to SQL** are .NET Framework-only. On .NET 8+ you do the same job with **ADO.NET (`Microsoft.Data.SqlClient`) + a `DataTable`**; `docs/14` gives the replacement, and the exam's SQL/DB concepts are unchanged. Everything else — including §11.6 `init` properties — works in both the book's .NET 6 project and your .NET 8+ project.

---

## Repo map

```
README.md                  this file: schedule, rules, progress
docs/00-setup…             Visual Studio, project anatomy, framework decision
docs/01-mental-model…      what is on screen, what F5 actually does
docs/02…15                 read-first briefs, one per chapter (Ch 14–15 share one): chapter
                           summary, explanation, exercise, traps, Swedish terms, exam questions + key
docs/16-swedish-terms…     the Swedish↔English vocabulary the exam uses
labs/README…               rules, grading checklist, monkey-test script
labs/lab1…lab5             five labs, in book order, with acceptance tests
exam/quiz-bank…            85 rapid-fire questions by chapter + keys
exam/mock-1…3              three 20-question mocks in Swedish, with keys
exam/cheatsheet…           the one page you rebuild on 8 Dec
exam/weak-spots…           every miss, one line, until it is fixed
```

Optional book page numbers are **printed page numbers**, matching the PDF's headers.

---

## What changed from the previous version

- The course is now **read-then-build**: every chapter opens with a plain-language summary and explanation, then a small exercise that uses only what you just read. The docs are the textbook; the book is optional.
- Each chapter keeps the book's order but adds a **chapter summary** and moves the exercise to the end. The optional book map stays at the bottom.
- **Deadlines kept**: graded labs 29 Nov, 30 Nov, 3 Dec, 4 Dec; exam 9 Dec. The schedule is re-anchored to 26 Nov, not 24 Nov. Lab 1 Calculator is an added formative checkpoint on 27 Nov, not a moved deadline.
- Labs now name **optional book practice** for extra reps, but every lab is self-contained: you never need the book to know what "good" looks like.
- Exam material expanded: **3 full mocks in Swedish**, an 85-question bank, a filled cheat sheet, and a weak-spot ledger. The old cheat sheet was empty by design; this one is written, with a blank recall version.
- Framework decision made explicit: **.NET 8+** (professor requires .NET 6+; .NET 10 is fine), with the book-vs-you database difference documented once.
- Dropped from the old plan: `HttpClient`, async/JSON, charts. None of it is in the book, and it is not where the 12/20 comes from. (The one `Timer` in Lab 3 is a WinForms control, not async code.)

---

## Progress log

Tick only when you can do it without notes. This is the only file you edit freely.

**Foundations**
- [ ] 00 Setup — VS opens, project targets .NET 8+, Hello World runs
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
