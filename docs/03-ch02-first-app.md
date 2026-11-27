# 03 — Ch 2: Forms, controls, events

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 45–60 min. Build `HelloForm` from an empty project, break the event wiring, then fix it.
> **Optional book:** Ch 2 (pp. 51–113). Read §2.1–2.5 (pp. 51–87), skim §2.6–2.7 (pp. 88–100); the PictureBox tutorials are optional.
> **Time:** 2–3 h including the exercise and the examples you type.
> **You are done when:** you can build a two-button form from scratch, explain what `sender` and `e` are, and say exactly which line connects a button to its handler.

---

## Chapter summary — read this first

This is where you build your first real window. If you remember one thing: **`(Name)` is the name your code uses; `Text` is what the user sees.**

- A **form** is the window. **Controls** are the label, text box, button, etc. on it.
- Controls have **properties** (data), **methods** (actions), and **events** (things that happen).
- The designer writes real C# into `Form1.Designer.cs`; never edit that file by hand.
- A button does nothing until its `Click` event is **subscribed** with `+=` to a handler.
- The handler signature is `(object sender, EventArgs e)`: `sender` is the control that raised the event; `e` carries event data.
- Greet = read `txtName.Text`; Clear = empty controls and `Focus()`; Close = `this.Close()`.
- Compile errors are normal: a missing `;`, wrong case, or wrong type.

Read the sections, then do the HelloForm exercise at the end. It is the skeleton of Lab 1. If you have never dragged a control, do `docs/00` §5 once first.

---

## The vocabulary, precisely

A **control** is a reusable UI object (button, label, text box). A **form** is itself a control — the window that holds the others.

Every control has:

- **Properties** — data: `Text`, `Name`, `Visible`, `Enabled`, `BackColor`, `Font`, `Size`, `Location`.
- **Methods** — actions: `Clear()`, `Focus()`, `Show()`, `Hide()`.
- **Events** — things that happen: `Click`, `DoubleClick`, `TextChanged`, `KeyPress`, `Load`, `FormClosing`.

```
   Button (object)
   ├─ Properties:  Text = "Stäng", Name = "btnClose", Enabled = true
   ├─ Methods:     Focus(), PerformClick()
   └─ Events:      Click ──► btnClose_Click(object sender, EventArgs e)
```

**The two names you must never confuse:**

| In the designer | What it is | Example | Used in code as |
|---|---|---|---|
| `(Name)` | the **variable name** of the control | `btnClose` | `btnClose.Text = "..."` |
| `Text` | what the **user sees** | `"Stäng"` | `lblMessage.Text` |

Changing `Text` does **not** rename the control. Changing `(Name)` renames the variable everywhere in code — and breaks any handler you already wrote if you do it by hand.

**Naming convention in this course** (also the book's): `lbl` Label, `btn` Button, `txt` TextBox, `pic` PictureBox, `chk` CheckBox, `rad` RadioButton, `lst` ListBox, `cbo` ComboBox, `grp` GroupBox, `tmr` Timer, `frm` Form. Prefix + PascalCase purpose: `btnCalculate`, `txtInput`, `lblResult`. Never `button1`, `textBox2` in submitted work.

---

## What the designer actually writes

You drag a button, set `(Name)` to `btnClose`, and double-click it. The designer adds **two** things.

In `Form1.Designer.cs` — the control and the subscription:

```csharp
this.btnClose = new System.Windows.Forms.Button();
this.btnClose.Location = new System.Drawing.Point(24, 40);
this.btnClose.Name = "btnClose";
this.btnClose.Size = new System.Drawing.Size(120, 40);
this.btnClose.TabIndex = 0;
this.btnClose.Text = "Stäng";
this.btnClose.UseVisualStyleBackColor = true;
this.btnClose.Click += new System.EventHandler(this.btnClose_Click);   // ← the wire
```

In `Form1.cs` — the handler, empty, cursor inside:

```csharp
private void btnClose_Click(object sender, EventArgs e)
{

}
```

`Click += handler` is **event subscription**: "when this button raises Click, call this method." Remove that line and the button does nothing, even though the method exists. This is the #1 "my code doesn't run" cause after a copy-paste.

**Handler signature, decoded:**

```csharp
private void btnClose_Click(object sender, EventArgs e)
//      ↑    ↑              ↑              ↑
//   no return  who raised it        extra info (mouse button, key, ...)
```

- `sender` — the control that raised the event. Useful when several buttons share one handler:
  ```csharp
  private void AnyButton_Click(object sender, EventArgs e)
  {
      Button b = (Button)sender;          // cast: sender is typed object
      lblMessage.Text = b.Text + " clicked";
  }
  ```
- `e` — event arguments. For `Click`, `EventArgs` is empty. For `KeyPress` it has `e.KeyChar`; for `FormClosing` it has `e.Cancel`. Type differs per event — that is why you cannot reuse a `KeyPress` handler for `Click`.

---

## Code you must be able to write from memory

```csharp
// Button 1: greet the name in the text box
private void btnGreet_Click(object sender, EventArgs e)
{
    lblMessage.Text = "Hej, " + txtName.Text + "!";
}

// Button 2: clear the form and put the cursor back
private void btnClear_Click(object sender, EventArgs e)
{
    lblMessage.Text = "";
    txtName.Clear();          // same as txtName.Text = "";
    txtName.Focus();          // cursor lands in the text box
}

// Button 3: close the application's form
private void btnClose_Click(object sender, EventArgs e)
{
    this.Close();             // this = the Form1 object
}

// A message box instead of a label
private void btnAbout_Click(object sender, EventArgs e)
{
    MessageBox.Show("Min första app, version 1.0", "Om programmet");
}
```

`MessageBox.Show(text)` and `MessageBox.Show(text, title)` return a `DialogResult` — ignore that until Ch 4, where `MessageBoxButtons.YesNo` matters.

**Form properties worth knowing now:** `Text` = title bar; `StartPosition` = `CenterScreen`; `FormBorderStyle` = `FixedSingle` (not resizable); `MaximizeBox`/`MinimizeBox`; `AcceptButton` = which button Enter presses; `CancelButton` = which button Esc presses.

---

## Syntax rules you will break

1. **Every statement ends with `;`.** A missing one is `CS1002`.
2. **Blocks use `{ }`.** The handler's braces must wrap its statements.
3. **C# is case-sensitive.** `LblMessage` ≠ `lblMessage`; `text` ≠ `Text`. `CS0103`/`CS1061`.
4. **Strings use `"double quotes"`**, chars use `'single'`. A string cannot be assigned to `int` (`CS0029`).
5. **Assignment `=` vs comparison `==`.** `if (x = 5)` is a compile error for `int` in C# (good), but the habit matters from Ch 4.
6. **Comments:** `// one line`, `/* several lines */`, `/// XML doc` (the last one is what VS shows in IntelliSense).

IntelliSense is not decoration: type `btnClose.` and read the list. If `Click` isn't there, you are on the wrong object. Ctrl+Space forces the list open; Tab completes.

---

## Traps

1. **You edited `Form1.Designer.cs` by hand.** Don't. If the designer shows a blank form or an error page, your generated file is corrupt — `git checkout` it, or delete the form's three files and rebuild the form. Prevention: commit working states.
2. **The handler exists but the button does nothing.** The `+=` line is missing (you deleted it, or you renamed the method). Fix: designer → button → Properties → lightning bolt (⚡) → `Click` → pick the method.
3. **Two controls share a `(Name)`.** The designer allows it; the compiler does not (`CS0102`). Rename one.
4. **`this.Close()` inside `Form1_Load`.** The form closes before it is drawn; the app exits instantly. `Load` is for initialisation, not for closing.
5. **`Visible = false` on the startup form.** The app runs with no window and no way to stop it except Shift+F5. Set it back to `true` in the designer, or close via Task Manager once and learn.
6. **`txtName.Text` is a string, always.** Even when the user types `42`. `txtName.Text + 1` gives `"421"`, not `43`. That is Ch 3's first lesson.
7. **`Close()` vs `Application.Exit()`.** With one form they look identical. With several forms, `Close()` closes one; `Application.Exit()` ends the process. Ch 10 uses both.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| formulär | form | the window |
| kontroll, kontrollobjekt | control | button, label, ... |
| etikett | label | `Label` |
| knapp | button | `Button` |
| textruta | text box | `TextBox` |
| bildruta | picture box | `PictureBox` |
| kryssruta | check box | Ch 4 |
| radioknapp | radio button | Ch 4 |
| listruta | list box | Ch 4 |
| kombinationsruta | combo box | Ch 4 |
| egenskap | property | `Text`, `Name` |
| metod | method | `Clear()`, `Focus()` |
| händelse | event | `Click`, `Load` |
| händelsehanterare | event handler | `btnClose_Click` |
| händelsemetod | event method | same thing, book's term |
| prenumerera på | subscribe to | `+=` |
| verktygslådan | the Toolbox | |
| egenskapsfönstret | the Properties window | |
| kommentar | comment | |
| syntaxfel | syntax error | |


---

## Exercise — build it yourself

**Now build it.** Build `HelloForm` from an empty project.

**Setup (2 minutes):** **File → New → Project → Windows Forms App**, name it `HelloForm` (or reuse `Lab1Calculator`). Drag controls from the **Toolbox**; set `(Name)` and `Text` in the **Properties** window. Double-click a button to create its `Click` handler. If any of that is new, do `docs/00` §5 once first.

- `lblPrompt` ("Namn:"), `txtName`, `btnGreet`, `btnClear`, `btnClose`, `lblMessage`.
- Greet button: `"Hej, " + txtName.Text + "!"`.
- Clear button: empty the label, clear the text box, `Focus()`.
- Enter triggers Greet (`AcceptButton = btnGreet`), Esc triggers Close (`CancelButton = btnClose`).
- Then break it: delete the `+=` line, run, confirm the button is dead, put it back.

This is the skeleton of **Lab 1** (`labs/lab1-calculator.md`), which is due **27 Nov at 23:59**. You now know everything in it except arithmetic and parsing — that is `docs/04`.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Exam check

1. Du har en knapp med `(Name)` = `btnOK` och `Text` = `"OK"`. Vilket uttryck ändrar texten som visas på knappen?
   a) `btnOK.Name = "Fine";`  b) `btnOK.Text = "Fine";`  c) `Text.btnOK = "Fine";`  d) `"OK".Text = btnOK;`

2. Vad kallas metoden `btnOK_Click`?
   a) en konstruktor  b) en händelsehanterare  c) en egenskap  d) en klass

3. Vilken rad kopplar knappen till händelsemetoden?
   a) `btnOK.Click();`  b) `btnOK.Click += btnOK_Click;`  c) `btnOK_Click += Click;`  d) `Click(btnOK);`

4. Vad är `sender` i `private void btnOK_Click(object sender, EventArgs e)`?
   a) en sträng med knappens text  b) kontrollen som utlöste händelsen  c) formuläret  d) alltid `null`

5. Sant/falskt: `lblMessage.Text = "Hej"` och `txtName.Text = "Hej"` gör samma sak för användaren.

6. Du dubbelklickar på en knapp i designern men inget händer när du kör och klickar. Ge **två** troliga orsaker.

---

### Key

1. **b.** `(Name)` identifies the variable; `Text` is what is displayed.
2. **b.** It is wired to the button's `Click` event.
3. **b.** `+=` subscribes the method to the event. `a` would *call* the event (illegal), `c`/`d` are not C#.
4. **b.** The control that raised the event; cast it (`(Button)sender`) to use it as a button.
5. **False.** A Label is read-only for the user; a TextBox is editable. Same property name, different control behaviour.
6. Any two: the `+=` subscription is missing / the method was renamed / the handler is not attached to that button / you are running an old build (build errors → "continue?" → No).

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 2.1 Forms and controls, properties, methods, events | 51–60 | **Read.** The vocabulary of every remaining chapter. |
| 2.2 Create the GUI for Hello World | 61–64 | **Read while doing.** |
| 2.3 Introduction to C# code (editor, IntelliSense, comments, syntax errors) | 65–74 | **Read.** |
| 2.4 Write code for Hello World | 75–76 | **Do it.** |
| 2.5 Label controls | 77–87 | **Read.** `Text`, `Font`, `AutoSize` — the label is your output window all week. |
| 2.6 Making sense of IntelliSense | 88 | **Read.** One page; Ctrl+Space when the popup disappears. |
| 2.7 PictureBox controls | 89–100 | **Skim.** Know it displays an image; `SizeMode`. |
| 2.8–2.10 Comments, closing the form, syntax errors | 101–105 | **Skim §2.8**; §2.9 is already in your code; read §2.10. |

Next: `docs/04` — Ch 3, where `"42" + 1` becomes `"421"` and you learn why.
