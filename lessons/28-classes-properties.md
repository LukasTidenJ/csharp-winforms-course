# 28 — Classes and properties

**Goal:** write your own class with private fields, guarded properties and a static member, and create objects from it.

**Before this:** `lessons/27-enum-dictionary.md`

**Time:** 25–30 min.

---

## The idea

A **class** is a type you design yourself. It bundles **fields** (the data) with **properties** (the official way in and out) and methods (what the object can do). An **object** is one thing made from the class: `new Product()` builds one, and you may build thousands, each with its own fields. The class is the drawing; the object is the house.

A **property** looks like a field from the outside (`p.Price = 25m`) but runs code inside: a `get` block returns the value and a `set` block receives it as `value`. That lets the class protect itself — the `Price` setter below ignores negative numbers. A `private` field can only be touched by the class itself; `public` members are the outside world's door. Without the setter's `if`, one bad input could put a nonsense value into every calculation that follows.

A **static** member belongs to the class, not to an object: `Product.VatRate` is one number shared by all products, so changing it once changes every price. An **automatic property** (`public string Name { get; set; }`) is shorthand for a hidden private field plus a plain get and set, used when no rule is needed.

## Type it

New Windows Forms project, .NET 8. Add `txtName`, `txtPrice` (TextBox), `btnAdd` (Button, `Text = "Lägg till"`), `btnVat` (Button, `Text = "Moms 12%"`), `lstItems` (ListBox) and `lblResult` (Label). Then `Form1.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace Butik
{
    // A class bundles data (fields) with the rules for changing it (properties).
    public class Product
    {
        private decimal price;
        public static decimal VatRate = 1.25m;      // one value for all products
        public string Name { get; set; }             // automatic property: no rule
        public decimal Price
        {
            get { return price; }
            set { if (value >= 0) price = value; }   // a negative price is ignored
        }
    }

    public partial class Form1 : Form
    {
        private List<Product> products = new List<Product>();
        public Form1() { InitializeComponent(); }
        private void btnAdd_Click(object sender, EventArgs e)
        {
            decimal price;
            if (txtName.Text.Trim().Length == 0 || !decimal.TryParse(txtPrice.Text, out price))
            { lblResult.Text = "Skriv namn och pris."; return; }

            Product p = new Product();       // an object made from the class
            p.Name = txtName.Text;           // the automatic property takes anything
            p.Price = price;                 // this setter checks the value
            products.Add(p);                 // the list keeps the reference
            ShowProducts();
        }

        private void btnVat_Click(object sender, EventArgs e)
        {
            Product.VatRate = 1.12m;         // one change reaches every object
            ShowProducts();
        }

        private void ShowProducts()
        {
            lstItems.Items.Clear();
            foreach (Product p in products)
                lstItems.Items.Add(p.Name + "  " + p.Price.ToString("C") +
                                   "  med moms " + (p.Price * Product.VatRate).ToString("C"));
            lblResult.Text = products.Count + " varor, moms " + Product.VatRate.ToString("F2");
        }
    }
}
```

**Why**

- `p.Price = -5m;` would be ignored, because the `set` block guards the field. Every later calculation can then trust `price`.
- `Name` is automatic, so it accepts any text; `Price` is guarded, so it cannot. Pick per property.
- `Product.VatRate` is written with the class name, which signals that it is shared, not per-object. `p.VatRate` would compile but misleads the reader.
- `new Product()` gives a fresh object; `products.Add(p)` stores a reference to that object, not a copy of it.

## Exercise — build it yourself

1. Add `txtStock` (TextBox) and read it in `btnAdd_Click` with `int.TryParse`; treat a failed parse as `0`.
2. Give `Product` a private field `stock` and a `public int Stock` property whose setter refuses negative numbers.
3. Add `public bool InStock() { return stock > 0; }`.
4. Set `p.Stock` in the handler, print `"  SLUT"` after the price when `InStock()` is false, and check that a stock of `-3` becomes `0`.

## Solution — compare after you finish

| Name | Type | Properties |
|---|---|---|
| `txtStock` | TextBox | `Text = "0"` |

```csharp
// Inside Product, next to Price:
private int stock;
public int Stock
{
    get { return stock; }
    set { if (value >= 0) stock = value; }      // same guard as Price
}
public bool InStock() { return stock > 0; }
// Inside btnAdd_Click, before products.Add(p):
int stock;
if (!int.TryParse(txtStock.Text, out stock)) stock = 0;   // 0 is a safe default
p.Stock = stock;
// The list line in ShowProducts:
lstItems.Items.Add(p.Name + "  " + p.Price.ToString("C") +
                   (p.InStock() ? "" : "  SLUT"));
```

**Why**

- The `Stock` property repeats the pattern from `Price`: one rule, in one place, for every object.
- `InStock()` asks the object about itself instead of making the form read `p.Stock` and compare — the form stays about layout.
- A missing stock value becomes `0` instead of a crash, so the list still shows something sensible.
- The conditional is only for display; the real rule lives in the setter, where no form can skip it.

## Check yourself

1. What is the difference between a field and a property?
2. Why does `Product.VatRate` use the class name rather than an object name?

**Key:** 1. A field stores data; a property is code (`get`/`set`) that controls access to it. 2. `static` members belong to the class and are shared by every object.

**Next:** `lessons/29-constructors-copy-aggregation.md` — give objects a correct start and let one object own others.
