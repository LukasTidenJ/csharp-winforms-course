# 35-lesson rebuild — plan for lesson writers

This file is the contract for the lesson files in `lessons/`. Do not edit it unless you are the course owner.

## Why this exists

The old `docs/02`–`docs/15` briefs are deep but packed: one file often teaches six new ideas. A beginner needs **one idea per lesson**, a tiny example, one small exercise, and a complete solution. The new course is **35 lessons**, each 20–40 minutes. The old `docs/` remain as optional deep-dive reference; they are not the course path.

## Non-negotiable lesson shape

Every lesson file is `lessons/NN-slug.md` and starts:

```markdown
# NN — Short title

**Goal:** one sentence: what the student can do after this lesson.

**Before this:** `lessons/MM-slug.md` (or “nothing — start here”).

**Time:** 20–30 min.

---

## The idea

2–5 short paragraphs. One concept only. Define every new word in plain English.

## Type it

One small complete example, with comments. It must run, or be exact designer steps.

## Exercise — build it yourself

3–6 numbered steps. A small program or a precise designer task. Only concepts from this lesson and earlier lessons.

## Solution — compare after you finish

Complete code or exact steps. Comments explain **what** and **why**. If there is a designer part, include a control table first.

## Check yourself

1. One short question.
2. One short question.

**Key:** 1. … 2. …

**Next:** `lessons/NN+1-slug.md` — one line.
```

Optional at the very end:

```markdown
**Deep dive (optional):** `../docs/NN-…md`
```

Do **not** add a `## Summary` before `## The idea`; the lesson itself is the summary.

## Hard rules

- **No book required.** Never say “read the book pages”. The lesson is the textbook.
- **No deadlines.** Never mention dates or “due”.
- **One new idea per lesson.** Related syntax is fine; unrelated topics are not.
- **No forward references.** Do not use a concept before its lesson. If you need it, simplify the exercise.
- **Use .NET 8+ / C# 12 WinForms.** Plain Windows Forms App, not “(.NET Framework)”.
- **Code must be complete enough to type and run.** Include `using` lines only when needed.
- **Identifiers in English; UI text may be Swedish.** Keep control names consistent: `txtName`, `btnAdd`, `lblResult`, `lstItems`, `radSmall`, `chkStudent`, `cboChoice`, `dgvItems`.
- **Explain the “why”.** Every solution has inline comments and 3–8 “Why” bullets after the code.
- **Keep it short.** 70–130 lines per lesson. If it grows past that, cut an example, not the explanation.
- **No `var` before lesson 6; no LINQ before lesson 34; no classes before lesson 26** except the `Form` class the designer creates.
- **No `nameof`, `init`, records, switch expressions, ranges, `using var`, or nullable reference types.** This course teaches the book's classic C#.
- **No `async`, `HttpClient`, JSON, charts, or timers** except the optional lab notes.

## The 35 lessons and allowed concepts

| # | File | Title | New concept(s) | Allowed before this lesson |
|---:|---|---|---|---|
| 1 | `01-setup.md` | Install and run | VS 2022+, .NET 8+, new WinForms project, F5 | Nothing |
| 2 | `02-what-vs-generated.md` | What Visual Studio generated | `Form1.cs`, `Form1.Designer.cs`, `Program.cs`, build vs run | Lesson 1 |
| 3 | `03-form-label-button.md` | Form, Label, Button | design-time properties, `Text`, `Name`, layout | Lessons 1–2 |
| 4 | `04-textbox-input.md` | TextBox and input | `Text`, `Clear`, `Focus`, `ReadOnly`, `MaxLength` | Lessons 1–3 |
| 5 | `05-events.md` | Events and handlers | `Click`, handler signature, `sender`, `e`, `this.Close()` | Lessons 1–4 |
| 6 | `06-variables-types.md` | Variables and types | `int`, `double`, `decimal`, `string`, `bool`, declaration, assignment | Lessons 1–5 |
| 7 | `07-arithmetic.md` | Arithmetic | `+ - * / %`, integer division, precedence, `+` with strings | Lesson 6 |
| 8 | `08-parse-tryparse.md` | Parse and TryParse | `int.Parse`, `decimal.Parse`, `TryParse`, `out`, `FormatException` | Lesson 7 |
| 9 | `09-formatting.md` | Formatting output | interpolation, `ToString("N2"/"F2"/"C")`, `\n` | Lesson 8 |
| 10 | `10-fields-debugging.md` | Fields and debugging | field vs local, scope, breakpoint, F10/F11 | Lesson 9 |
| 11 | `11-if-else.md` | if / else | comparison operators, blocks, `else if` | Lesson 10 |
| 12 | `12-bool-logic.md` | bool logic | `&&`, `||`, `!`, short-circuit | Lesson 11 |
| 13 | `13-strings-compare.md` | Comparing and cleaning strings | `==`, `Equals`, `Trim`, `ToUpper`, `IsNullOrEmpty` | Lesson 12 |
| 14 | `14-switch.md` | switch | `case`, `break`, `default`, constant labels | Lesson 13 |
| 15 | `15-radio-check-list.md` | Radio, check, ComboBox, ListBox | grouping, `Checked`, `SelectedIndex`, `Items` | Lesson 14 |
| 16 | `16-while-do.md` | while and do-while | condition loop, post-test, `break`/`continue` | Lesson 15 |
| 17 | `17-for-random-load.md` | for, Random, Form_Load | counted loop, `Random.Next`, Load event | Lesson 16 |
| 18 | `18-methods.md` | Methods | `void`, return, parameters, arguments, one job per method | Lesson 17 |
| 19 | `19-ref-out-scope.md` | ref, out, scope | `ref`, `out`, local vs parameter scope | Lesson 18 |
| 20 | `20-arrays.md` | Arrays | declaration, `Length`, index, `foreach`, bounds | Lesson 19 |
| 21 | `21-lists.md` | Lists and algorithms | `List<T>`, `Add`, `Count`, `Sort`, sum/min/max/search | Lesson 20 |
| 22 | `22-files-dialogs.md` | Files and dialogs | `StreamWriter`, `StreamReader`, `using`, Open/SaveFileDialog | Lesson 21 |
| 23 | `23-string-basics.md` | String basics | `Length`, `Substring`, `IndexOf`, `Replace` | Lesson 22 |
| 24 | `24-split-join.md` | Split and join | `Split`, `Join`, `RemoveEmptyEntries`, word counting | Lesson 23 |
| 25 | `25-stringbuilder.md` | StringBuilder and capitalisation | `StringBuilder`, `Append`, sentence capitalisation | Lesson 24 |
| 26 | `26-struct-datetime.md` | struct and DateTime | value-type struct, `DateTime.Now`, `ToString("HH:mm")`, `TimeSpan` | Lesson 25 |
| 27 | `27-enum-dictionary.md` | enum and Dictionary | enum values, `Dictionary<K,V>`, `ContainsKey`, indexer | Lesson 26 |
| 28 | `28-classes-properties.md` | Classes and properties | class, object, field, property, `private`, `public`, static | Lesson 27 |
| 29 | `29-constructors-copy-aggregation.md` | Constructors, copy, aggregation | constructor, overloading, copy constructor, `Order`/`OrderLine` | Lesson 28 |
| 30 | `30-tostring-null-forms.md` | ToString, null, multiple forms | `override ToString`, `null`, `?.`, `??`, `ShowDialog` | Lesson 29 |
| 31 | `31-inheritance.md` | Inheritance | base class, `:`, `base(...)`, `virtual`/`override` | Lesson 30 |
| 32 | `32-polymorphism-abstract.md` | Polymorphism and abstract | base-typed list, abstract class, dynamic dispatch | Lesson 31 |
| 33 | `33-interfaces-extension.md` | Interfaces and extension methods | interface contract, `: IName`, `this` extension method | Lesson 32 |
| 34 | `34-delegates-linq.md` | Delegates, lambdas, LINQ | delegate, lambda, `Func`/`Action`, `Where/Select/OrderBy/Sum/GroupBy` | Lesson 33 |
| 35 | `35-database-capstone.md` | Database and capstone | DBMS, SQL `SELECT`, LocalDB, `DataGridView`, `DataTable`, ADO.NET | Lesson 34 |

## Lab checkpoints (do not write lab files here)

- After 5: Lab 0 HelloForm.
- After 11: Lab 1 Calculator.
- After 15: Lab 2 Quiz (new, decisions/controls only).
- After 21: Lab 3 Lotto (loops, Random, methods, arrays, lists).
- After 25: Lab 4 Text editor (files, strings).
- After 30: Lab 5 Store (classes, forms, files).
- After 35: Lab 6 Warehouse (inheritance, interfaces, LINQ; DB optional).

## Reference map (optional deep dives)

`01`→`docs/00`; `02`→`docs/01`; `03–05`→`docs/03`; `06–10`→`docs/04`; `11–15`→`docs/05`; `16–17`→`docs/06`; `18–19`→`docs/07`; `20–21`→`docs/08`; `22`→`docs/06`; `23–25`→`docs/09`; `26–27`→`docs/10`; `28–30`→`docs/11`/`docs/12`; `31–33`→`docs/13`; `34`→`docs/15`; `35`→`docs/14`.
