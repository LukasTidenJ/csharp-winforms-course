# 09 — Formatting output

**Goal:** Show numbers the way a person expects: two decimals, a currency symbol, and several lines inside one label.

**Before this:** `lessons/08-parse-tryparse.md` — you can read a number out of a TextBox with `TryParse`.

**Time:** 20–30 min.

---

## The idea

`ToString()` with no argument gives the shortest text that still represents the value: `19.9` stays `19.9`, and `1234.5` stays `1234.5`. That is fine for debugging and wrong for a receipt. A **format string** tells `ToString` how to write the number:

```csharp
decimal total = 1234.5m;
total.ToString("F2")   // "1234,50"   fixed two decimals, no group separator
total.ToString("N2")   // "1 234,50"  two decimals plus thousands separator
total.ToString("C")    // "1 234,50 kr"  currency, from Windows' regional settings
```

The exact punctuation comes from the machine's regional settings, so a Swedish Windows uses a comma as the decimal separator and `kr` for `"C"`. Do not hard-code `" kr"` in the format string; let `"C"` do it.

**String interpolation** builds a line without `+` chains. Put `$` before the quote and write expressions inside `{ }`:

```csharp
lblTotal.Text = $"Totalt: {total:C}";
```

Inside the braces you can also give a format after a colon: `{total:N2}`. Interpolation and `ToString("N2")` produce the same text; interpolation is easier to read when a sentence surrounds the number.

A **newline** inside a string is written `\n`. A Label shows it as a line break, so one label can hold a small receipt. Set the label's `AutoSize` to `true` (the default) and it grows to fit all the lines.

## Type it

Designer: one `Form` with `lblReceipt` and `btnShow` (`Text = "Visa"`). Make `lblReceipt` wide enough for a sentence.

```csharp
using System;
using System.Windows.Forms;

namespace FormatDemo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnShow_Click(object sender, EventArgs e)
        {
            decimal price = 19.9m;
            int quantity = 3;
            decimal total = price * quantity;

            // $ turns the string into a template; {value:format} formats the value.
            // \n is a line break inside the string.
            lblReceipt.Text = $"Enhet: {price:C}\n"
                            + $"Antal: {quantity}\n"
                            + $"Totalt: {total:C}\n"
                            + $"Totalt utan valuta: {total:N2}";
        }
    }
}
```

The label now shows four lines. Change `quantity` and run again — only the numbers move, the layout stays.

## Exercise — build it yourself

Build `PriceTag`, a small form that formats one price three ways.

1. Create the project with `txtPrice`, `lblReceipt`, `lblFixed`, `lblNumber`, and a button `btnShow` (`Text = "Formatera"`).
2. In the handler, declare `decimal price;` and read it with `decimal.TryParse(txtPrice.Text, out price);`.
3. Set `quantity` to `3` and compute `total = price * quantity`.
4. Fill `lblReceipt` with three lines using interpolation and `\n`: unit price with `"C"`, quantity, total with `"C"`.
5. Fill `lblFixed` with `total.ToString("F2")` and `lblNumber` with `total.ToString("N2")`.
6. Run with `19,90`, then with `1234,5`, and compare the last two labels.

## Solution — compare after you finish

| Control | Type | Property to set |
|---|---|---|
| `txtPrice` | TextBox | `Text = "19,90"` |
| `lblReceipt` | Label | `Text = ""` |
| `lblFixed` | Label | `Text = ""` |
| `lblNumber` | Label | `Text = ""` |
| `btnShow` | Button | `Text = "Formatera"` |

```csharp
using System;
using System.Windows.Forms;

namespace PriceTag
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnShow_Click(object sender, EventArgs e)
        {
            // TryParse keeps bad input from crashing; a failure leaves 0.
            decimal price;
            decimal.TryParse(txtPrice.Text, out price);

            int quantity = 3;
            decimal total = price * quantity;

            // One label, three lines: \n separates them, {value:C} adds the currency.
            lblReceipt.Text = $"Pris/st: {price:C}\n"
                            + $"Antal: {quantity}\n"
                            + $"Totalt: {total:C}";

            // The same number, two different format strings.
            lblFixed.Text = "F2: " + total.ToString("F2");
            lblNumber.Text = "N2: " + total.ToString("N2");
        }
    }
}
```

**Why**

- `"C"` chooses the currency symbol and decimal separator from Windows, so the form looks native without extra code.
- `"F2"` always shows exactly two decimals but never a thousands separator; `"N2"` adds the separator, which is what a total wants.
- Interpolation puts the sentence and the value in one place, so you can see the final text while reading the code.
- `\n` inside the string is a real line break; the label's automatic sizing turns it into visible lines.
- Building the receipt in one assignment means the label is updated once, with no half-finished text flashing on screen.

## Check yourself

1. What is the difference between `"F2"` and `"N2"` for `1234.5`?
2. Why is `$"Totalt: {total:C}"` better than `"Totalt: " + total + " kr"`?

**Key:** 1. `"F2"` gives `1234,50`; `"N2"` gives `1 234,50` with a thousands separator. 2. `"C"` follows the machine's currency and separator settings instead of assuming `kr`, and it always shows the right number of decimals.

**Next:** `lessons/10-fields-debugging.md` — keep a value alive between clicks, and watch it change in the debugger.
