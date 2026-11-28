# 29 — Constructors, copy and aggregation

**Goal:** give your objects a correct start with constructors, copy an object safely, and let one class own a list of another.

**Before this:** `lessons/28-classes-properties.md`

**Time:** 25–30 min.

---

## The idea

A **constructor** is a method with the same name as the class and no return type. It runs once, when you write `new OrderLine(...)`, and its job is to leave the object valid: every field gets a sensible value. Once you declare a constructor, the compiler no longer supplies the empty one, so an object can no longer exist half-filled. **Overloading** means several constructors with different parameter lists; the arguments you pass decide which one runs.

A **copy constructor** takes an object of the same class and copies every field into a new object, so `new OrderLine(other)` gives an independent line — change its `Count` and the first line keeps its own. `OrderLine b = a;` is different: it copies only the reference, so both names point at one object. **Aggregation** means one class holds objects of another as part of itself: an `Order` owns a `List<OrderLine>`. The order does not know how a line is priced; it asks each line for `Total()` and adds up.

## Type it

New Windows Forms project, .NET 8. Add `lstItems` (ListBox) and `lblResult` (Label), then `Form1.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace OrderApp
{
    // One line in an order: a name, a unit price and how many.
    public class OrderLine
    {
        private string name;
        private decimal price;

        public OrderLine(string name, decimal price, int count)   // constructor
        {
            this.name = name;          // this.name is the field, name is the parameter
            this.price = price;
            Count = count;
        }

        public OrderLine(OrderLine other)                          // copy constructor
        { this.name = other.name; this.price = other.price; Count = other.Count; }
        public string Name { get { return name; } }
        public int Count { get; set; }
        public decimal Total() { return price * Count; }
    }

    // An order aggregates lines: it owns a list of them.
    public class Order
    {
        private List<OrderLine> lines = new List<OrderLine>();
        public List<OrderLine> Lines { get { return lines; } }
        public decimal Total()
        { decimal sum = 0; foreach (OrderLine line in lines) sum += line.Total(); return sum; }
    }

    public partial class Form1 : Form
    {
        private Order order = new Order();
        public Form1() { InitializeComponent(); }
        private void Form1_Load(object sender, EventArgs e)
        {
            order.Lines.Add(new OrderLine("Kaffe", 25m, 2));
            OrderLine copy = new OrderLine(order.Lines[0]);   // copy constructor
            copy.Count = 5;                                  // the first line stays at 2
            order.Lines.Add(copy);
            Show();
        }

        private void Show()
        {
            lstItems.Items.Clear();
            foreach (OrderLine line in order.Lines)
                lstItems.Items.Add(line.Count + " x " + line.Name + "  " + line.Total().ToString("C"));
            lblResult.Text = "Totalt: " + order.Total().ToString("C");
        }
    }
}
```

**Why**

- The constructor cannot skip a field, so no `OrderLine` exists with an empty name or a zero price by accident.
- `this.name = name` is needed because the parameter hides the field; `Count = count` needs no `this` because the names differ.
- `new OrderLine(order.Lines[0])` copies the values into a new object. `OrderLine b = a;` would copy only the reference, and `b.Count = 5` would change `a` too.

## Exercise — build it yourself

1. Add `txtName`, `txtPrice`, `txtCount` (TextBox) and `btnAdd` (Button, `Text = "Lägg till"`).
2. Add the overload `public OrderLine(string name, decimal price) : this(name, price, 1) { }` — the rule "a line has a count" stays in one place.
3. Write `btnAdd_Click`: trim the name, parse price and count with `TryParse`, add a line, then call `Show()`. An empty count box makes `TryParse` return `false`, so the guard stops a line without a number.

## Solution — compare after you finish

| Name | Type | Properties |
|---|---|---|
| `txtName` | TextBox | `Text = ""` |
| `txtPrice` | TextBox | `Text = "0"` |
| `txtCount` | TextBox | `Text = "1"` |
| `btnAdd` | Button | `Text = "Lägg till"` |

```csharp
public OrderLine(string name, decimal price) : this(name, price, 1) { }   // in OrderLine

private void btnAdd_Click(object sender, EventArgs e)                    // in Form1
{
    decimal price; int count;
    if (!decimal.TryParse(txtPrice.Text, out price) || !int.TryParse(txtCount.Text, out count))
    { lblResult.Text = "Skriv pris och antal."; return; }

    order.Lines.Add(new OrderLine(txtName.Text.Trim(), price, count));
    Show();          // redraw the list and the total
}
```

**Why**

- `: this(name, price, 1)` runs the three-argument constructor first, so every line passes through the same code.
- `Show()` is called after every change, so the list and the total always describe the same order.
- The form never touches `price`; it creates a line and the order asks the line for its total.

## Check yourself

1. What runs when you write `new OrderLine("Te", 22m, 3)`?
2. `OrderLine a = new OrderLine("Te", 22m, 1); OrderLine b = a; b.Count = 9;` — what is `a.Count`?

**Key:** 1. The three-argument constructor, which sets the name, price and count. 2. `9` — `b` and `a` are the same object; use the copy constructor for an independent line.

**Next:** `lessons/30-tostring-null-forms.md` — print objects with `ToString`, survive `null`, and open a second form.
