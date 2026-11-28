# 10 — Fields and debugging

**Goal:** Keep a value alive between button clicks with a field, and watch values change with breakpoints and single-stepping.

**Before this:** `lessons/09-formatting.md` — you can parse input and format the result.

**Time:** 25–35 min.

---

## The idea

A variable declared **inside** a method is a **local variable**. It is created when the method starts and destroyed when the method ends. Two clicks on the same button therefore get two fresh locals; anything you stored in the first one is gone.

A **field** is declared directly in the class, outside every method:

```csharp
public partial class Form1 : Form
{
    private decimal total = 0m;   // field: one box for the whole form
    ...
}
```

The field lives as long as the form object, which is the whole time the window is open. Every handler in the class can read and change it, so a click can add to what the previous click stored. That is the difference between “a value for one click” and “a value for the session”.

**Scope** means where a name can be seen. A local is visible only inside its own method — another handler cannot use it. A field is visible in every method of the class. Declare things as locally as possible, and promote to a field only when a value must survive between events. Fields get a default when the form is created (`0` for numbers, `false` for `bool`), but write the starting value anyway so the reader sees it.

**Debugging** is how you check what the code actually does instead of guessing. Click in the left margin of a line (or press **F9**) to set a **breakpoint** — a red dot. Run with **F5**; execution stops on that line before it runs. Hover a variable to see its value, or open **Debug → Windows → Locals**. **F10** runs the current line and stops on the next one; **F11** does the same but steps *into* a method call. **Shift+F5** stops the program. This is the fastest way to answer “what is `total` right now?”.

## Type it

Designer: one `Form` with `lblCount` and `btnCount` (`Text = "Klicka"`).

```csharp
using System;
using System.Windows.Forms;

namespace FieldDemo
{
    public partial class Form1 : Form
    {
        // Field: created with the form, survives every click.
        private int clickCount = 0;

        public Form1()
        {
            InitializeComponent();
        }

        private void btnCount_Click(object sender, EventArgs e)
        {
            // No local int here — the field is the memory between clicks.
            clickCount = clickCount + 1;
            lblCount.Text = "Klick: " + clickCount;
        }
    }
}
```

Set a breakpoint on the `clickCount = ...` line, press F5, and click the button three times. Each time execution stops, hover `clickCount`: it reads 0, then 1, then 2 before the line runs.

## Exercise — build it yourself

Build `RunningTotal`, a till that adds one amount per click.

1. Create the project with `txtAmount`, `btnAdd` (`Text = "Lägg till"`), `btnReset` (`Text = "Nollställ"`), `lblTotal`, and `lblCount`.
2. Add two fields to the form class: `private decimal total = 0m;` and `private int count = 0;`.
3. In the `btnAdd` handler, parse `txtAmount.Text` into a local `decimal amount`, add it to `total`, and add 1 to `count`.
4. Show `total` with `"C"` in `lblTotal` and `"Antal: " + count` in `lblCount`. Then `Clear()` and `Focus()` the text box.
5. In `btnReset`, set both fields back to zero and update both labels.
6. Set a breakpoint on the line that adds to `total`. Run, enter `10`, click Add, step with F10, and watch `total` in the Locals window. Do it again with `5` and confirm it reaches 15.

## Solution — compare after you finish

| Control | Type | Property to set |
|---|---|---|
| `txtAmount` | TextBox | `Text = ""` |
| `btnAdd` | Button | `Text = "Lägg till"` |
| `btnReset` | Button | `Text = "Nollställ"` |
| `lblTotal` | Label | `Text = "0,00 kr"` |
| `lblCount` | Label | `Text = "Antal: 0"` |

```csharp
using System;
using System.Windows.Forms;

namespace RunningTotal
{
    public partial class Form1 : Form
    {
        // Fields: the till's memory. They belong to the form, not to a click.
        private decimal total = 0m;
        private int count = 0;

        public Form1()
        {
            InitializeComponent();
        }

        private void btnAdd_Click(object sender, EventArgs e)
        {
            // Local: only needed inside this one click.
            decimal amount;
            decimal.TryParse(txtAmount.Text, out amount);

            // Read the field, change it, write it back — the new value survives.
            total = total + amount;
            count = count + 1;

            lblTotal.Text = total.ToString("C");
            lblCount.Text = "Antal: " + count;

            txtAmount.Clear();
            txtAmount.Focus();
        }

        private void btnReset_Click(object sender, EventArgs e)
        {
            // Same fields, visible from a second handler because they are class members.
            total = 0m;
            count = 0;

            lblTotal.Text = total.ToString("C");
            lblCount.Text = "Antal: 0";
            txtAmount.Focus();
        }
    }
}
```

**Why**

- `total` and `count` are fields because their values must outlive a single click; `amount` is a local because one click is all it is for.
- `total = total + amount` reads the old field value, adds, and stores it back — the pattern every running sum uses.
- `btnReset` can see the fields even though it never declared them, because scope includes the whole class.
- Starting each field with `0m` / `0` documents the initial state instead of relying on the default.
- The breakpoint plus F10 shows the field changing between two clicks, which is the proof that a field, not a local, is doing the remembering.
- If you moved `decimal total = 0m;` into the handler, the till would reset to zero on every click — try it once and watch the label.

## Check yourself

1. Why does a total declared inside the `Click` handler always show only the last amount?
2. You set a breakpoint on `total = total + amount;` and press F10. Has the line already run when execution pauses on the next line?

**Key:** 1. The local is destroyed when the handler ends, so every click starts from a new zero. 2. Yes — F10 runs the highlighted line and stops on the following one, so the new `total` is already stored.

**Next:** `lessons/11-if-else.md` — let the program choose between two paths with `if` and `else`.
