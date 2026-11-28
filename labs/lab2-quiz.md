# Lab 2 — Quiz (decisions and controls)

> **Do after:** lessons `11`–`15` (if/else, bool logic, strings, switch, radio/check/ComboBox/ListBox). **No deadline.** Pass/fail.
> **Optional book practice:** Ch 4 *Roman Numeral Converter* (p. 207), *Color Mixer* (p. 216), *Restaurant Selector* (p. 269). Extra reps only — this lab is self-contained.
> **Docs:** the five lessons above. No loops, arrays, lists, or methods of your own are needed.

---

## What you build

A five-question quiz. The user picks one answer per question, presses **Rätta**, and sees a score. The app must refuse to grade an incomplete quiz, reset cleanly, and close safely.

```
┌─ C#-quiz ─────────────────────────────────────┐
│ 1. Vilken operator betyder "lika med"?        │
│    [ ==                         ▼]            │
│ 2. Vad betyder &&?                            │
│    [ och                        ▼]            │
│ 3. Vilket nyckelord avslutar ett case?        │
│    ( ) stop   (•) break   ( ) end             │
│ 4. Vilken typ lagrar true/false?              │
│    [ bool                       ▼]            │
│ 5. Vilken kontroll väljer ett av flera val?   │
│    [ RadioButton                ▼]            │
│                                               │
│  [ Rätta ]   [ Rensa ]   [ Stäng ]            │
│  Poäng: 4 av 5                                │
└───────────────────────────────────────────────┘
```

---

## Requirements

1. Five questions, one answer control each. Use `ComboBox` for questions 1, 2, 4, 5 and a `GroupBox` with three `RadioButton`s for question 3.
2. Each `ComboBox` has exactly three items and starts with `SelectedIndex = -1` (nothing chosen).
3. **Rätta** must first check that *all five* questions are answered. If not, show `MessageBox` “Svara på alla frågor först.” and do not score.
4. Score with five separate `if` statements (no loops, no arrays). Add one point for each correct answer.
5. Show `Poäng: X av 5` in a label and a `switch` message:
   - 5 → “Allt rätt!”
   - 3–4 → “Bra! Repetera det du missade.”
   - 0–2 → “Läs lektionerna 11–15 igen och försök på nytt.”
6. **Rensa** clears all five answers and the score label.
7. **Stäng** closes the form with `this.Close()`; make it the `CancelButton`.
8. Make **Rätta** the `AcceptButton`.
9. Name controls exactly: `cboQ1`, `cboQ2`, `radBreak`, `radStop`, `radEnd`, `cboQ4`, `cboQ5`, `btnCheck`, `btnReset`, `btnClose`, `lblScore`.
10. Set `TabIndex` in reading order.

### Correct answers (for your own checking)

| Question | Correct answer |
|---|---|
| 1 | `==` (index 1) |
| 2 | “och” (index 0) |
| 3 | `break` |
| 4 | `bool` (index 1) |
| 5 | `RadioButton` (index 1) |

---

## Build order

1. Create a **Windows Forms App** named `Lab2Quiz`, .NET 8 or newer.
2. Lay out five labels and five answer controls. Set the `ComboBox` items in the designer (`Items` → collection editor).
3. Add the three radio buttons inside one `GroupBox`. They must share the group box, not the form.
4. Add the three buttons and the score label.
5. Wire `Click` for all three buttons.
6. Write the validation first, then the scoring, then the `switch` message. Run after each step.
7. Test: no answers, one missing answer, all correct, all wrong, reset, close.

---

## Starter shape (do not copy the logic before trying)

```csharp
private void btnCheck_Click(object sender, EventArgs e)
{
    // 1. Validate that every question has an answer.
    // 2. score = 0; five if statements.
    // 3. lblScore.Text = "Poäng: " + score + " av 5";
    // 4. switch (score) { ... }
}

private void btnReset_Click(object sender, EventArgs e)
{
    // Clear every ComboBox and the radio group.
}

private void btnClose_Click(object sender, EventArgs e)
{
    this.Close();
}
```

---

## Acceptance

- [ ] Incomplete quiz is refused with a clear Swedish message; no score is shown.
- [ ] All-correct quiz shows `5 av 5` and “Allt rätt!”.
- [ ] All-wrong quiz shows `0 av 5` and the repeat message.
- [ ] `Rensa` clears every control and the label.
- [ ] The same quiz can be taken again without restarting.
- [ ] Enter grades, Escape closes, tab order is logical.
- [ ] No `int.Parse`, no loop, no array, no method of your own.

---

## Common failures

| Symptom | Cause | Fix |
|---|---|---|
| Two radio buttons can be selected at once | They are in different containers | Put all three in the same `GroupBox` |
| `SelectedIndex` is `-1` even after a choice | You read the wrong control, or items were never added | Check `Items` in the designer |
| Score is always 0 | Comparing to the wrong index | Remember: first item = index 0 |
| App crashes on **Rätta** | Reading a `ComboBox` before validating | Validate all five first |
| `Rensa` leaves old score | Label was not reset | Set `lblScore.Text = ""` |

---

## Stretch (optional, after lesson 16)

Add a sixth question and a **while** loop that counts how many questions are unanswered. Do not change the five-question base before it passes.
