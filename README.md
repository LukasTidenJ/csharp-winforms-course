# Starting Out with Visual C# — a 35-lesson beginner course

This course teaches **just enough C# and Windows Forms to build small desktop programs** and pass the beginner exam. It is built around *Starting Out with Visual C#* (Gaddis, 6th ed.), but **you do not need the book**. Every lesson explains its one idea in plain language, gives you a small program to type, and ends with an exercise and a complete solution.

The course is deliberately split into **35 short lessons** instead of 16 packed chapters. One lesson should take **20–40 minutes**. If a lesson feels long, stop after the “Type it” example and come back — the exercise will still be there.

> **The rule:** you type the code first. The solution is for comparison, not copying. If you cannot explain a line, it is not yours yet.

---

## Start here

1. Install **Visual Studio 2022** (Community is fine) with the **.NET desktop development** workload, plus **Git**.
2. Install the **.NET 8 SDK** or newer. .NET 10 works too.
3. Clone the repo:
   ```bash
   git clone git@github.com:LukasTidenJ/csharp-winforms-course.git
   cd csharp-winforms-course
   ```
4. Open **`lessons/01-setup.md`** and follow it. Do not read ahead.
5. Create every project as a **Windows Forms App** (not “Windows Forms App (.NET Framework)”) with **.NET 8.0** or newer.
6. Keep projects in `labs/`: `labs/HelloForm`, `labs/Lab1Calculator`, and so on.

If setup fails, read the troubleshooting section at the end of lesson 01. Do not install SQL Server or anything else yet.

---

## How a lesson works

Every lesson has the same shape:

| Part | What you do |
|---|---|
| **The idea** | Read 2–5 short paragraphs. One new concept only. |
| **Type it** | Type the example yourself. Run it. Change one thing. |
| **Exercise** | Build a small program using only what you have learned. |
| **Solution** | Compare after you finish. Read the comments and the “Why” bullets. |
| **Check yourself** | Two quick questions with answers. |

Do not skip the typing. Reading code feels like learning; typing it is learning.

---

## The 35 lessons

### Part 1 — First contact (lessons 01–05)

| # | Lesson | You build |
|---|---|---|
| 01 | [Install and run](lessons/01-setup.md) | Your first WinForms project |
| 02 | [What Visual Studio generated](lessons/02-what-vs-generated.md) | A mental map of the project |
| 03 | [Form, Label, Button](lessons/03-form-label-button.md) | A small welcome card |
| 04 | [TextBox and input](lessons/04-textbox-input.md) | A name field |
| 05 | [Events and handlers](lessons/05-events.md) | A greeting, clear, and close |

**Checkpoint:** [Lab 0 — HelloForm](labs/lab0-helloform.md)

### Part 2 — Data and decisions (lessons 06–15)

| # | Lesson | You build |
|---|---|---|
| 06 | [Variables and types](lessons/06-variables-types.md) | A profile card |
| 07 | [Arithmetic](lessons/07-arithmetic.md) | A fixed-price receipt |
| 08 | [Parse and TryParse](lessons/08-parse-tryparse.md) | Add two numbers |
| 09 | [Formatting output](lessons/09-formatting.md) | A formatted receipt |
| 10 | [Fields and debugging](lessons/10-fields-debugging.md) | A click counter |
| 11 | [if / else](lessons/11-if-else.md) | An age-based price |
| 12 | [bool logic](lessons/12-bool-logic.md) | A discount checker |
| 13 | [Comparing and cleaning strings](lessons/13-strings-compare.md) | A login check |
| 14 | [switch](lessons/14-switch.md) | A small menu |
| 15 | [Radio, check, ComboBox, ListBox](lessons/15-radio-check-list.md) | An order form |

**Checkpoints:** [Lab 1 — Calculator](labs/lab1-calculator.md) after 11, [Lab 2 — Quiz](labs/lab2-quiz.md) after 15

### Part 3 — Repetition and collections (lessons 16–21)

| # | Lesson | You build |
|---|---|---|
| 16 | [while and do-while](lessons/16-while-do.md) | A countdown / sum |
| 17 | [for, Random, Form_Load](lessons/17-for-random-load.md) | A dice roller |
| 18 | [Methods](lessons/18-methods.md) | A calculator with methods |
| 19 | [ref, out, scope](lessons/19-ref-out-scope.md) | A swap and a `TryParse` helper |
| 20 | [Arrays](lessons/20-arrays.md) | Five scores |
| 21 | [Lists and algorithms](lessons/21-lists.md) | Statistics from a List |

**Checkpoint:** [Lab 3 — Lotto](labs/lab3-lotto.md)

### Part 4 — Text and files (lessons 22–25)

| # | Lesson | You build |
|---|---|---|
| 22 | [Files and dialogs](lessons/22-files-dialogs.md) | Save and load a note |
| 23 | [String basics](lessons/23-string-basics.md) | Initials and substrings |
| 24 | [Split and join](lessons/24-split-join.md) | Word statistics |
| 25 | [StringBuilder](lessons/25-stringbuilder.md) | A sentence capitaliser |

**Checkpoint:** [Lab 4 — Text editor](labs/lab4-text-editor.md)

### Part 5 — Objects (lessons 26–30)

| # | Lesson | You build |
|---|---|---|
| 26 | [struct and DateTime](lessons/26-struct-datetime.md) | A timestamped note |
| 27 | [enum and Dictionary](lessons/27-enum-dictionary.md) | A category counter |
| 28 | [Classes and properties](lessons/28-classes-properties.md) | A `Product` class |
| 29 | [Constructors, copy, aggregation](lessons/29-constructors-copy-aggregation.md) | An order with lines |
| 30 | [ToString, null, multiple forms](lessons/30-tostring-null-forms.md) | A product list + About form |

**Checkpoint:** [Lab 5 — Store](labs/lab5-store.md)

### Part 6 — Inheritance and queries (lessons 31–35)

| # | Lesson | You build |
|---|---|---|
| 31 | [Inheritance](lessons/31-inheritance.md) | Employee and Manager |
| 32 | [Polymorphism and abstract](lessons/32-polymorphism-abstract.md) | A list of shapes |
| 33 | [Interfaces and extension methods](lessons/33-interfaces-extension.md) | A printable contract |
| 34 | [Delegates, lambdas, LINQ](lessons/34-delegates-linq.md) | Filter and sort products |
| 35 | [Database and capstone](lessons/35-database-capstone.md) | Products in a `DataGridView` |

**Checkpoint:** [Lab 6 — Warehouse](labs/lab6-warehouse.md) · optional [Lab 7 — StudyTracker](labs/lab7-capstone.md)

---

## If you get stuck

1. **Re-read the lesson’s “The idea” section.** Slowly, out loud.
2. **Compare your code with the solution line by line.** Do not copy; find the first difference.
3. **Run the smallest possible version.** Delete code until it runs, then add one line at a time.
4. **Use the debugger:** click the margin to make a red dot, press **F5**, then **F10** to step one line at a time. Hover over variables.
5. **Ask the error message.** `CS0103` means a name does not exist; `CS0029` means a type cannot be assigned; `CS1002` means a missing `;`.
6. **Take a break.** A 20-minute walk fixes more bugs than an hour of staring.

Do not jump to the old `docs/` unless a lesson points there. Those files are a deep-dive reference and are much denser on purpose.

---

## The labs

There are **eight builds**, one after roughly every five lessons. They are the exam preparation; the lessons are the vocabulary.

| Lab | Build | After |
|---|---|---|
| 0 | [HelloForm](labs/lab0-helloform.md) | lessons 01–05 |
| 1 | [Calculator](labs/lab1-calculator.md) | lessons 06–11 |
| 2 | [Quiz](labs/lab2-quiz.md) | lessons 11–15 |
| 3 | [Lotto](labs/lab3-lotto.md) | lessons 16–21 |
| 4 | [Text editor](labs/lab4-text-editor.md) | lessons 22–25 |
| 5 | [Store](labs/lab5-store.md) | lessons 22, 26–30 |
| 6 | [Warehouse](labs/lab6-warehouse.md) | lessons 31–35 |
| 7 | [StudyTracker](labs/lab7-capstone.md) | lessons 26–35 |

No deadlines. Finish the gate, build the lab, pass the acceptance list, then move on. See [`labs/README.md`](labs/README.md) for the rules, submission checklist, and monkey test.

---

## Exam preparation

After Lab 5:

1. Do [`exam/mock-1.md`](exam/mock-1.md) with a timer. Mark it with the key.
2. Read [`exam/weak-spots.md`](exam/weak-spots.md). Tick only what you can explain without notes.
3. Do mock 2, then mock 3. Repeat the questions you missed.
4. Use [`exam/cheatsheet.md`](exam/cheatsheet.md) for the one-page reference. Cover the answers and reproduce the blank page from memory.
5. [`exam/quiz-bank.md`](exam/quiz-bank.md) has 85 questions with explanations.

Prefer video? See [`VIDEOS.md`](VIDEOS.md) for optional Microsoft Learn and YouTube links. The real exam is in Swedish. The lessons teach the English terms because the book and the compiler use them; [`docs/16-swedish-terms.md`](docs/16-swedish-terms.md) maps them to the Swedish exam words.

---

## Reference library (optional)

The old `docs/02`–`docs/15` files are still here. They are **deep dives**, not the course path. Use one only when a lesson says “Deep dive” or when you want a second explanation of the same topic. They are intentionally denser and assume you already did the lesson.

- `docs/00` — setup and the IDE
- `docs/01` — mental model
- `docs/02`–`docs/15` — chapter deep dives
- `docs/16` — Swedish exam vocabulary

You never need to read the textbook. The lessons are the textbook.

---

## What changed in this version

- Split 16 packed chapters into **35 short lessons**, each with one idea, real code, an exercise, and a complete solution.
- Every lesson uses only concepts already taught; **no forward references**.
- Added **Lab 0 (HelloForm)** and **Lab 2 (Quiz)**; renumbered the rest so labs follow the lessons.
- Removed every deadline and date. The course is self-paced.
- .NET 8+ (including .NET 10) with the modern **Windows Forms App** template.
- Kept the old `docs/` as optional deep dives.
