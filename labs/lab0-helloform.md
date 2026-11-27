# Lab 0 — HelloForm (first build)

> **Do after:** `docs/00`, `docs/01`, `docs/02`, and `docs/03`. This is the bridge between “I installed Visual Studio” and “I can build Lab 1.” **No deadline.**
> **Optional book practice:** Ch 2, pp. 51–100: *Latin Translator* or *Heads or Tails*. Extra reps only; this lab is self-contained.

---

## What you build

One form that asks for a name, greets the user, clears the form, and closes safely. It is deliberately small: the point is to practise the loop **designer → event handler → run → fix**, not to write a lot of code.

When you finish, you will have used every piece that Lab 1 needs except arithmetic and radio buttons.

---

## Requirements

| # | Requirement |
|---|---|
| 1 | The form's `Text` is `HelloForm` and it starts centred (`StartPosition = CenterScreen`). |
| 2 | A `Label` named `lblPrompt` says `Vad heter du?`. |
| 3 | A `TextBox` named `txtName` sits next to it. |
| 4 | A `Button` named `btnGreet` says `Hälsa` and is the form's `AcceptButton`. |
| 5 | A `Button` named `btnClear` says `Rensa`. |
| 6 | A `Button` named `btnClose` says `Stäng` and is the form's `CancelButton`. |
| 7 | `btnGreet_Click` reads `txtName.Text.Trim()`. If it is empty, show `MessageBox.Show("Skriv ditt namn först.")`. Otherwise set `lblPrompt.Text` to `"Hej, " + name + "!"` using concatenation (interpolation arrives in `docs/04`). |
| 8 | `btnClear_Click` clears the textbox, puts the caret back in it, and resets `lblPrompt` to `Vad heter du?`. |
| 9 | `btnClose_Click` calls `this.Close()`. |
| 10 | Pressing Enter triggers `Hälsa`; pressing Esc triggers `Stäng`. |
| 11 | No unhandled exception when the user clicks the buttons in any order. |

---

## Build it in this order

1. **Create the project.** Open the `HelloForm` project you made in `docs/00`; if you skipped that, create a Windows Forms App, .NET 8 or newer, named `HelloForm`, under `labs/HelloForm` (not inside another project's folder).
2. **Set the form.** Click the form, then in Properties set `Text` to `HelloForm` and `StartPosition` to `CenterScreen`.
3. **Drag the controls.** Label, TextBox, three Buttons. Use the table above for `(Name)` and `Text`. Name each control before writing code; renaming later breaks handler names.
4. **Wire the events.** Double-click each button in the designer. Visual Studio creates `btnGreet_Click`, `btnClear_Click`, `btnClose_Click`.
5. **Write the handlers.** Start with `btnClose_Click` (one line), then `btnClear_Click`, then `btnGreet_Click`. Run after each one.
6. **Set Enter/Esc.** Select the form; set `AcceptButton` to `btnGreet` and `CancelButton` to `btnClose`.
7. **Test the acceptance list below.** Fix one failure at a time.

### Code shape (write it yourself; this is a skeleton, not a copy-paste answer)

```csharp
private void btnGreet_Click(object sender, EventArgs e)
{
    string name = txtName.Text.Trim();

    if (name == "")
    {
        MessageBox.Show("Skriv ditt namn först.");
    }
    else
    {
        lblPrompt.Text = "Hej, " + name + "!";
    }
}

private void btnClear_Click(object sender, EventArgs e)
{
    txtName.Clear();
    txtName.Focus();
    lblPrompt.Text = "Vad heter du?";
}

private void btnClose_Click(object sender, EventArgs e)
{
    this.Close();
}
```

If `Trim()` or `Focus()` is unfamiliar, re-read the TextBox section in `docs/03`. The string concatenation `"Hej, " + name + "!"` is deliberate: string interpolation (`$"..."`) arrives in `docs/04`, so this lab uses only what `docs/03` taught.

---

## Acceptance test

Run the app and do each line. Tick only when it passes.

- [ ] The form opens centred with the title `HelloForm`.
- [ ] Empty name + `Hälsa` shows the MessageBox and does not change the label.
- [ ] `Anna` + `Hälsa` shows `Hej, Anna!`.
- [ ] ` Anna ` (spaces around) also shows `Hej, Anna!` — because of `Trim()`.
- [ ] `Rensa` empties the textbox, puts the cursor back, and resets the label.
- [ ] Enter triggers `Hälsa`; Esc triggers `Stäng`.
- [ ] `Stäng` closes the app without an error.
- [ ] Clicking `Rensa` twice, then `Hälsa`, then `Stäng` never crashes.

---

## Break it on purpose (then fix it)

Do these one at a time, and write one sentence about each in your own notes.

1. Remove the `else` so the label assignment always runs. What does the label show after an empty name?
2. Rename `txtName` in the designer but not in the code. What is the exact error?
3. Change `this.Close()` to `Application.Exit()` and run `Stäng`. Does it behave the same here? Why is `this.Close()` the better habit for a form?
4. Remove `Trim()`. What is different when you type spaces around the name?
5. Delete `txtName.Focus()` from `Rensa`. What is different for the user?

---

## Common failures

| Symptom | Cause | Fix |
|---|---|---|
| `CS0103: The name 'txtName' does not exist` | Control renamed or deleted after wiring | Re-select the control, check `(Name)`, and update the handler. |
| Double-clicking a button does nothing | You double-clicked the form or a label | Click the button itself; check the Events tab in Properties. |
| Enter does nothing | `AcceptButton` not set | Select the form, set `AcceptButton = btnGreet`. |
| `Hej, !` when the box is empty | Missing empty check | Add the `if (name == "")` branch; put the greeting in `else`. |
| App closes immediately at startup | `this.Close()` was put in `Form1_Load` | Remove it; `Load` is not a button handler. |

---

## Hand-in

No report. Keep the project in `labs/HelloForm` and tick the acceptance list. Show it to yourself or a classmate and explain what `sender` is in one sentence: *the control that raised the event*.

**Next:** `labs/lab1-calculator.md` — the calculator adds arithmetic, parsing, and radio buttons.
