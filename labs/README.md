# Labs — order, rules, and how not to lose points

## Order (dependency order, not lab-number order)

| Lab | Programs | Needs from earlier | Target date |
|---|---|---|---|
| **Lab 2** | Lotto, Calculator | `docs/02`–`docs/07` | 28–29 Nov |
| **Lab 3** | Text editor | `docs/08`–`docs/09` (dialogs, files, dirty state) | 30 Nov |
| **Lab 4** | Store (affärssystem) | `docs/04` (OOP) + `docs/09` (CSV) + `docs/07` (two views) | 3 Dec |
| **Lab 5** | Store + central warehouse | Lab 4 code + `docs/10`–`docs/11` | 4 Dec |

Lab 4 cannot be built without OOP; Lab 5 cannot be built without Lab 4's product model. Do not start 5 on a broken 4.

---

## The rule

**You write the code. I critique it.**

Per lab, the loop is:

1. **Requirement extraction.** You read the lab text and produce a numbered checklist: every sentence in the spec that implies behaviour. Half of all lost points are requirements nobody wrote down.
2. **Pseudocode.** You write the structure — classes, fields, methods, and the order of operations in the event handlers — in plain language. No C# syntax required. I review this *before* you type C#.
3. **Incremental build.** Smallest runnable slice first, run it, then the next. Never 400 lines then F5.
4. **Monkey test.** You attack your own program using the checklist at the bottom of this file. Every failure becomes a fix, not a shrug.
5. **Review.** I read the code and ask you questions about it. If you cannot explain a line, it does not count as yours.

---

## What the grader actually checks (all labs, all versions)

- Targets **.NET Framework 4.6+** (use 4.7.2).
- Runs on **Swedish Windows**: no `InvariantCulture` accidents, no ANSI/UTF-8 mojibake, no `C:\Users\Lukas\...` hardcoded paths.
- **Does not crash** under monkey testing. Every risky operation inside `try/catch`, with a message a shop assistant understands.
- **Message boxes:** `MessageBox.Show`, with a `MessageBoxButtons` and `MessageBoxIcon` that fit the situation. Never "Error: Exception occurred".
- **UI conventions:** `TabIndex` in reading order, `AcceptButton`/`CancelButton` set, `&` mnemonics on menu items, no modal dialogs where inline validation would do, `Label` + `TextBox` pairs with sensible `MaxLength`.
- **No hardcoded paths:** `Application.StartupPath` for the CSV/DB file next to the `.exe`.

## Generic submission checklist

- [ ] Builds with 0 errors, 0 warnings that matter
- [ ] `bin/` and `obj/` **excluded** from the zip/repo
- [ ] Target framework verified in Project → Properties → Application
- [ ] Every `int.Parse` on user input replaced by `TryParse`
- [ ] Every file operation in `try/catch`
- [ ] Every numeric invariant (`> 0`, `<= 35`, `int.MaxValue`) enforced before use
- [ ] All dialogs have Swedish, specific text ("Ange ett tal mellan 1 och 35.", not "Fel.")
- [ ] Tab order walks the form left-to-right, top-to-bottom
- [ ] Tested with: empty input, letters in number fields, negative numbers, huge numbers, duplicate values, cancel on every dialog, closing mid-operation
- [ ] Lab report written (Lab 4 and Lab 5 require one; Lab 2 and 3 do not, but a short note on decisions helps)

## Monkey-test script (run it on every lab)

Empty input → letters → `-1` → `0` → `99999999999999999999` → duplicate entries → paste 5000 characters → click every button twice fast → press Enter repeatedly → press Escape → cancel every dialog → close the window mid-operation → resize the window to 200×100 px.
