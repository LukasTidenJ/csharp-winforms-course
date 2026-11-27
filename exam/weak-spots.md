# Weak spots

One line per missed question or concept. Review this file before every mock, and again on the morning of the exam. Nothing leaves the list until you can explain it out loud, in one sentence, without notes.

Format: `date — topic — what I got wrong — the one-sentence fix`

---

## How to use it

1. After a quiz chapter or a mock, write **one line per miss**, not per question. Three questions about `ref` vs `out` is one line.
2. Write the **fix as a rule you can apply**, not as "read again". Bad: "arrays". Good: "`int[] b = a` aliases — copy with `(int[])a.Clone()` when independence is needed."
3. Re-test the fix after 24 hours and after a week. Two correct recalls → move to **Closed**.
4. Before the exam, read only this file and `exam/cheatsheet.md`.

---

## High-risk list (check yourself on these first)

These are the concepts students most often *think* they know. If any line makes you hesitate, add it to the Open table.

- [ ] `int / int` truncates; `7 / 2 == 3`, but `7 / 2.0 == 3.5`.
- [ ] `=` vs `==`: `if (x = 5)` is a compile error (int cannot convert to bool); `if (flag = true)` compiles and is always true. Both are bugs.
- [ ] `&&` short-circuits; `&` does not. `name != null && name.Length > 0` is safe in that order.
- [ ] `x++` vs `++x` in an expression (`b = a++` vs `b = ++a`).
- [ ] `ref` must be assigned by the caller; `out` must be assigned by the callee.
- [ ] Value parameter copies; array/`List` parameter shares contents; reassigning the parameter is local.
- [ ] Array `Length` vs `List.Count` vs LINQ `Count()`.
- [ ] `a[5]` on `new int[5]` throws `IndexOutOfRangeException` (indices 0–4).
- [ ] `int[] b = a;` aliases; `Clone()`/`ToArray()` copies.
- [ ] Removing from a `List` inside `foreach` throws `InvalidOperationException`.
- [ ] `string` is immutable: `s.ToUpper();` alone does nothing.
- [ ] `Substring(start, length)` — second argument is **length**, not end index.
- [ ] `@` verbatim vs `$` interpolation vs both (`$@"..."`).
- [ ] `struct` copies on assignment; a `struct` in a `List` cannot be mutated via `list[0].X = ...`.
- [ ] `DateTime.AddDays` returns a new value; the original is unchanged.
- [ ] `default(enum)` is 0 — the first member if none is assigned.
- [ ] Dictionary indexer throws on a missing key; `TryGetValue` does not.
- [ ] Declaring any constructor removes the implicit parameterless constructor (classes).
- [ ] Property vs field vs local: scope, validation, `value` keyword.
- [ ] `static` = one per class; static methods cannot touch instance fields or `this`.
- [ ] `Show()` modeless vs `ShowDialog()` modal + `DialogResult`.
- [ ] `virtual`/`override` (runtime dispatch) vs `new` (hiding).
- [ ] `abstract` cannot be instantiated; abstract members must be overridden.
- [ ] Interface: no instance fields, members implicitly public, multiple interfaces allowed.
- [ ] Copy constructor: shallow shares a `List`; deep copies it.
- [ ] `?.` and `??`: `p?.Name ?? "saknas"`.
- [ ] Deferred LINQ: nothing executes until `foreach`/`ToList`/`Count`.
- [ ] `First()` throws, `FirstOrDefault()` returns default.
- [ ] `OrderBy` returns a new sequence; `List.Sort` sorts in place.
- [ ] SQL strings use single quotes; `IS NULL`; `ORDER BY` last.
- [ ] `DataGridView` edits are only in the bound `DataTable` until `adapter.Update(table)` runs (`SqlCommandBuilder` creates the SQL; the book's `UpdateAll` is .NET Framework-only).

---

## Open

| Date | Topic | What went wrong | Fix (one sentence) |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## Closed

| Date closed | Topic | Now I can explain |
|---|---|---|
| | | |
| | | |

---

## Patterns to watch for in yourself

- **"I understood it when I read it."** → You understood the *example*. Close the book and write the rule. If you cannot, it is open.
- **Same trap twice.** → The fix is too vague. Rewrite it as a code snippet you can reproduce.
- **Only easy questions right.** → Do the last three questions of each chapter's `Exam check`; they are the discriminators.
- **Slow tracing.** → Write the variable values line by line on paper. Speed comes from the habit, not from guessing.
