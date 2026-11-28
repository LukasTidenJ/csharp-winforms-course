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
- Greet = read `txtName.Text.Trim()`; Clear = empty controls and `Focus()`; Close = `this.Close()`.
- A first `if` checks `name == ""` and chooses between an error and the greeting; `docs/05` is the full decisions chapter.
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

## The three controls in this lesson

You only need three controls to build a complete first program. Learn these properly and the rest of WinForms is variations on the same idea.

### Label — output the user cannot edit

A `Label` displays text. The user can read it, but cannot type into it. Use it for a question ("Namn:") or a result ("Hej, Anna!").

| Property | What it does | Typical value |
|---|---|---|
| `(Name)` | the variable name in code | `lblMessage` |
| `Text` | the text shown on screen | `"Hej!"` |
| `AutoSize` | shrink/grow to fit `Text` | `true` |
| `Font` | typeface and size | `Segoe UI, 12pt` |
| `ForeColor` / `BackColor` | text/background colour | `Black` / `Transparent` |

```csharp
lblMessage.Text = "Hej, Anna!";   // change what the user sees
string shown = lblMessage.Text;  // read it back (rare, but legal)
```

A Label has **no `Clear()` method**. To empty it, assign an empty string:

```csharp
lblMessage.Text = "";
```

That is not a special rule for labels; `Text` is just a property, and `""` is a valid string.

### TextBox — input the user can edit

A `TextBox` is a box the user can type in. This is the control that makes a program interactive: without it, every run would use values you hard-coded.

| Property | What it does | Typical value |
|---|---|---|
| `(Name)` | the variable name in code | `txtName` |
| `Text` | the text currently in the box | `""` at start |
| `ReadOnly` | user can select/copy but not change | `false` |
| `Multiline` | allows several lines | `false` for one-line input |
| `PasswordChar` | hides typed characters | `*` for passwords |
| `MaxLength` | maximum characters | `0` = no limit |
| `TextAlign` | horizontal alignment | `Left` |

**The one fact that matters most:** `TextBox.Text` is **always a string**. If the user types `42`, you get `"42"`, not the number `42`. `docs/04` is entirely about turning that string into a number safely.

```csharp
string name = txtName.Text;      // read what the user typed
txtName.Text = "Anna";            // put text into the box
txtName.Clear();                  // same as txtName.Text = ""
```

`Clear()` is a method on `TextBox`. It does **not** clear the form, the label, or other controls. It only clears that one text box.

### Button — the user's action

A `Button` is a clickable control. The click itself does nothing until you attach a method to its `Click` event.

| Property | What it does | Typical value |
|---|---|---|
| `(Name)` | variable name in code | `btnGreet` |
| `Text` | caption on the button | `"Hälsa"` |
| `Enabled` | greyed out and unclickable when `false` | `true` |
| `Visible` | hidden when `false` | `true` |
| `DialogResult` | result returned to a dialog | usually `None` here |

```csharp
btnGreet.Text = "Säg hej";   // change the caption
btnGreet.Enabled = false;    // prevent a second click while work runs
```

The event wiring is explained in the next section. For now, remember: **a button without a subscribed `Click` handler is decoration.**

---

## Add the controls in the designer — exact steps

If you have never used the WinForms designer, follow this once. After that, the same five actions work for every control.

1. **Create the project.** **File → New → Project → Windows Forms App** (not “Windows Forms App (.NET Framework)”). Name it `HelloForm`. Target `.NET 8` or newer. Press **Create**.
2. **Select the form.** Click the form's title bar. In **Properties** (press **F4** if it is hidden):
   - `(Name)` → `HelloForm` (the class name; `Form1` is also fine)
   - `Text` → `HelloForm`
   - `StartPosition` → `CenterScreen`
3. **Add a Label.** Open **Toolbox** (left, or **View → Toolbox**). Drag **Label** onto the form. With it selected:
   - `(Name)` → `lblPrompt`
   - `Text` → `Namn:`
   - `AutoSize` → `true`
4. **Add a TextBox.** Drag **TextBox** below the label:
   - `(Name)` → `txtName`
   - `Text` → delete whatever is there, so the box starts empty
5. **Add three Buttons.** Drag three **Button** controls. Set:

   | `(Name)` | `Text` |
   |---|---|
   | `btnGreet` | `Hälsa` |
   | `btnClear` | `Rensa` |
   | `btnClose` | `Stäng` |

6. **Add the result Label.** Drag one more **Label**:
   - `(Name)` → `lblMessage`
   - `Text` → empty
   - `Font` → 12pt or larger
7. **Create the handlers.** Double-click `btnGreet` on the form. Visual Studio switches to `Form1.cs` and puts your cursor inside a new `btnGreet_Click` method. Do the same for `btnClear` and `btnClose`.
8. **Run it.** Press **F5**. The window appears. Clicking the buttons does nothing yet — you have created empty handlers. That is expected; the next section fills them in.

**If the Toolbox is empty:** click inside the form first; the Toolbox shows controls for the designer that currently has focus. **If Properties shows the wrong thing:** click the control once on the form, not its entry in the code.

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
      Button b = (Button)sender;          // (Button) is a cast — docs/04, “From TextBox to number: Parse”, explains it; read it as “treat sender as a Button”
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

`MessageBox.Show(text)` and `MessageBox.Show(text, title)` return a `DialogResult` — ignore that for now; `docs/05` uses `MessageBoxButtons.YesNo` when the answer matters.

---

## `Clear()`, `Focus()`, and the difference

These three lines are in `btnClear_Click`, and beginners often mix them up:

```csharp
lblMessage.Text = "";   // clear the result label
txtName.Clear();        // clear the text box
txtName.Focus();        // put the cursor back in the text box
```

- `lblMessage.Text = ""` assigns an empty string to the label's `Text` property. A Label has no `Clear()`.
- `txtName.Clear()` calls the TextBox's own method. It is exactly equivalent to `txtName.Text = ""`, but it says "clear this input" more clearly.
- `txtName.Focus()` gives the text box keyboard focus, so the user can start typing immediately. `Focus()` returns `true` if it succeeded and `false` if it did not (for example, if the control is disabled or hidden).
- `txtName.SelectAll()` selects the existing text instead of deleting it. It is useful when you want the user to replace a value rather than start from empty.
- **Do not** use `this.Controls.Clear()` to clear text. That removes the controls themselves from the form. It is a completely different operation.

Order matters: clear first, then focus. If you focus and then clear, the cursor is already in the box and `Clear()` still works, but the intent is clearer in the order above.

---

## Trimming input — `.Trim()`

Users type spaces by accident: `" Anna "` is not `"Anna"`, and an empty-looking box may contain one space. `Trim()` returns a copy with leading/trailing whitespace removed:

```csharp
string name = txtName.Text.Trim();
lblPrompt.Text = "Hej, " + name + "!";
```

The empty-name check needs one `if`; it comes after `MessageBox` below, because that is the first place you need a decision.

`Trim()` does **not** change the TextBox; it returns a new string. You must store the result (`string name = ...`) and use that variable. `TrimStart()`/`TrimEnd()` remove only one side; `Replace(" ", "")` removes spaces inside too. `docs/09` covers the rest of the string methods; `Trim` is the one you need from day one.

**Joining strings:** `"Hej, " + name + "!"` uses `+` to concatenate. That is enough for this lab; `docs/04` explains why `+` with numbers can surprise you and introduces the shorter `$"Hej, {name}!"` form.

---

## `AcceptButton` and `CancelButton`

Two form properties make a form feel professional without any code:

- **`AcceptButton`** — the button that fires when the user presses **Enter**.
- **`CancelButton`** — the button that fires when the user presses **Esc**.

Select the form, then in **Properties** set:

```text
AcceptButton = btnGreet
CancelButton = btnClose
```

You can also set them in code, usually in the form's constructor after `InitializeComponent();`:

```csharp
this.AcceptButton = btnGreet;
this.CancelButton = btnClose;
```

Only one button can be the accept button and one the cancel button. If the form has no accept button, Enter does nothing special. This is not a replacement for the `Click` handler — it simply chooses which existing handler Enter/Esc triggers.

---

## `MessageBox` — a tiny pop-up window

`MessageBox.Show` displays a modal dialog: the user must close it before returning to your form. It is the fastest way to show a result or an error without adding a label.

```csharp
MessageBox.Show("Min första app, version 1.0");                 // text only
MessageBox.Show("Min första app, version 1.0", "Om programmet"); // text + title
```

The return value is a `DialogResult`. With only an OK button you can ignore it. `docs/05` shows the two-button form (`YesNo`) and how to branch on the answer.

For now, know the two-argument form and that the first argument is the message, the second is the title bar.

**Form properties worth knowing now:** `Text` = title bar; `StartPosition` = `CenterScreen`; `FormBorderStyle` = `FixedSingle` (not resizable); `MaximizeBox`/`MinimizeBox`; `AcceptButton` = which button Enter presses; `CancelButton` = which button Esc presses.

---

## A first `if` — just enough for Lab 0

Lab 0 checks whether the name box is empty. That needs one decision, so here is the smallest useful `if`:

```csharp
string name = txtName.Text.Trim();

if (name == "")
{
    MessageBox.Show("Skriv ditt namn först.");
}
else
{
    lblPrompt.Text = "Hej, " + name + "!";
}
```

- `==` compares two values; `=` assigns. Mixing them up is the classic beginner bug.
- The condition `name == ""` is either `true` or `false`. `true` runs the first block; `false` runs the `else` block.
- Braces `{ }` group the lines that belong to each branch.
- `docs/05` is the full chapter on decisions (`&&`, `||`, `switch`, validation). This box is only the shape you need to finish Lab 0.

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

Build `HelloForm` from an empty project. If `docs/00` already left you with a `HelloForm` project, reuse it and skip any step you have already done. Follow the steps in order; each one adds one idea from this lesson.

### Step 1 — the window

1. **File → New → Project → Windows Forms App**, name it `HelloForm`, target `.NET 8` or newer.
2. Select the form. Set `Text` to `HelloForm`, `StartPosition` to `CenterScreen`.
3. Run with **F5**. You should see an empty window with the title `HelloForm`. Close it.

### Step 2 — the input row

1. Drag a **Label** onto the form. Set `(Name)` = `lblPrompt`, `Text` = `Namn:`.
2. Drag a **TextBox** to the right of the label. Set `(Name)` = `txtName`. Delete its `Text` so it starts empty.
3. Run. Type your name into the box. The text stays there; nothing else happens yet. That is correct: a TextBox stores text, but no code is reading it.

### Step 3 — the buttons

1. Drag three **Buttons** below the input row. Set:

   | `(Name)` | `Text` |
   |---|---|
   | `btnGreet` | `Hälsa` |
   | `btnClear` | `Rensa` |
   | `btnClose` | `Stäng` |

2. Drag a **Label** below the buttons. Set `(Name)` = `lblMessage`, `Text` = empty, `Font` = 12pt or larger.
3. Double-click each button and confirm that Visual Studio creates an empty handler in `Form1.cs`. Run once: the buttons still do nothing. That is the whole point of the next step.

### Step 4 — the code

Fill the three handlers:

```csharp
private void btnGreet_Click(object sender, EventArgs e)
{
    lblMessage.Text = "Hej, " + txtName.Text + "!";
}

private void btnClear_Click(object sender, EventArgs e)
{
    lblMessage.Text = "";
    txtName.Clear();
    txtName.Focus();
}

private void btnClose_Click(object sender, EventArgs e)
{
    this.Close();
}
```

Run and test:

- Type `Anna`, click **Hälsa** → label says `Hej, Anna!`.
- Click **Rensa** → label empties, text box empties, cursor is back in the text box.
- Press **Enter** → same as **Hälsa** (after setting `AcceptButton`).
- Press **Esc** → same as **Stäng** (after setting `CancelButton`).

### Step 5 — set Enter and Esc

Select the form. In **Properties**, set `AcceptButton` = `btnGreet` and `CancelButton` = `btnClose`. Run again and test both keys.

### Step 6 — break it on purpose

1. In `Form1.Designer.cs`, find `this.btnGreet.Click += new System.EventHandler(this.btnGreet_Click);` and delete that line. Run. The **Hälsa** button is now dead even though the method still exists. Put the line back (or reattach the event in the designer's ⚡ panel).
2. Rename `lblMessage` to `lblMesage` in the designer but not in the code. Build. Read `CS0103`. Fix the name everywhere.
3. Remove a semicolon from one line. Build. Read `CS1002`.
4. Add `MessageBox.Show("Hej från MessageBox!", "Test");` inside `btnGreet_Click` and run. Close the pop-up, then remove the line.

### Finished when

- You can build the form from scratch without looking at this page.
- You can explain why the button does nothing when the `+=` line is missing.
- You can explain the difference between `txtName.Clear()` and `lblMessage.Text = ""`.
- You can explain what `sender` and `e` are, even if you have not needed them yet.

This is the skeleton of **Lab 1** (`labs/lab1-calculator.md`). If this is your first form, do **Lab 0** (`labs/lab0-helloform.md`) first — it is this exercise with fewer moving parts. You now know the form and the event wiring. Lab 1 also needs arithmetic and parsing (`docs/04`) and four radio buttons in a `GroupBox` (`docs/05`); do those two chapters before the lab. There is no deadline.

> **If a line feels unfamiliar, the explanation above is the reference.** That is normal while learning; scroll up instead of guessing.

---

## Solution — compare after you finish

This is the complete `Form1.cs` for the exercise. The designer work is listed first because the code depends on those exact control names.

### Designer setup

| Control | `(Name)` | `Text` / important properties |
|---|---|---|
| Form | `Form1` | `Text = "HelloForm"`, `StartPosition = CenterScreen` |
| Label | `lblPrompt` | `Text = "Namn:"` |
| TextBox | `txtName` | `Text` empty |
| Button | `btnGreet` | `Text = "Hälsa"` |
| Button | `btnClear` | `Text = "Rensa"` |
| Button | `btnClose` | `Text = "Stäng"` |
| Label | `lblMessage` | `Text` empty, larger font |

Set the form's `AcceptButton` to `btnGreet` and `CancelButton` to `btnClose` in the Properties window. The designer writes those two lines in `Form1.Designer.cs`; you do not need to write them by hand.

### `Form1.cs`

```csharp
using System;
using System.Windows.Forms;

namespace HelloForm
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnGreet_Click(object sender, EventArgs e)
        {
            // Trim first: " Anna " and "Anna" should behave the same.
            string name = txtName.Text.Trim();

            // An empty name is not a greeting. Check before building the text.
            if (name == "")
            {
                MessageBox.Show("Skriv ditt namn först.");
                return;                 // stop this handler; do not overwrite lblMessage
            }

            // "+" joins string pieces. The spaces are part of the text.
            lblMessage.Text = "Hej, " + name + "!";
        }

        private void btnClear_Click(object sender, EventArgs e)
        {
            // Two different things: clear the result, then clear the input.
            lblMessage.Text = "";
            txtName.Clear();

            // Put the cursor back so the user can type immediately.
            txtName.Focus();
        }

        private void btnClose_Click(object sender, EventArgs e)
        {
            // "this" is this Form1 object. Close only this form.
            this.Close();
        }
    }
}
```

### Why it is written this way

- `Trim()` returns a **new** string; the TextBox itself is unchanged. Storing the result in `name` is what makes the check work.
- `return;` is an early exit from a `void` method. Without it, the greeting would still be assigned after the message box.
- `txtName.Clear()` and `lblMessage.Text = ""` look similar but act on different controls. A Label has no `Clear()` method.
- `Focus()` returns `bool`, but the return value is usually ignored. The cursor move is the useful part.
- `sender` and `e` are unused here. They become useful when several buttons share one handler, or when you need the mouse/key information in `e`.
- The `AcceptButton`/`CancelButton` properties are set in the designer because they are fixed for the life of the form. Setting them in the constructor would also work, but the designer is the natural place.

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
