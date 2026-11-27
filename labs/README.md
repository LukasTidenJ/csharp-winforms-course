# Labs — seven builds, no deadlines

The labs are where the exam is passed. Reading gives you the vocabulary; the lab gives you the reflexes. **You do not need the book to do a lab** — each lab names the `docs/NN` brief that teaches it, and the briefs contain everything the lab needs. The book's Programming Problems are listed as optional extra practice.

## Order

Do the labs in this order. The “Do after” column is the gate: if you have not read those docs, the lab will feel like guesswork.

| Lab | Build | Do after | Weight | Optional book grounding |
|---|---|---|---|---|
| **Lab 0** | HelloForm | `docs/00`–`docs/03` | First build — ungraded | Ch 2: *Latin Translator*, *Heads or Tails* |
| **Lab 1** | Calculator | `docs/02`–`docs/05` (radios are Ch 4) | Formative — hand in, not graded | Ch 3: *Tip, Tax, and Total*, *Celsius and Fahrenheit Converter* |
| **Lab 2** | Lotto | `docs/05`–`docs/08` | Pass/fail | Ch 5: *Random Number Guessing Game*, *Dice Simulator*; Ch 7: *Charge Account Validation*, *Slot Machine* |
| **Lab 3** | Text editor | `docs/06`, `docs/09` | Pass/fail | Ch 5: *Random Number File Writer/Reader*; Ch 8: *Word Counter*, *Sentence Capitalizer*, *Vowels and Consonants* |
| **Lab 4** | Store | `docs/10`–`docs/12` | Graded + **report** | Ch 10: *RetailItem Class*, *Employee Class*; Ch 11: *Playlist Application* |
| **Lab 5** | Warehouse | `docs/13`, `docs/15` | Optional, grade lift | Ch 12: *Ship, CruiseShip, CargoShip*, *String Extension Methods*, *Crypto Interface* |
| **Lab 6** | StudyTracker capstone | `docs/10`–`docs/15` | Optional, best exam practice | Ch 10 *Employee/RetailItem*, Ch 11 *Playlist*, Ch 15 *Unique Words* |

**Order matters:** Lab 0 teaches the form loop; Lab 1 adds arithmetic and radios; Lab 2 adds arrays/loops; Lab 3 adds files/strings; Lab 4 is the class-based main lab; Lab 5 is inheritance/polymorphism; Lab 6 combines everything with LINQ. Do not start Lab 5 on a broken Lab 4. Lab 5 also needs `docs/15` for its LINQ summary, and Lab 6 needs `docs/10`–`docs/15`; read those briefs before the lab — not after.

There are **no dates and no 23:59 deadlines** in this course. Finish the gate, build the lab, pass its acceptance list, then move on. If you want a deadline, set your own; the course will not impose one.

---

## The rule

**You write the code. The course critiques it.**

Per lab:

1. **Requirement extraction.** Turn the lab text into a numbered checklist — every sentence that implies behaviour. Half of all lost points are requirements nobody wrote down.
2. **Pseudocode.** Classes, fields, methods, and the order of operations in each event handler, in plain language. No C# needed. Review it *before* typing C#.
3. **Incremental build.** Smallest runnable slice → run → next slice. Never 400 lines then F5.
4. **Monkey test.** Attack your own program with the script at the bottom. Every failure becomes a fix.
5. **Explain.** If you cannot explain a line, it does not count as yours. The exam is exactly that conversation, written down.

---

## What is checked in every lab

- **.NET 8 or newer** (`net8.0-windows`, or `net10.0-windows`, with the **Windows Forms App** template — not “(.NET Framework)”). See `docs/00`.
- Runs on **Swedish Windows**: comma decimals accepted, `C`/`N2` formatting, no `InvariantCulture` accidents, no hardcoded `C:\Users\...` paths.
- **Does not crash** under monkey testing. Every risky operation in `try/catch` with a message a shop assistant understands.
- **Message boxes**: `MessageBox.Show` with fitting `MessageBoxButtons`/`MessageBoxIcon`. Never "Error: Exception occurred".
- **UI conventions**: `TabIndex` in reading order, `AcceptButton`/`CancelButton`, `&` mnemonics on menus, `MaxLength` on TextBoxes, labels that say what to type.
- **Files** next to the `.exe`: `Application.StartupPath`, never a relative path you did not verify.
- **No dead code**, no commented-out experiments, no `public` fields where a property belongs (Lab 4+).

## Submission

- One folder per lab: `HelloForm/`, `Lab1Calculator/`, `Lab2Lotto/`, ... containing the `.sln` and the project folder.
- Exclude `bin/` and `obj/`.
- Include `README.txt` with: your name, lab, date, how to run, known limitations (honest limitations do not lose marks; hidden ones do).
- Lab 4 and Lab 5 also include `report.md` (template at the end of each lab).

## Generic self-test before handing in

- [ ] Build: 0 errors; warnings read, not ignored
- [ ] `bin/`, `obj/` excluded
- [ ] Target framework verified
- [ ] Every `int.Parse`/`double.Parse` on user input replaced by `TryParse`
- [ ] Every file operation in `try/catch`
- [ ] Every numeric invariant enforced before use (`> 0`, `1–35`, `<= 100`)
- [ ] All messages in Swedish, specific ("Ange ett tal mellan 1 och 35.", not "Fel.")
- [ ] Tab order walks the form left-to-right, top-to-bottom
- [ ] Tested with: empty input, letters in number fields, negative numbers, huge numbers, duplicates, cancel on every dialog, close mid-operation

## Monkey-test script (run on every lab)

Empty input → letters → `-1` → `0` → `99999999999999999999` → duplicate entries → paste 5 000 characters → click every button twice fast → hold Enter → press Escape → cancel every dialog → close the window mid-operation → resize to 200×100 px.

If it survives that, it survives the grader.
