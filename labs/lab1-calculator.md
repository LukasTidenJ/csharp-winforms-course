# Lab 1 — Calculator (formative)

> **Do after:** lessons `06`–`11` (variables, arithmetic, `TryParse`, formatting, fields/debugging, `if/else`). **No deadline.** Hand it in even if incomplete — it exposes gaps before Lab 2.
> **Optional book practice:** Ch 3, pp. 194–198: *Tip, Tax, and Total*, *Celsius and Fahrenheit Converter*, *Distance Traveled*. Extra reps only — this lab is self-contained.
> **Docs:** the six lessons above, plus Lab 0 (`labs/lab0-helloform.md`) for the form/event loop. No radio buttons, loops, arrays, or methods of your own are needed.

---

## What you build

A calculator with two number boxes and one button per operation. It must parse Swedish decimals, never crash, and format the result with two decimals.

```
┌─ Kalkylator ──────────────────────────┐
│  Tal 1:  [ 12,5          ]            │
│  Tal 2:  [ 4             ]            │
│                                       │
│  [ + ]  [ − ]  [ × ]  [ ÷ ]           │
│                                       │
│  [ Rensa ]              [ Stäng ]     │
│                                       │
│  Resultat: 16,50                      │
└───────────────────────────────────────┘
```

## Requirements

1. Two `TextBox`es: `txtNumber1`, `txtNumber2`, each with a label **Tal 1** / **Tal 2** and `MaxLength = 12`.
2. Four operation buttons: `btnAdd` (+), `btnSubtract` (−), `btnMultiply` (×), `btnDivide` (÷).
3. Every button parses **both** inputs with `double.TryParse`. If a field is empty, has letters, or is otherwise invalid, show a specific Swedish message (`"Ange ett tal i Tal 1."`) and `return` — no exception.
4. The four handlers compute `+`, `−`, `×`, `÷` respectively and show the result in `lblResult` with `ToString("N2")`.
5. Division by zero shows `"Kan inte dividera med noll."` and does not compute.
6. **Rensa** (`btnClear`) clears both inputs and the result. **Stäng** (`btnClose`) calls `this.Close()`.
7. `AcceptButton = btnAdd`, `CancelButton = btnClear`; tab order: Tal 1 → Tal 2 → + → − → × → ÷ → Rensa → Stäng.
8. Form `Text = "Kalkylator"`, `FormBorderStyle = FixedSingle`, `MaximizeBox = false`.
9. No `Parse` — only `TryParse`. No method of your own: put the code in each button handler.

## Build plan (60–100 min)

1. **Shell** (10 min): labels, two TextBoxes, four buttons, result label, clear/close buttons. Set the names above.
2. **One operation** (20 min): write `btnAdd_Click` first. Parse Tal 1; on failure show a message, focus the box, `return`. Parse Tal 2 the same way. Add, format, display.
3. **Copy the pattern** (20 min): make `btnSubtract_Click`, `btnMultiply_Click`, `btnDivide_Click`. Change only the operator.
4. **Division guard** (10 min): in `btnDivide_Click`, check `if (b == 0)` before dividing. Show the message and `return`.
5. **Polish** (10 min): clear, close, `AcceptButton`/`CancelButton`, tab order, `MaxLength`.
6. **Monkey test** (15 min): empty, letters, `12,5`, `12.5`, `-0`, huge numbers, divide by zero, double-click every button, Enter, Escape.

## Starter shape (try before reading the solution)

```csharp
private void btnAdd_Click(object sender, EventArgs e)
{
    double a;
    if (!double.TryParse(txtNumber1.Text, out a))
    {
        MessageBox.Show("Ange ett tal i Tal 1.");
        txtNumber1.Focus();
        txtNumber1.SelectAll();
        return;
    }

    // Parse b the same way, then compute and show.
}
```

## Acceptance

- [ ] `12,5 + 4` → `16,50`
- [ ] `10 ÷ 4` → `2,50`
- [ ] `10 ÷ 0` → Swedish message, no crash
- [ ] Empty Tal 2 → specific field message, focus returns to Tal 2
- [ ] `abc` in Tal 1 → specific field message, no crash
- [ ] `-5 × -3` → `15,00`
- [ ] Rensa clears both fields and the result
- [ ] Enter triggers +, Escape clears, tab order is logical
- [ ] `grep -n "\.Parse(" *.cs` finds no `Parse`

## Common failures

| Symptom | Cause | Fix |
|---|---|---|
| Crash on empty input | `double.Parse` | `TryParse` + message + `return` |
| `16.5` instead of `16,50` | no format string, or forced invariant culture | `ToString("N2")` with the current culture |
| Division by zero shows `∞` | `double` does not throw | check `if (b == 0)` first |
| Error message names the wrong box | copied handler without changing `Tal 1`/`Tal 2` | check both field name and message |
| Enter does nothing | no `AcceptButton` | set it to `btnAdd` |
| Result label resizes the form | `AutoSize = true` | fixed label width |

## Hand-in

`Lab1Calculator/` with `.sln` and project (no `bin/`, `obj/`), plus `README.txt`: name, how to run, what works, what does not, and one sentence about comma vs period.

**Formative:** read and commented, not graded. Fix the comments before Lab 2.

Next: `labs/lab2-quiz.md`.
