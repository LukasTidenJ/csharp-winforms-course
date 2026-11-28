# 27 — enum and Dictionary

**Goal:** give a fixed set of choices names with an `enum`, and store and look up values by key in a `Dictionary`.

**Before this:** `lessons/26-struct-datetime.md`

**Time:** 25–30 min.

---

## The idea

An **enum** is a type with a fixed list of names. Each name hides a number, and the first name is `0`. Use it for values that cannot be anything else: sizes, statuses, weekdays (`DayOfWeek` from lesson 26 is an enum). Comparing `size == Size.Large` is safer than comparing the text `"Large"`, because a typo becomes a compile error instead of a silent mismatch. An enum variable you never assigned holds `0`, so the first name should be a sensible default.

A **`Dictionary<TKey, TValue>`** stores pairs: a key and a value. You look a value up with `prices[key]`, and the dictionary finds it directly instead of walking a list. `dictionary[key] = value` adds the pair when the key is new and **overwrites** it when the key exists. Reading a key that is missing throws `KeyNotFoundException`, so for user input use `TryGetValue`, which returns `false` instead. `Count` tells you how many pairs you have. Because `SelectedIndex` counts from `0` and an enum counts from `0`, the index of a `ComboBox` can be cast straight to the enum: `(Size)cboChoice.SelectedIndex`. The order of the items must then match the order of the names.

## Type it

New Windows Forms project, .NET 8. Add `cboChoice` (ComboBox, `DropDownList`), `btnShow` (Button, `Text = "Visa"`) and `lblResult` (Label). Then `Form1.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace Kafe
{
    // An enum names a fixed set of values; the first name is 0.
    public enum Size
    {
        Small,          // 0
        Medium,         // 1
        Large           // 2
    }

    public partial class Form1 : Form
    {
        // Key = size, value = extra cost in kronor.
        private Dictionary<Size, decimal> extra = new Dictionary<Size, decimal>();

        public Form1()
        {
            InitializeComponent();
            extra[Size.Small] = 0m;             // indexer adds a new key
            extra[Size.Medium] = 4m;
            extra[Size.Large] = 8m;
            cboChoice.Items.Add("Liten");
            cboChoice.Items.Add("Mellan");
            cboChoice.Items.Add("Stor");
            cboChoice.SelectedIndex = 1;        // Medium
        }

        private void btnShow_Click(object sender, EventArgs e)
        {
            Size size = (Size)cboChoice.SelectedIndex;   // 0, 1, 2 match the names
            decimal cost;
            if (extra.TryGetValue(size, out cost))
            {
                lblResult.Text = size.ToString() + ": +" + cost.ToString("C");
            }
        }
    }
}
```

**Why**

- `Size` is a type, not a string. `size.ToString()` gives `"Medium"` when you need text, and the compiler checks every use of the name.
- `extra[Size.Medium] = 4m;` adds the pair without a separate `Add` call, so the same line also works when you change a price later.
- `TryGetValue` returns `false` instead of throwing when the key is missing — exactly what a `Click` handler needs from user input.
- `SelectedIndex` and the enum share the order `0, 1, 2`, which is why the cast is legal and readable.

## Exercise — build it yourself

1. Add `cboDrink` (ComboBox, `DropDownList`) next to `cboChoice`, and a field `private Dictionary<string, decimal> prices = new Dictionary<string, decimal>();`.
2. In the constructor, add `prices["Kaffe"] = 25m;`, `prices["Te"] = 22m;`, `prices["Juice"] = 30m;` and the three matching items to `cboDrink`, then `cboDrink.SelectedIndex = 0;`.
3. In `btnShow_Click`, look up `cboDrink.Text` with `TryGetValue`. If it is missing, show `"Vi har ingen " + cboDrink.Text + "."` and return.
4. Add the size's extra cost to the drink price and show the total with `ToString("C")`.

## Solution — compare after you finish

| Name | Type | Properties |
|---|---|---|
| `cboDrink` | ComboBox | `DropDownList`, `Items` = Kaffe, Te, Juice |

```csharp
// New field next to the size dictionary:
private Dictionary<string, decimal> prices = new Dictionary<string, decimal>();

// New lines in the constructor, after the size lines:
prices["Kaffe"] = 25m;              // indexer adds the key
prices["Te"] = 22m;
prices["Juice"] = 30m;
cboDrink.Items.Add("Kaffe");        // same order as the prices above
cboDrink.Items.Add("Te");
cboDrink.Items.Add("Juice");
cboDrink.SelectedIndex = 0;

// The whole handler, rewritten:
private void btnShow_Click(object sender, EventArgs e)
{
    Size size = (Size)cboChoice.SelectedIndex;
    decimal basePrice;
    if (!prices.TryGetValue(cboDrink.Text, out basePrice))
    {
        lblResult.Text = "Vi har ingen " + cboDrink.Text + ".";
        return;
    }
    decimal extraCost;
    extra.TryGetValue(size, out extraCost);    // every size is in this dictionary
    decimal total = basePrice + extraCost;
    lblResult.Text = cboDrink.Text + " " + size.ToString() + ": " + total.ToString("C");
}
```

**Why**

- The dictionary replaces a long `if (drink == "Kaffe") … else if …` chain; adding a drink means adding one line.
- `TryGetValue` covers the case where the user typed a drink that is not in the menu, without a second `ContainsKey` lookup.
- The second `TryGetValue` for the size can ignore its result, because every `Size` value was added in the constructor.

## Check yourself

1. Why is `Size.Medium` safer than the string `"Medium"`?
2. What happens when you read `prices["Saft"]` and that key was never added?

**Key:** 1. The compiler checks the name, so a typo cannot compile; strings fail silently at run time. 2. A `KeyNotFoundException` is thrown — use `TryGetValue` or `ContainsKey` first.

**Next:** `lessons/28-classes-properties.md` — put fields and rules together in your own class.
