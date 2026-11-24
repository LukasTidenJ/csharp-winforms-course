# C# / .NET Framework / WinForms — crash course + lab track

Built for: **exam 9 December** (20 questions, multiple choice / multiple select, 60 % = 12/20 to pass), labs submitted **early December**.

Language rule: **explanations in Swedish terms, code identifiers in English.** The exam is written in Swedish, so you must recognise `undantag`, `egenskap`, `fält`, `arv`, `gränssnitt`, `heltal`, `flyttal`, `teckensträng`. But every identifier and API you type stays English.

---

## The rule of this course

> You will not be handed working solutions.

Labs are the practice ground, not the deliverable I write for you. The loop is:

1. I explain a concept, tightly, with an analogy and a tiny example.
2. You **predict** what code does before running it.
3. You do a small hands-on task.
4. I quiz you in exam format.
5. If you miss 2 or more, we re-teach the concept a different way. No advancing on shaky ground.

For labs: spec → **you write pseudocode** → I critique it → you build in small runnable increments → monkey-test checklist → review. I give API names, pitfalls, and "why this is wrong". Never a finished method.

---

## Schedule (real dates)

Today is **Tue 24 Nov 2026**. Exam **Wed 9 Dec**. That is 15 days, and the last 4 are pure exam drilling because labs land on 4 Dec.

| Date | Day | Focus | Artifact |
|---|---|---|---|
| 24 Nov | Tue | VS 2022 install, project anatomy, first form, 5 deliberate errors | `docs/00`, `docs/01` |
| 25 Nov | Wed | Types, conversion, `Parse`/`TryParse`, operators, integer division | `docs/02` |
| 26 Nov | Thu | Methods (`out`/`ref`/`params`), arrays, `List<T>`, `Random` | `docs/03` |
| 27 Nov | Fri | Classes, properties, encapsulation, inheritance, interfaces, `enum`/`struct` | `docs/04` |
| 28 Nov | Sat | Exceptions, strings, `StringBuilder` → **Lab 2 Lotto** | `docs/05`, `labs/lab2` |
| 29 Nov | Sun | **Lab 2 Calculator** state machine; WinForms events, `MessageBox` | `docs/06`, `docs/07` |
| 30 Nov | Mon | Layout, `DataGridView`, `TabControl`, dialogs → **Lab 3 Text editor** | `docs/07`, `docs/08`, `labs/lab3` |
| 1 Dec | Tue | File I/O, encoding, CSV escaping → **Lab 4 class diagram** | `docs/09`, `labs/lab4-design` |
| 2 Dec | Wed | **Lab 4 build**: product model, repository, two views, cart | `labs/lab4-design` |
| 3 Dec | Thu | **Lab 4 finish** + reports; **Lab 5 basics** | `labs/lab4-report` |
| 4 Dec | Fri | **Lab 5** (`HttpClient`, JSON, timer, chart) + documentation → **submit** | `docs/10`, `docs/11` |
| 5–6 Dec | Sat–Sun | Lab 5 v2/v3 if you want a higher grade; **Mock exam 1** | `exam/mock-1` |
| 7 Dec | Mon | **Mock exam 2**, weak-spot repair | `exam/weak-spots` |
| 8 Dec | Tue | **Mock exam 3**, cheat sheet, final recall | `exam/cheatsheet` |
| 9 Dec | Wed | **EXAM** | — |

If a day slips, the thing that gets cut is the *optional* lab version, never the mock exams. 12/20 is a low bar only if you have practised recognising traps.

---

## Files

```
docs/       the course book — read in order
labs/       per-lab plans, pseudocode skeletons, monkey-test checklists
exam/       quiz bank, mock exams, weak-spot ledger, cheat sheet
```

## Working folder on Windows

Clone to `C:\csharp-course`. Keep every lab project inside it (`C:\csharp-course\labs\...`). No paths with `å ä ö` and no spaces in folder names — you will spend an hour debugging a toolchain problem caused by a path, not by your code.

## Progress log

Tick these as you go. This is the only file you should edit freely.

- [ ] 00 Setup — Visual Studio opens, first WinForms window runs
- [ ] 01 Mental model — can name every generated file and say what it does
- [ ] 02 C# core 1 — types, conversion, operators, control flow
- [ ] 03 C# core 2 — methods, arrays, `List<T>`
- [ ] 04 OOP — classes, inheritance, interfaces
- [ ] 05 Exceptions & strings
- [ ] 06 WinForms basics
- [ ] 07 Events, layout, controls
- [ ] 08 Dialogs & validation
- [ ] 09 Files, encoding, CSV
- [ ] 10 Async, HTTP, JSON
- [ ] 11 Timers & charts
- [ ] Lab 2 Lotto
- [ ] Lab 2 Calculator
- [ ] Lab 3 Text editor
- [ ] Lab 4 Store
- [ ] Lab 5 Central warehouse
- [ ] Mock exam 1
- [ ] Mock exam 2
- [ ] Mock exam 3
