# 12 — Ch 11: More about classes

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Upgrade `Product` with `ToString`, a clone, and an `Order`; prove the clone is independent.
> **Optional book:** Ch 11 §11.1–11.10 (pp. 685–742), all sections.
> **Time:** 2–3 h.
> **You are done when:** `lst.Items.Add(product)` shows something readable, `null` no longer crashes your form, and you can explain shallow vs deep copy with a `List` field.

---

## Chapter summary — read this first

This chapter adds the class features that make real programs maintainable. If you remember one thing: **`ToString()` is what the debugger, ListBox, and interpolation use to describe your object.**

- Methods can **return objects**, not just numbers.
- **`override ToString()`** gives your class a readable text form.
- **`null`** means “no object”; guard with `?.`, `??`, and `IsNullOrEmpty`.
- **`this`** refers to the current object.
- A **copy constructor** copies an object; shallow copies share a list, deep copies duplicate it.
- **Object initializers** set properties after `new`; `init` properties can only be set then.
- **Mutable** objects change after creation; **immutable** objects do not.
- **Aggregation** means one class owns another object as a field.
- **Anonymous objects** are temporary objects with no class name.

Read the sections, then upgrade your Product class in the exercise at the end.

---

## Returning objects

```csharp
private Product CreateDefaultProduct()
{
    return new Product("Okänd", 0m, 0);      // returns the REFERENCE
}

Product p = CreateDefaultProduct();          // p points at the new object
```

Returning an object is cheap (a reference) and does **not** copy it. Two calls return two different objects; assigning the result twice aliases the same one. A method can also return `null` to mean "nothing found" — then the caller must check (next section).

**Factory pattern in one sentence:** a method that builds and returns a configured object, so the caller does not repeat the constructor arguments. Useful in labs for "create from text fields" or "create sample data".

---

## `ToString` — the one override you must know

```csharp
public class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }

    public override string ToString()
    {
        return $"{Name} ({Price:C})";
    }
}
```

What it buys you:

```csharp
Product p = new Product { Name = "Kaffe", Price = 49.90m };
lbl.Text = p.ToString();          // "Kaffe (49,90 kr)"
lbl.Text = p.ToString();          // same
lbl.Text = $"{p}";                // interpolation calls ToString()
lstProducts.Items.Add(p);         // ListBox calls ToString() — readable rows!
Console.WriteLine(p);             // also ToString()
```

Without the override you get the type name: `"Lab4.Product"`. That is the single most common "why does my list look wrong?" bug in the labs.

- Signature must be exactly `public override string ToString()` — `override`, no parameters, returns `string`.
- If you write `public string ToString()` without `override`, the compiler warns (`CS0114`: hides inherited member) and **interpolation still calls the base version** in some contexts. Always `override`.
- Every class inherits `ToString` from `object` (`docs/13` explains inheritance; `object` is the root of everything). The `override` keyword is explained properly in `docs/13`; for now copy the signature exactly and remember that you are replacing the inherited version.
- Keep it short and stable; it is for debugging/display, not for round-trip serialisation (that needs a real format).

---

## `null`

```csharp
Product p = null;           // no object
// p.Name                   // NullReferenceException at runtime

if (p != null)
    lbl.Text = p.Name;

lbl.Text = p?.Name ?? "inget objekt";     // null-conditional + null-coalescing
int? maybe = p?.Quantity;                 // int? (nullable int), null if p is null
```

- `null` is a valid value for every **reference type** (`class`, `string`, arrays, `List<T>`, `Form`). Not for `int`, `double`, `bool`, `struct` — unless you use `int?` (`Nullable<int>`).
- Calling **anything** on `null` throws `NullReferenceException` — the most common runtime error in C#. The stack trace points at the line, not the cause; the cause is an earlier missing assignment or a lookup that returned `null`.
- `?.` (null-conditional): if the left side is null, the whole expression is null instead of throwing. `p?.Name` is `string` (or null).
- `??` (null-coalescing): `a ?? b` gives `a` if non-null, otherwise `b`.
- `string.IsNullOrEmpty(s)` checks `null` or `""`; `string.IsNullOrWhiteSpace(s)` also treats spaces/tabs/newlines as empty, which is usually what a form wants. For collections, `list?.Count ?? 0`.
- `null` is **not** `""` and not `0`. A `TextBox.Text` is `""` when empty, never null.

---

## `this`

```csharp
public class Order
{
    private List<OrderLine> _lines = new List<OrderLine>();

    public void AddLine(OrderLine line)
    {
        _lines.Add(line);
        line.Order = this;             // pass the current object
    }

    public Order Clone()
    {
        return new Order(this);        // pass self to the copy constructor
    }
}
```

- Inside an instance member, `this` is the current object.
- Uses: disambiguate a field from a parameter (`this._name = name;`), chain constructors (`: this(...)`), pass the whole object to another method/class.
- `this` does not exist in a `static` method. `this.Close()` on a form is the same `this` — the form object.

---

## Copying objects

```csharp
Product original = new Product("Kaffe", 49.90m, 1);
Product alias    = original;              // SAME object — not a copy
Product copy     = new Product(original); // copy constructor — new object

public Product(Product other)             // copy constructor
{
    _name = other._name;
    _price = other._price;
    _quantity = other._quantity;
}
```

**Shallow vs deep:** a copy constructor that copies a `List<OrderLine>` field by reference shares the list:

```csharp
public Order(Order other)
{
    _lines = other._lines;        // SHALLOW: both orders share one list — bug
    _lines = new List<OrderLine>(other._lines);   // DEEP: independent list of the SAME line objects
}
```

Truly deep copying also clones each `OrderLine`. For this course: know the difference, and deep-copy collections of value-like data; do not attempt recursive deep copies of object graphs.

`MemberwiseClone()` gives a shallow copy automatically — rarely worth it in lab code.

---

## Object initializers

```csharp
Product p = new Product
{
    Name = "Kaffe",
    Price = 49.90m,
    Quantity = 10
};
```

- Calls the **parameterless constructor**, then assigns each property. So the class needs an accessible parameterless constructor — if you only wrote `Product(string, decimal, int)`, this fails to compile.
- Equivalent to `new Product(); p.Name = ...;` but one expression, and it works nicely inside a `List` initialiser:
  ```csharp
  List<Product> products = new List<Product>
  {
      new Product { Name = "Kaffe", Price = 49.90m },
      new Product { Name = "Te",    Price = 39.90m }
  };
  ```
- **init-only properties** (`{ get; init; }`, §11.6) can only be set in an initializer or constructor — a C# 9 feature, supported by your C# 10+ project. Use `init` when the value should be fixed after construction; use `private set` when the class itself must change it later. Both appear in the book; know what each allows.
- `required` properties are C# 11 — not in this book, not in your exam.

---

## Mutable vs immutable classes

```csharp
// MUTABLE: properties can change after construction
public class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
}

// IMMUTABLE: state fixed at construction
public class Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        Amount = amount;
        Currency = currency;
    }

    public Money Add(Money other)      // returns a NEW object
    {
        if (other.Currency != Currency) throw new ArgumentException("Olika valutor");
        return new Money(Amount + other.Amount, Currency);
    }
}
```

- An immutable class has **get-only properties / readonly fields**, all set in the constructor, and methods that return new instances instead of mutating.
- Benefits: safe to share, safe as dictionary keys, no accidental aliasing bugs, thread-safe by construction.
- `string` and `DateTime` are immutable — that is why `ToUpper()`/`AddDays()` return new values (`docs/09`/`docs/10`).
- **A get-only `List<T>` property is not immutable** — callers can still `Add` to the list. Truly immutable collections are out of scope; know the caveat.

---

## Expression-bodied members

`LineTotal` below is written with `=>`, not with `{ get { return ...; } }`:

```csharp
public decimal LineTotal => Product.Price * Quantity;
```

That is an **expression-bodied property**: shorthand for

```csharp
public decimal LineTotal
{
    get { return Product.Price * Quantity; }
}
```

It has no setter, so it is read-only. The same shorthand works for methods:

```csharp
public override string ToString() => $"{Name} ({Price:C})";
// same as: public override string ToString() { return ...; }
```

`=>` here is **not a lambda**. A lambda is a value you can pass around (`docs/15`); an expression-bodied member is just a shorter method/property body inside a class. The compiler can tell them apart by position; you can too: if it has a name and sits in a class, it is a member.

---

## Aggregation and composition

```csharp
public class OrderLine              // "has-a" Product
{
    public Product Product { get; set; }
    public int Quantity { get; set; }
    public decimal LineTotal => Product.Price * Quantity;
}

public class Order                 // "has-many" OrderLines, "has-a" Customer
{
    public Customer Customer { get; set; }
    private List<OrderLine> _lines = new List<OrderLine>();

    public void Add(Product p, int qty)
    {
        _lines.Add(new OrderLine { Product = p, Quantity = qty });
    }

    public decimal Total
    {
        get
        {
            decimal sum = 0m;
            foreach (OrderLine l in _lines) sum += l.LineTotal;
            return sum;
        }
    }
}
```

- **Aggregation** = one object *has* another (`Order` has a `Customer`); the parts can exist independently.
- **Composition** = one object *owns* its parts (`Order` owns its `OrderLine`s; a line without an order is meaningless). In code both are "a field of another type"; the difference is lifecycle and intent, not syntax.
- **Inheritance** ("is-a", Ch 12) is the other relation: `CruiseShip` *is a* `Ship`. Do not use inheritance for "has-a".
- Class collaboration: `Order.Total` asks each line, each line asks its product. Each class knows its own job — that is the design the rubric wants.

---

## Anonymous objects

```csharp
var item = new { Name = "Kaffe", Price = 49.90m };
lbl.Text = $"{item.Name}: {item.Price:C}";

var list = new[]
{
    new { Name = "Te", Price = 39.90m },
    new { Name = "Juice", Price = 25m }
};
```

- The compiler generates a class with read-only properties. You must use `var` — you cannot name the type.
- Ideal for LINQ projections (`docs/15`): `select new { p.Name, p.Price }`.
- Cannot be returned from a method typed as a class; cannot be modified after creation. Not a replacement for a model class.

---

## Traps

1. **`ToString` without `override`.** You get `CS0114` and string interpolation may still print the type name. Always `public override string ToString()`.
2. **`lst.Items.Add(product)` shows `Lab4.Product`.** Missing `ToString` override, or you added the object instead of a formatted string.
3. **`null` dereference.** `p.Name` when `p` is null → `NullReferenceException`. Check, `?.`, or `??`.
4. **`null` vs empty string.** `txtName.Text` is `""`, never null. `string.IsNullOrEmpty` covers both.
5. **Copy constructor shallow-copies a `List`.** Both objects then share the list. `new List<T>(other._list)`.
6. **`Product alias = original;` is not a copy.** Assignment copies the reference.
7. **Argument-less object initializer without a parameterless constructor** (`new Product { ... }`) → compile error. With constructor arguments (`new Product("Kaffe") { ... }`) it is fine.
8. **Assigning an `init` property after construction** → `CS8852` (“init-only property can only be assigned in an object initializer or constructor”). Set it in the initializer/constructor, or use `private set`.
9. **`this` in a static method** → `CS0026`.
10. **Immutable class with a public `List` property** — not immutable; callers mutate the list.
11. **`??` precedence.** `a ?? b + c` parses as `a ?? (b + c)`; parenthesise when mixing with `+` or `?:`.
12. **Anonymous type outside the method** — cannot declare a field/return type for it.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| returnera ett objekt | return an object | returns a reference |
| textrepresentation | string representation | `ToString` |
| åsidosätta | override | `override` |
| noll, null | null | no object |
| nollreferens | null reference | |
| nollvillkorlig operator | null-conditional | `?.` |
| nollsammanfogning | null-coalescing | `??` |
| referera till sig själv | refer to itself | `this` |
| kopieringskonstruktor | copy constructor | |
| ytlig kopia | shallow copy | shares references |
| djup kopia | deep copy | copies contents |
| objektinitierare | object initializer | `new X { ... }` |
| oföränderlig klass | immutable class | |
| föränderlig klass | mutable class | |
| aggregering | aggregation | has-a |
| komposition | composition | owns-a |
| anonymt objekt | anonymous object | `new { ... }` |
| klasssamverkan | class collaboration | |


---

## Exercise — build it yourself

**Now build it.** Upgrade the `Product` from `docs/11`:

- Add `public override string ToString() => $"{Name} ({Price:C})";` and add objects directly to the `ListBox`.
- Add a copy constructor and a `Clone()` method; prove with a `List<Product>` that the clone is independent.
- Add `Order` + `OrderLine` (aggregation) with a `Total` property; display the order total.
- Add a factory: `Product FromTextBoxes()` returning `null` when parsing fails, and guard the caller with `?.`/`??`.
- Add an anonymous object projection to a second ListBox: `new { Name = p.Name, Moms = p.Price * 0.25m }`.

**Lab 4 comes after this chapter.** It needs `ToString`, null-safe lookups, a collection of objects, and (for the higher grade) an aggregate `Order`. This exercise is literally the lab's model layer. No deadline.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

This builds directly on `docs/11`'s `Product`. The model classes go in their own files; the form uses them.

### `Product.cs`

```csharp
using System;

namespace Butik
{
    public class Product
    {
        private string _name;
        private decimal _price;
        private int _quantity;

        public Product(string name, decimal price, int quantity)
        {
            Name = name;
            Price = price;
            Quantity = quantity;
            Category = "Övrigt";
        }

        // Copy constructor: takes an existing object and copies its values.
        public Product(Product other)
        {
            if (other == null)
                throw new ArgumentException("Källobjektet får inte vara null.");

            // Strings are immutable, so copying the reference is safe.
            _name = other._name;
            _price = other._price;
            _quantity = other._quantity;
            Category = other.Category;
        }

        public string Name
        {
            get { return _name; }
            set
            {
                if (string.IsNullOrWhiteSpace(value))
                    throw new ArgumentException("Namnet får inte vara tomt.");
                _name = value.Trim();
            }
        }

        public decimal Price
        {
            get { return _price; }
            set
            {
                if (value < 0m)
                    throw new ArgumentException("Priset får inte vara negativt.");
                _price = value;
            }
        }

        public int Quantity
        {
            get { return _quantity; }
            set { _quantity = value < 0 ? 0 : value; }
        }

        public string Category { get; set; }

        public decimal TotalValue
        {
            get { return _price * _quantity; }
        }

        public void Restock(int amount)
        {
            if (amount > 0)
                _quantity += amount;
        }

        // Clone is an explicit copy method. The caller can see that a new
        // object is created, unlike a copy constructor hidden inside `new`.
        public Product Clone()
        {
            return new Product(this);
        }

        public override string ToString()
        {
            // ListBox calls this automatically when you add a Product object.
            return $"{Name} ({Price:C})";
        }
    }
}
```

### `Order.cs`

```csharp
using System.Collections.Generic;

namespace Butik
{
    public class OrderLine
    {
        public Product Product { get; set; }
        public int Quantity { get; set; }

        public decimal LineTotal
        {
            get { return Product.Price * Quantity; }
        }
    }

    public class Order
    {
        // Aggregation: Order HAS OrderLine objects, but does not inherit them.
        private readonly List<OrderLine> _lines = new List<OrderLine>();

        public decimal Total
        {
            get
            {
                decimal sum = 0m;
                foreach (OrderLine line in _lines)
                    sum += line.LineTotal;
                return sum;
            }
        }

        public void Add(Product product, int quantity)
        {
            // Keep one line per product and increase its quantity.
            foreach (OrderLine line in _lines)
            {
                if (line.Product == product)
                {
                    line.Quantity += quantity;
                    return;
                }
            }

            _lines.Add(new OrderLine
            {
                Product = product,
                Quantity = quantity
            });
        }
    }
}
```

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| TextBox | `txtName` | name |
| TextBox | `txtPrice` | price |
| TextBox | `txtQuantity` | whole number |
| Button | `btnAdd` | `Text = "Lägg till"` |
| Button | `btnClone` | `Text = "Klona +10 kr"` |
| Button | `btnOrder` | `Text = "Lägg i order"` |
| ListBox | `lstProducts` | empty |
| ListBox | `lstMoms` | empty, for the anonymous projection |
| Label | `lblTotal` | stock value |
| Label | `lblOrderTotal` | `Text = "Order: 0 kr"` |
| Label | `lblLast` | last product, null-safe |

### `Form1.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace Butik
{
    public partial class Form1 : Form
    {
        private readonly List<Product> _products = new List<Product>();
        private readonly Order _order = new Order();

        public Form1()
        {
            InitializeComponent();
        }

        private void btnAdd_Click(object sender, EventArgs e)
        {
            // The factory returns null when parsing fails. The caller checks
            // once, instead of repeating three TryParse blocks here.
            Product product = FromTextBoxes();

            if (product == null)
            {
                MessageBox.Show("Fyll i namn, pris och antal med giltiga värden.");
                return;
            }

            _products.Add(product);
            RefreshProducts();

            // Null-safe read: if product were null this would show "saknas"
            // instead of throwing. The guard above already returned, so this
            // is mostly a demonstration of `?.` and `??`.
            lblLast.Text = product?.Name ?? "saknas";
        }

        private Product FromTextBoxes()
        {
            string name = txtName.Text.Trim();

            if (name == "")
                return null;

            if (!decimal.TryParse(txtPrice.Text, out decimal price))
                return null;

            if (!int.TryParse(txtQuantity.Text, out int quantity))
                return null;

            // The constructor can throw for a negative price. The factory
            // turns that into null, because its contract is "parse, don't throw".
            try
            {
                return new Product(name, price, quantity);
            }
            catch (ArgumentException)
            {
                return null;
            }
        }

        private void btnClone_Click(object sender, EventArgs e)
        {
            if (lstProducts.SelectedIndex < 0)
            {
                MessageBox.Show("Välj en produkt.");
                return;
            }

            Product original = _products[lstProducts.SelectedIndex];
            Product clone = original.Clone();

            // Changing the clone must not change the original.
            clone.Price += 10m;
            _products.Add(clone);
            RefreshProducts();

            MessageBox.Show(
                $"Original: {original.Price:C}\nKlon: {clone.Price:C}\n" +
                "Priserna är olika, så kopian är oberoende.");
        }

        private void btnOrder_Click(object sender, EventArgs e)
        {
            if (lstProducts.SelectedIndex < 0)
            {
                MessageBox.Show("Välj en produkt.");
                return;
            }

            Product product = _products[lstProducts.SelectedIndex];
            _order.Add(product, 1);

            lblOrderTotal.Text = $"Order: {_order.Total:C}";
        }

        private void RefreshProducts()
        {
            lstProducts.Items.Clear();

            // Add the objects directly. ListBox calls ToString() for display.
            foreach (Product product in _products)
                lstProducts.Items.Add(product);

            decimal stockValue = 0m;
            foreach (Product product in _products)
                stockValue += product.TotalValue;

            lblTotal.Text = $"Lagervärde: {stockValue:C}";

            // Anonymous object: the compiler creates a type with these two
            // read-only properties. We only need it for this loop.
            lstMoms.Items.Clear();
            foreach (Product product in _products)
            {
                var row = new
                {
                    Name = product.Name,
                    Moms = product.Price * 0.25m
                };

                lstMoms.Items.Add($"{row.Name}: moms {row.Moms:C}");
            }
        }
    }
}
```

### Why it is written this way

- The copy constructor copies **field by field**. `_name = other._name` is safe because `string` is immutable; if a field held a mutable `List<T>`, you would need `new List<T>(other._list)` for a deep copy.
- `Clone()` makes the copy explicit at the call site. `Product clone = new Product(original)` and `Product clone = original.Clone()` do the same job; the method name states the intent.
- `Order` is **aggregation**, not inheritance: an `Order` has `OrderLine` objects. `LineTotal` is computed from `Product.Price * Quantity`, so changing the price changes the line total.
- `Order.Add` compares `line.Product == product`, which compares **references** for a class. That is what we want: the same product object already in the order. Comparing names would merge two different products with the same name.
- `FromTextBoxes` returns `null` on any parse failure. The caller checks once. This is the factory pattern the exercise asks for, and it keeps the handler short.
- `product?.Name ?? "saknas"` is safe even though `product` is known non-null after the guard. It demonstrates the null-safe style you will use when the factory can legitimately return null.
- `lstProducts.Items.Add(product)` relies on `ToString()`. If you forget `override`, the list shows `Butik.Product` instead of the name — the classic bug from the chapter.
- The anonymous object `row` has no class name in your source. The compiler generates one, and `row.Name`/`row.Moms` are read-only properties. It is perfect for a short projection, not for data you need to pass around.

---

## Exam check

1. Du lägger `Product`-objekt i en `ListBox` men ser bara `Lab4.Product`. Vad saknas?
   a) en `ToString`-override  b) en konstruktor  c) `public` på klassen  d) `List<string>`

2. Vad skrivs ut?

```csharp
Product p = null;
Console.WriteLine(p?.Name ?? "saknas");
```

3. Vad är skillnaden mellan `Product b = a;` och `Product b = new Product(a);`?

4. Ett objekt har ett fält `List<int> _numbers`. Kopieringskonstruktorn gör `_numbers = other._numbers;`. Vad är problemet, och hur fixar man det?

5. Vilken syntax skapar ett objekt med objektinitierare?
   a) `new Product("Kaffe") { Price = 10m }`  b) `new Product { Name = "Kaffe", Price = 10m }`  c) `Product { Name = "Kaffe" }`  d) `Product.New(Name = "Kaffe")`

6. Vad betyder det att en klass är **immutable**, och ge ett exempel på en inbyggd immutable typ.

7. Vad är skillnaden mellan aggregering och arv? Ge ett exempel på var.

---

### Key

1. **a.** `ListBox` calls `ToString()`; without the override you get the type name.
2. `saknas` — `p?.Name` is null, `??` supplies the fallback.
3. `b = a` copies the **reference** (same object); `new Product(a)` runs the copy constructor and creates a **new** object (field values copied).
4. Shallow copy: both objects share the same list, so changes through one appear in the other. Fix: `_numbers = new List<int>(other._numbers);` (and copy elements too if they are mutable objects).
5. **b.** (a also works if that constructor exists, but b is the initializer form.)
6. State cannot change after construction; methods return new instances. Examples: `string`, `DateTime`, `decimal` (a struct).
7. Aggregation = "has-a" (`Order` has `OrderLine`s, `Car` has an `Engine`); inheritance = "is-a" (`CruiseShip` is a `Ship`). Aggregation is a field of another type; inheritance is `: BaseClass`.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 11.1 Returning objects from methods | 685–687 | **Read.** Returns a reference, not a copy. |
| 11.2 Writing a `ToString` method | 688–693 | **Read twice.** Highest exam yield per page. |
| 11.3 Working with `null` | 694–698 | **Read.** `NullReferenceException`, `?.`, `??`. |
| 11.4 The `this` reference | 699–702 | **Read.** Already seen in Ch 10; now `this` as an argument. |
| 11.5 Copying objects | 703–708 | **Read.** Copy constructor, shallow vs deep. |
| 11.6 Object initializer syntax, init-only properties | 709–713 | **Read.** `init` works in your C# 10+ project. |
| 11.7 Mutable and immutable classes | 714–721 | **Read.** `readonly` fields, get-only properties. |
| 11.8 Aggregation and composition | 722–730 | **Read.** "Has-a" vs "is-a". |
| 11.9 Anonymous objects | 731–732 | **Read.** `new { ... }`, `var`. |
| 11.10 Class collaboration | 733–741 | **Skim.** Design taste, not syntax. |

Next: `docs/13` — Ch 12. Inheritance, polymorphism, abstract classes, interfaces, and extension methods.
