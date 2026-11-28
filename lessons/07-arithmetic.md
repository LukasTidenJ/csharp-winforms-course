# 07 — Arithmetic

**Goal:** Compute with `+ - * / %`, predict integer division, and read the result of precedence and string concatenation.

**Before this:** `lessons/06-variables-types.md` — you can declare variables of the right type.

**Time:** 20–30 min.

---

## The idea

C# uses the symbols you already know: `+` add, `-` subtract, `*` multiply, `/` divide, `%` remainder. The result of `int` with `int` is an `int`; mix in a `decimal` and the result is a `decimal`. That single rule explains almost every surprise in this lesson.

**Integer division truncates.** `7 / 2` is `3`, not `3.5`. The decimal part is thrown away, not rounded. To get `3.5`, at least one side must be a decimal type: `7 / 2.0`, `7m / 2`, or `(decimal)7 / 2`. The `%` operator gives what is left over: `7 % 2` is `1`.

**Precedence** decides what happens first: `()` first, then `* / %`, then `+ -`. So `2 + 3 * 4` is `14`, while `(2 + 3) * 4` is `20`. When you are unsure, add parentheses — they cost nothing and make the intent visible.
`+` has a second job: if either side is a `string`, it **joins text** instead of adding. `"Antal: " + 3` becomes `"Antal: 3"`. That is how you build a readable line for a label. Watch the order: `1 + 2 + " kr"` is `"3 kr"`, because the two numbers are added before the string appears.

## Type it

Designer: one `Form` with three labels (`lblTotal`, `lblEach`, `lblLine`) and one button (`btnCalculate`, `Text = "Räkna"`).

```csharp
using System;
using System.Windows.Forms;

namespace ArithmeticDemo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnCalculate_Click(object sender, EventArgs e)
        {
            int quantity = 3;
            decimal unitPrice = 12.50m;
            // decimal * int: the int is widened, so the result is decimal.
            decimal total = quantity * unitPrice;
            // int / int stays int: 7 / 2 is 3, and % gives the leftover 1.
            int slices = 7;
            int people = 2;
            int each = slices / people;
            int leftOver = slices % people;
            // 2 + 3 * 4 is 14 because * runs before +.
            int precedence = 2 + 3 * 4;
            lblTotal.Text = total.ToString();
            lblEach.Text = each.ToString();
            lblLine.Text = "Each gets " + each + ", left over " + leftOver
                         + ". Precedence gives " + precedence + ".";
        }
    }
}
```

## Exercise — build it yourself

Build a tiny receipt called `ReceiptDemo`. Everything is fixed in code for now; you change the literals and re-run.

1. Create the project and add four labels: `lblItem`, `lblSubtotal`, `lblVat`, `lblTotal`, plus a button `btnShow` with `Text = "Visa kvitto"`.
2. In the `Click` handler, declare `int quantity = 4;` and `decimal unitPrice = 9.90m;`.
3. Compute `subtotal` as quantity times unit price, and `vat` as 25 % of the subtotal (`subtotal * 0.25m`).
4. Compute `total` as subtotal plus vat.
5. Fill the labels. Put the item name and the quantity in one sentence with `+`, and show the three money values with `ToString()`.
6. Run it once. Then change `quantity` to `5`, predict the new total in your head, and run again to check.

## Solution — compare after you finish

| Control | Type | Property to set |
|---|---|---|
| `lblItem`, `lblSubtotal`, `lblVat`, `lblTotal` | Label | `Text = ""` |
| `btnShow` | Button | `Text = "Visa kvitto"` |

```csharp
using System;
using System.Windows.Forms;

namespace ReceiptDemo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnShow_Click(object sender, EventArgs e)
        {
            // Input values live here for now; lesson 8 reads them from TextBoxes.
            int quantity = 4;
            decimal unitPrice = 9.90m;
            // decimal arithmetic keeps the öre exact.
            decimal subtotal = quantity * unitPrice;
            decimal vat = subtotal * 0.25m;
            decimal total = subtotal + vat;
            // "+" with a string on either side joins text instead of adding.
            lblItem.Text = "Kaffe x " + quantity + " (" + unitPrice + " kr/st)";
            lblSubtotal.Text = subtotal.ToString();
            lblVat.Text = vat.ToString();
            lblTotal.Text = total.ToString();
        }
    }
}
```

**Why**

- `quantity * unitPrice` mixes `int` and `decimal` safely; C# widens the `int` and returns a `decimal`.
- `0.25m` keeps the whole calculation in `decimal`; writing `0.25` would make `vat` a `double` and the assignment to a `decimal` would not compile.
- `"Kaffe x " + quantity` works because the left side is already a `string`, so `+` means “join”.
- `unitPrice` inside a string join calls `ToString()` implicitly — inside text, C# converts for you.
- Keeping subtotal, vat, and total as separate variables makes each step checkable; you can display them one at a time while debugging.

## Check yourself

1. What is `9 / 2`, and what is `9 / 2.0`?
2. What does `"Sum: " + 2 + 3` produce, and why is it not `"Sum: 5"`?

**Key:** 1. `4` (integer division truncates) and `4.5` (one side is a `double`). 2. `"Sum: 23"` — the string is joined first, then `3` is joined as text.

**Next:** `lessons/08-parse-tryparse.md` — turn what the user typed into a number, without crashing.
