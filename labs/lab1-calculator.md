# Lab 1 — Calculator (formative)

> **Do after:** `docs/02`–`docs/05`. **No deadline.** Hand it in even if incomplete — it exists to expose gaps before Lab 2.
> **Optional book practice:** Ch 3, pp. 194–198: *Tip, Tax, and Total* (p. 194), *Celsius and Fahrenheit Converter* (p. 195), *Distance Traveled* (p. 194). Use these only if you want extra reps; the lab below is self-contained.
> **Docs:** `docs/02`–`docs/05`. If you have not built Lab 0 (`labs/lab0-helloform.md`), do that first — this lab assumes the form/event loop and adds radio buttons from `docs/05`.

---

## What you build

A Windows Forms calculator that takes two numbers and one operator, computes, and shows the result — with validation that never crashes.

```
┌─ Kalkylator ──────────────────────────┐
│  Tal 1:  [ 12,5          ]            │
│  Tal 2:  [ 4             ]            │
│                                       │
│  Operator:  (•) +   ( ) −             │
│             ( ) ×   ( ) ÷             │
│                                       │
│  [ Beräkna ]   [ Rensa ]   [ Stäng ]  │
│                                       │
│  Resultat: 16,5                       │
└───────────────────────────────────────┘
```

## Requirements (turn these into your own checklist)

1. Two `TextBox`es for operands, labelled **Tal 1** and **Tal 2**.
2. Four `RadioButton`s: `+`, `−`, `×`, `÷`. Exactly one selected at start (`+`).
3. **Beräkna** computes and shows the result in a `Label` (or read-only TextBox).
4. Input is parsed with `TryParse` — letters, empty fields and `1,2,3` produce a Swedish error message, never an exception.
5. **Division by zero** shows "Kan inte dividera med noll." and does not compute.
6. Result is formatted with `"N2"` (or `"G"` if you prefer, but be consistent) — `12,5 + 4` shows `16,50`.
7. **Rensa** clears both inputs, the result, and resets the operator to `+`.
8. **Stäng** closes the form (`this.Close()`).
9. `AcceptButton` = Beräkna, `CancelButton` = Rensa. Tab order: Tal 1 → Tal 2 → operators → Beräkna → Rensa → Stäng.
10. The form has a sensible `Text`, fixed single border (`FormBorderStyle.FixedSingle`), `MaximizeBox = false`.
11. `MaxLength` on both inputs (say 12) so the label does not explode.

## Build plan (45–90 min)

1. **Form shell** (10 min): labels, two TextBoxes, four radios in a `GroupBox`, three buttons, result label. Set `Name`s: `txtTal1`, `txtTal2`, `radPlus`, `radMinus`, `radGånger`, `radDelat`, `btnBeräkna`, `btnRensa`, `btnStäng`, `lblResultat`.
2. **Parse + add** (15 min): in `btnBeräkna_Click`, `double.TryParse` both, show error and `return` on failure; compute `+`; show with `ToString("N2")`.
3. **All four operators** (10 min): `if/else if` on `radPlus.Checked` etc. Division: check divisor `== 0` first.
4. **Rensa/Stäng** (5 min): clear, reset radio; close.
5. **Swedish culture check** (10 min): type `12,5` — works? Type `12.5` — decide and document (Swedish users type comma; `TryParse` with `sv-SE` accepts comma; the default culture on the test machine is Swedish, so do not force `InvariantCulture`).
6. **Monkey test** (15 min): empty, letters, `-0`, huge, divide by zero, click Beräkna twice, Enter, Escape.
7. **Polish** (10 min): `AcceptButton`, `CancelButton`, TabIndex, `MaxLength`, error icon on the message box.

## Stretch (only after the above passes)

- **History:** a `ListBox` showing the last 10 calculations (`"12,5 + 4 = 16,50"`), newest on top; a **Rensa historik** button. Uses `List<string>` (Ch 7) — fine to peek ahead.
- **Keyboard:** `KeyPress` on the form, digits only; or `KeyDown` Enter/Escape.
- **Memory:** `M+`, `MR`, `MC` with a `double` field.
- **Unary operations:** square root and square, with one operand.

Do **not** add a full expression parser, parentheses, or a scientific mode. The point is validation and event handlers, not parsing theory.

---

## Acceptance checklist

- [ ] `12,5 + 4` → `16,50`
- [ ] `10 ÷ 4` → `2,50`
- [ ] `10 ÷ 0` → Swedish message, no crash, result unchanged or cleared (be consistent)
- [ ] empty Tal 2 → "Ange ett tal i Tal 2." (specific field, not "Fel")
- [ ] `abc` in Tal 1 → same, focus returns to the offending TextBox (stretch: `txtTal1.Focus(); txtTal1.SelectAll();`)
- [ ] `-5 × -3` → `15,00`
- [ ] Rensa clears everything and resets the operator
- [ ] Enter computes, Escape clears, Tab order is logical
- [ ] Closing the form exits cleanly (no orphan process in Task Manager)
- [ ] No `Parse` anywhere — grep your own code: `grep -n "\.Parse(" *.cs`

## Common failures (and the mark they cost)

| Failure | Why it happens | Fix |
|---|---|---|
| Crash on empty input | `double.Parse` | `TryParse` + early `return` |
| `16.5` instead of `16,50` | `ToString()` without format, or forced invariant culture | `ToString("N2")`, current culture |
| Division by zero crash | `double` division does not throw — shows `∞`; `decimal` throws | check `== 0` explicitly; decide the message |
| Radio buttons not exclusive | placed on the form, not in a container | put them in a `GroupBox`/`Panel` |
| Result label grows the form | `AutoSize = true` + long text | fixed label width, `AutoSize = false`, or `MaxLength` |
| Enter does nothing | no `AcceptButton` | set the form's `AcceptButton` |

## Hand-in

`Lab1Calculator/` with `.sln` + project (no `bin/`, `obj/`), plus `README.txt`: name, how to run, what works, what does not, and one sentence on how you handled the comma/period question.

**This lab is formative:** it is read and commented, not graded. The comments are the point — fix them before Lab 2.

Next: `labs/lab2-lotto.md`.
