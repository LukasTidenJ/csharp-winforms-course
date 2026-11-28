# 30 — ToString, null and a dialog form

**Goal:** decide how your objects print, survive values that are missing, and open a second form that returns a result.

**Before this:** `lessons/29-constructors-copy-aggregation.md`

**Time:** 25–30 min.

---

## The idea

Every object has a `ToString()`, because every class inherits it from `object`. The inherited version prints the type name, which is useless in a list box. When you write `public override string ToString()` in your class, you replace it: the list box, `"text " + c` and `Console` all call your version, so the object prints one readable line.

A reference variable can hold **null**, meaning "no object at all". Calling anything on null throws `NullReferenceException` and stops the program, so a method that may find nothing should say so by returning `null`. Check with `if (x != null)`, or use **`?.`** which skips the call when the left side is null, and **`??`** which supplies a fallback value: `found?.Phone ?? "(ingen träff)"`. `ShowDialog()` opens a form modally — the call waits until the dialog closes, and returns a `DialogResult`. `DialogResult.OK` means the user confirmed, anything else means cancel; data the dialog collected is read from its properties after the call, never before.

## Type it

New Windows Forms project, .NET 8. Add `txtName`, `txtPhone` (TextBox), `btnAdd`, `btnFind` (Button), `lstItems` (ListBox) and `lblResult` (Label), then `Form1.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace KundApp
{
    public class Customer
    {
        private string name;
        private string phone;
        public Customer(string name, string phone) { this.name = name; this.phone = phone; }
        public string Name { get { return name; } }
        // ToString decides what a list box and string concatenation show.
        public override string ToString() { return name + "  " + phone; }
    }

    public partial class Form1 : Form
    {
        private List<Customer> customers = new List<Customer>();
        public Form1() { InitializeComponent(); }

        private void btnAdd_Click(object sender, EventArgs e)
        {
            if (txtName.Text.Trim().Length == 0) { lblResult.Text = "Skriv ett namn."; return; }
            Customer c = new Customer(txtName.Text.Trim(), txtPhone.Text.Trim());
            customers.Add(c);
            lstItems.Items.Add(c);                    // the list box asks c.ToString()
            lblResult.Text = "Tillagd: " + c;         // so does this concatenation
        }

        // Returns null when nothing matches: a method can report "no object".
        private Customer Find(string name)
        {
            foreach (Customer c in customers)
                if (c.Name == name) return c;
            return null;
        }

        private void btnFind_Click(object sender, EventArgs e)
        {
            Customer found = Find(txtName.Text.Trim());
            lblResult.Text = found?.Phone ?? "(ingen träff)";   // ?. and ?? together
        }
    }
}
```

**Why**

- `override` is required because `object` already has `ToString()`; without it your method would be a new, unrelated method and the list box would keep printing `KundApp.Customer`.
- `Find` returns `null` instead of an empty `Customer`, so "found nothing" is a value the form can check instead of a crash.
- `found?.Phone` reads `Phone` only when `found` is not null; `?? "(ingen träff)"` covers the null result in the same expression. Write `Find("")` and see the fallback, because nothing matches.

## Exercise — build it yourself

1. **Project → Add Form (Windows Forms)**, name it `Form2`. Add `txtNote` (TextBox, `Multiline = true`), `btnOk` (`Text = "OK"`) and `btnCancel` (`Text = "Avbryt"`).
2. In `Form2`'s constructor set `btnOk.DialogResult = DialogResult.OK;` and `btnCancel.DialogResult = DialogResult.Cancel;` — clicking either button now closes the dialog and sets its result.
3. Give `Form2` the property `public string Note { get { return txtNote.Text; } }`.
4. Add `btnDetails` (`Text = "Anteckning"`) to Form1. If nothing is selected in `lstItems`, show "Välj en kund först.". Otherwise open the dialog and show `dlg.Note` only when the result is `DialogResult.OK` — test Cancel and check that the label stays unchanged.

## Solution — compare after you finish

| Name | Form | Type | Properties |
|---|---|---|---|
| `txtNote` | Form2 | TextBox | `Multiline = true` |
| `btnOk` | Form2 | Button | `Text = "OK"` |
| `btnCancel` | Form2 | Button | `Text = "Avbryt"` |

```csharp
public partial class Form2 : Form
{
    public Form2()
    {
        InitializeComponent();
        btnOk.DialogResult = DialogResult.OK;       // closes the dialog with OK
        btnCancel.DialogResult = DialogResult.Cancel;
    }
    public string Note { get { return txtNote.Text; } }
}

// In Form1 — btnDetails_Click:
private void btnDetails_Click(object sender, EventArgs e)
{
    if (lstItems.SelectedIndex < 0) { lblResult.Text = "Välj en kund först."; return; }

    Form2 dlg = new Form2();
    DialogResult result = dlg.ShowDialog();         // waits here until the dialog closes
    if (result == DialogResult.OK) lblResult.Text = "Anteckning: " + dlg.Note;  // data, read afterwards
    else lblResult.Text = "Avbrutet.";
}
```

**Why**

- `ShowDialog()` blocks until the user closes the dialog, so the next line can already read `dlg.Note` — the object still exists after the form is gone.
- Comparing with `DialogResult.OK` is the difference between "the user confirmed" and "the user changed their mind"; the cancel branch deliberately ignores `Note`.
- `lstItems.SelectedIndex < 0` is checked before `dlg` is created, so no dialog opens when there is no customer.

## Check yourself

1. What does `lstItems.Items.Add(c)` display, and which method decides it?
2. `Customer c = null; lblResult.Text = c?.Name ?? "tomt";` — what is shown, and what would `c.Name` alone do?

**Key:** 1. The line your `ToString()` returns, because the list box calls `ToString()` on the object. 2. `tomt` — `?.` returns null without calling `Name`, then `??` uses the fallback; `c.Name` alone throws `NullReferenceException`.

**Next:** `lessons/31-inheritance.md` — let one class build on another and reuse its members.
