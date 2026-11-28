# Labs — build after every five lessons

The lessons teach one idea at a time. The labs are where the ideas become reflexes. **You do not need the book** — every lab is self-contained and names the lessons that prepare it.

## Order

Do the labs in this order. The **Do after** column is the gate: if you have not done those lessons, the lab will feel like guesswork.

| Lab | Build | Do after | Weight |
|---|---|---|---|
| **Lab 0** | HelloForm | lessons 01–05 | First build — ungraded |
| **Lab 1** | Calculator | lessons 06–11 | Formative — hand in, not graded |
| **Lab 2** | Quiz | lessons 11–15 | Pass/fail |
| **Lab 3** | Lotto | lessons 16–21 | Pass/fail |
| **Lab 4** | Text editor | lessons 22–25 | Pass/fail |
| **Lab 5** | Store | lessons 22, 26–30 | Graded + **report** |
| **Lab 6** | Warehouse | lessons 31–35 | Optional, grade lift |
| **Lab 7** | StudyTracker capstone | lessons 26–35 | Optional, best exam practice |

**Order matters:** Lab 0 teaches the form/event loop; Lab 1 adds parsing and decisions; Lab 2 adds controls and branching; Lab 3 adds loops, `Random`, methods, arrays, and Lists; Lab 4 adds files and strings; Lab 5 is the class-based main lab; Lab 6 adds inheritance and LINQ; Lab 7 combines everything. Do not start Lab 6 on a broken Lab 5.

There are **no dates and no 23:59 deadlines**. Finish the gate, build the lab, pass its acceptance list, then move on. If you want a deadline, set your own.

---

## The rule

**You write the code first. The solution is for comparison, not copying.**

Per lab:

1. **Requirement extraction.** Turn the lab text into a numbered checklist — every sentence that implies behaviour.
2. **Pseudocode.** Controls, fields, and the order of each event handler, in plain language. No C# needed. Review it before typing.
3. **Incremental build.** Smallest runnable slice → run → next slice. Never 400 lines then F5.
4. **Monkey test.** Attack your own program with the script at the bottom. Every failure becomes a fix.
5. **Explain.** If you cannot explain a line, it does not count as yours. The exam is that conversation, written down.

---

## What is checked in every lab

- **.NET 8 or newer** (`net8.0-windows` or `net10.0-windows`, **Windows Forms App** — not “(.NET Framework)”). See lesson 01.
- Runs on **Swedish Windows**: comma decimals accepted, `C`/`N2` formatting, no hardcoded `C:\Users\...` paths.
- **Does not crash** under monkey testing. Risky operations have `try/catch` and a message a normal person understands.
- **Message boxes** have fitting `MessageBoxButtons`/`MessageBoxIcon`. Never “Error: Exception occurred”.
- **UI conventions**: `TabIndex` in reading order, `AcceptButton`/`CancelButton` where sensible, `MaxLength` on TextBoxes, labels that say what to type.
- **Files** use `Application.StartupPath` or a path chosen in a dialog, never a relative path you did not verify.
- **No dead code**, no commented-out experiments, no `public` fields where a property belongs (Lab 5+).

## Submission

- One folder per lab: `HelloForm/`, `Lab1Calculator/`, `Lab2Quiz/`, … containing the `.sln` and the project folder.
- Exclude `bin/` and `obj/`.
- Include `README.txt` with: your name, lab, how to run, known limitations (honest limitations do not lose marks; hidden ones do).
- Lab 5 and Lab 6 also include `report.md` (template at the end of each lab).

## Generic self-test

- [ ] Build: 0 errors; warnings read, not ignored
- [ ] `bin/`, `obj/` excluded
- [ ] Target framework verified
- [ ] Every `int.Parse`/`double.Parse` on user input replaced by `TryParse`
- [ ] Every file operation in `try/catch`
- [ ] Every numeric invariant enforced before use (`> 0`, `1–35`, `<= 100`)
- [ ] All messages in Swedish, specific (“Ange ett tal mellan 1 och 35.”, not “Fel.”)
- [ ] Tab order walks the form left-to-right, top-to-bottom
- [ ] Tested with: empty input, letters in number fields, negative numbers, huge numbers, duplicates, cancel on every dialog, close mid-operation

## Monkey-test script

Empty input → letters → `-1` → `0` → `99999999999999999999` → duplicate entries → paste 5 000 characters → click every button twice fast → hold Enter → press Escape → cancel every dialog → close the window mid-operation → resize to 200×100 px.

If it survives that, it survives the grader.

---

## Where to go next

After Lab 5: mocks and weak spots. After Lab 6: the exam. Lab 7 is optional but the best preparation for the programming questions.

- `exam/mock-1.md`
- `exam/mock-2.md`
- `exam/mock-3.md`
- `exam/weak-spots.md`
- `exam/cheatsheet.md`
