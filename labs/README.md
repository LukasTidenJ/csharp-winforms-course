# Labs — five builds, one week and a half

The labs are where the exam is passed. Reading gives you the vocabulary; the lab gives you the reflexes. **You do not need the book to do a lab** — each lab names the `docs/NN` brief that teaches it, and the briefs contain everything the lab needs. The book's Programming Problems are listed as optional extra practice.

## Calendar

| Lab | Build | Optional book grounding | Docs you need | Due (23:59) | Weight |
|---|---|---|---|---|---|
| **Lab 1** | Calculator | Ch 3 Programming Problems: *Tip, Tax, and Total* (p. 194), *Celsius and Fahrenheit Converter* (p. 195) | `docs/02`–`docs/04` | **Fri 27 Nov** | Formative — must be handed in, not graded |
| **Lab 2** | Lotto | Ch 5: *Random Number Guessing Game* (p. 337), *Dice Simulator* (p. 337); Ch 7: *Charge Account Validation* (p. 469), *Slot Machine* (p. 471) | `docs/05`–`docs/08` | **Sun 29 Nov** | Pass/fail |
| **Lab 3** | Text editor | Ch 5: *Random Number File Writer/Reader* (p. 338); Ch 8: *Word Counter* (p. 534), *Sentence Capitalizer* (p. 534), *Vowels and Consonants* (p. 535) | `docs/06`, `docs/09` | **Mon 30 Nov** | Pass/fail |
| **Lab 4** | Store | Ch 10: *RetailItem Class* (p. 683), *Employee Class* (p. 682); Ch 11: *Playlist Application* (p. 743) | `docs/10`–`docs/12` | **Thu 3 Dec** | Graded + **report** |
| **Lab 5** | Warehouse | Ch 12: *Ship, CruiseShip, CargoShip* (p. 805), *String Extension Methods* (p. 806), *Crypto Interface* (p. 806) | `docs/13`, `docs/15` | **Fri 4 Dec** | Optional, grade lift |

**Order matters:** Lab 4's `Product` model is Lab 5's starting point. Do not start Lab 5 on a broken Lab 4. Lab 5 is optional and assumes you have done `docs/13`; do that brief on 3 Dec if you intend to attempt the lab.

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

- One folder per lab: `Lab1Calculator/`, `Lab2Lotto/`, ... containing the `.sln` and the project folder.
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
