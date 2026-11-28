# 15 — Radio buttons, check boxes, ComboBox and ListBox

**Goal:** Let the user choose from fixed options and read the choice from radio buttons, check boxes, a ComboBox and a ListBox.

**Before this:** `lessons/14-switch.md`.

**Time:** 20–30 min.

---

## The idea

These four controls all offer choices that already exist when the form is designed. A **radio button** is one choice out of many: picking one clears the others. A **check box** is independent: it is simply on or off, and several can be on at once. A **ComboBox** is a drop-down list; a **ListBox** shows the same list all the time.

Radio buttons are mutually exclusive **inside their container**. All radios placed directly on a form form one group, so a second question needs a `GroupBox` around its radios. Read a radio or check box through `Checked`, which is a `bool`. ComboBox and ListBox are read through `SelectedIndex`: the first item is `0`, the second is `1`, and `-1` means **nothing is selected**. Fill the options in the designer with the `Items` collection, one option per line. A ComboBox with `DropDownStyle = DropDownList` cannot be typed into, so the user must pick from the list.

## Type it

Create a **Windows Forms App** named `CafeOrder` and build this form:

| Control | Name | Properties |
|---|---|---|
| GroupBox | `grpSize` | `Text` = `Storlek` |
| RadioButton | `radSmall` | `Text` = `Liten`, `Checked` = `True`, inside `grpSize` |
| RadioButton | `radLarge` | `Text` = `Stor`, inside `grpSize` |
| CheckBox | `chkStudent` | `Text` = `Studentrabatt` |
| ComboBox | `cboDrink` | `DropDownList`, Items: `Vatten`, `Kaffe`, `Juice` |
| ListBox | `lstExtras` | Items: `Inget`, `Kanelbulle`, `Kaka` |
| Button | `btnOrder` | `Text` = `Beställ` |
| Label | `lblResult` | `BorderStyle` = `Fixed3D` |

```csharp
private void btnOrder_Click(object sender, EventArgs e)
{
    if (cboDrink.SelectedIndex == -1)   // nothing selected yet
    {
        lblResult.Text = "Välj en dryck.";
    }
    else
    {
        string size = "Stor";
        if (radSmall.Checked)
        {
            size = "Liten";
        }
        string extra = "Inget extra";   // 0 = Inget, 1 = Kanelbulle, 2 = Kaka
        if (lstExtras.SelectedIndex == 1)
        {
            extra = "Kanelbulle";
        }
        else if (lstExtras.SelectedIndex == 2)
        {
            extra = "Kaka";
        }
        string student = "";
        if (chkStudent.Checked)
        {
            student = " Studentrabatt.";
        }
        lblResult.Text = $"{size}, {cboDrink.Text}, {extra}.{student}";
    }
}
```

**Why:**
- `Checked` is `true` exactly when that radio is selected; the group guarantees only one.
- The `-1` check stops "nothing selected" from being read as the first drink.
- Indexes follow the order in `Items`; `1` means Kanelbulle, and `-1` on the list is a valid "Inget".
- `cboDrink.Text` gives the selected drink as a string, so the result line needs no index lookup.

## Exercise — build it yourself

1. Create `BreakfastOrder` with a `grpSize` GroupBox holding `radEgg` (`Ägg, 25 kr`) and `radBacon` (`Bacon, 30 kr`).
2. Add `chkCoffee` (`Kaffe +15 kr`), `cboBread` (`Vitt`, `Graham`) with `DropDownList`, `btnOrder` and `lblResult`.
3. If no bread is selected, show `Välj ett bröd.` and stop; otherwise start from the radio price, add 5 kr for `Graham`, add 15 kr for coffee, and show `Att betala: …` with `:C`.
4. Test each radio, with and without coffee, and with `Graham`.

## Solution — compare after you finish

| Control | Name | Properties |
|---|---|---|
| RadioButton | `radEgg` | `Text` = `Ägg, 25 kr`, `Checked` = `True` |
| RadioButton | `radBacon` | `Text` = `Bacon, 30 kr` |
| CheckBox | `chkCoffee` | `Text` = `Kaffe +15 kr` |
| ComboBox | `cboBread` | `DropDownList`, Items: `Vitt`, `Graham` |
| Button | `btnOrder` | `Text` = `Beställ` |
| Label | `lblResult` | `BorderStyle` = `Fixed3D` |

```csharp
private void btnOrder_Click(object sender, EventArgs e)
{
    if (cboBread.SelectedIndex == -1)
    {
        lblResult.Text = "Välj ett bröd.";
    }
    else
    {
        decimal price = 30m;   // bacon price; egg replaces it below
        if (radEgg.Checked)
        {
            price = 25m;
        }
        if (cboBread.SelectedIndex == 1)   // Graham is the second item
        {
            price = price + 5m;
        }
        if (chkCoffee.Checked)
        {
            price = price + 15m;
        }
        lblResult.Text = $"Att betala: {price:C}";
    }
}
```

**Why:**
- The radios share the `grpSize` container, so they cannot both be checked.
- `Checked = True` starts with egg selected; the 30m default is used only when egg is off.
- `SelectedIndex == -1` is checked before the price, so a missing choice gets a message.
- `Graham` is index `1` because `Vitt` is index `0`.
- Coffee is a check box, so it adds on top of the radio price instead of replacing it.

## Check yourself

1. Two radio buttons sit directly on a form with no GroupBox. Can both be checked at once?
2. What is `cboBread.SelectedIndex` when the user has not chosen anything?

**Key:** 1. No — they are in the same container and form one group. 2. `-1`.

**Next:** `lessons/16-while-do.md` — repeat work with `while` and `do-while`.
