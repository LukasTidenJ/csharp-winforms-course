# 11 — Ch 10: Classes and objects

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 90 min. Build `Product` + a form that uses only properties; the form must never touch `_price`.
> **Optional book:** Ch 10 §10.1–10.9 (pp. 605–684).
> **Time:** 3–4 h. This is the chapter the whole course has been walking toward.
> **You are done when:** you can write a class with private fields, public properties, two constructors, and use it from a form — without the form touching a field directly.

---

## Chapter summary — read this first

This is the chapter the whole course has been walking toward: your own classes. If you remember one thing: **fields are private data; properties are the public, validated doorway.**

- A **class** is a blueprint; an **object** is one instance made with `new`.
- **Fields** hold data; **methods** do work; **properties** expose data safely.
- A **property** has `get`/`set`; validation belongs in `set`.
- A **constructor** runs when you create the object; a parameterized constructor removes the default one (still true in C# 12 for classes).
- **Objects are references:** two variables can point at the same object.
- **`List<Product>`** stores objects; each element is a reference.
- **Multiple forms:** `Show()` is modeless, `ShowDialog()` is modal.
- **`static`** belongs to the class, not to an object.

Read the sections, then build the Product form exercise at the end.

---

## Class = blueprint, object = instance

One new keyword appears in `Price`: **`throw`**. `throw new ArgumentException("…")` stops the setter immediately and sends the error to the caller. `ArgumentException` lives in `System`, so no extra `using` is needed. The form must either validate before assigning (friendlier) or wrap the assignment in `try/catch` and show the message; an uncaught exception ends the program.

```csharp
public class Product
{
    // FIELDS — private data, invisible outside the class
    private string _name;
    private decimal _price;
    private int _quantity;

    // PROPERTIES — the public face of the data
    public string Name
    {
        get { return _name; }
        set { _name = value; }          // `value` is the implicit setter parameter
    }

    public decimal Price
    {
        get { return _price; }
        set
        {
            if (value < 0) throw new ArgumentException("Priset får inte vara negativt");
            _price = value;
        }
    }

    public int Quantity
    {
        get { return _quantity; }
        set { _quantity = value < 0 ? 0 : value; }
    }

    // AUTO-PROPERTY — compiler generates the backing field
    public string Category { get; set; }

    // READ-ONLY property — no setter
    public decimal TotalValue
    {
        get { return _price * _quantity; }
    }

    // CONSTRUCTORS
    public Product()                        // parameterless
    {
        _name = "Okänd";
        _price = 0m;
        _quantity = 0;
        Category = "Övrigt";
    }

    public Product(string name, decimal price, int quantity)   // parameterized
    {
        _name = name;
        _price = price;
        _quantity = quantity;
        Category = "Övrigt";
    }

    // METHOD
    public void Restock(int amount)
    {
        if (amount > 0) _quantity += amount;
    }
}
```

Use it:

```csharp
Product p = new Product("Kaffe", 49.90m, 10);
p.Restock(5);
lbl.Text = $"{p.Name}: {p.TotalValue:C}";     // 748,50 kr
p.Price = -1;                                 // throws ArgumentException
```

- `new` allocates the object and runs a constructor. The variable holds a **reference**.
- Two objects are independent: `Product q = new Product(...)` creates separate fields. `Product q = p;` aliases (`docs/08`).
- `private` fields are inaccessible from the form; the form uses properties. That is the point: the class controls its own invariants.

---

## Properties: why not public fields?

```csharp
public decimal Price { get; set; }          // auto-property: no validation
```

| | Public field | Property |
|---|---|---|
| Syntax | `public decimal price;` | `public decimal Price { get; set; }` |
| Validation | impossible | `set` can reject/repair |
| Read-only | no | `{ get; }` or `{ get; private set; }` |
| Binary compatibility | breaks callers if changed to a property | implementation can change freely |
| Data binding | limited | works with WinForms binding |

Course rule: **fields are private, properties are public.** The book's early chapters use public fields to keep examples short; from Ch 10 on, use properties. The exam may ask why: encapsulation — the class protects its own data.

**Auto-property with default:** `public string Category { get; set; } = "Övrigt";` (C# 6+, works in your project).
**Init-only** (`{ get; init; }`) is C# 9 — book §11.6 — and works in your C# 10+ project: it can be set in an object initializer or constructor, but not afterwards. `private set` is the alternative when the class must change the value later.

The `value` keyword exists only inside a `set` accessor and means "whatever the caller assigned".

---

## Constructors

- Name = class name, **no return type** (not even `void`).
- Runs once per `new`, before the object is used.
- **Overloading:** several constructors with different parameter lists — allowed; same name, different signature.
- If you write **any** constructor, the compiler no longer generates the parameterless one. Then `new Product()` fails unless you wrote `Product()` yourself. This is still true in modern C# for classes.
- `this(...)` chains to another constructor:

```csharp
public Product(string name) : this(name, 0m, 0) { }
```

- `this` inside an instance method = the current object. Useful when a parameter shadows a field:
  ```csharp
  public Product(string name) { this._name = name; }   // this._name is the field
  ```
- A constructor should leave the object **valid**: all fields assigned, invariants true. Validate arguments and throw `ArgumentException` rather than storing nonsense.

---

## Objects are references (third time — it matters)

```csharp
private void ChangePrice(Product p)
{
    p.Price = 999m;           // visible to caller: same object
    p = new Product();        // NOT visible: only the local reference changed
}

Product coffee = new Product("Kaffe", 49.90m, 1);
ChangePrice(coffee);
// coffee.Price == 999
```

A `List<Product>` stores references. `list[0].Price = 10;` changes the object (works, unlike a struct in a list). Sorting a list of objects reorders the references, not the objects.

**Comparing objects:** `==` compares **references** by default, not contents. `p1 == p2` is true only if both point to the same object. To compare contents, write a method or override `Equals` (`docs/12` covers `ToString`; `Equals` is beyond the exam but worth knowing).

---

## Lists and arrays of objects

```csharp
private List<Product> _products = new List<Product>();

private void btnAdd_Click(object sender, EventArgs e)
{
    if (!decimal.TryParse(txtPrice.Text, out decimal price)) return;

    Product p = new Product(txtName.Text.Trim(), price, 1);
    _products.Add(p);
    RefreshList();
}

private void RefreshList()
{
    lstProducts.Items.Clear();
    decimal total = 0m;

    foreach (Product p in _products)
    {
        lstProducts.Items.Add($"{p.Name} – {p.Price:C}");
        total += p.TotalValue;
    }
    lblTotal.Text = total.ToString("C");
}
```

`lstProducts.Items.Add(p)` would display `Product` (the type name) unless `ToString()` is overridden — Ch 11. Until then add formatted strings.

**Do not rebuild the list from scratch on every keystroke** if it holds thousands of items; `BeginUpdate`/`EndUpdate` exists. Not exam material.

---

## Multiple forms

**Create the second form first.** In Visual Studio: **Project → Add → Form (Windows Forms)…** → name it `Form2.cs` (or `CheckoutForm.cs`) → **Add**. The designer opens; build it like `Form1`. Do **not** add a plain `Class` and try to make it look like a form — that gives you a class with no designer and no `InitializeComponent`.

To make a button close a dialog with a result, select the button → Properties → `DialogResult` → `OK` (or `Cancel`). To make Enter/Esc work, set the **form's** `AcceptButton`/`CancelButton` to those buttons.

```csharp
// In Form2.cs:
//   public string CustomerName { get; set; }
//   public string Result { get; private set; }

Form2 f = new Form2();
f.CustomerName = txtName.Text;            // pass data IN

if (f.ShowDialog() == DialogResult.OK)    // ONE call; blocks here
    lblResult.Text = f.Result;            // read data OUT
```

- `Show()` returns immediately; the form lives until closed. Calling it twice creates **two** windows unless you keep one reference and reuse it. `ShowDialog()` returns only after the form closes, so call it **once** — the `if` above checks that one return value.
- Set `Result` inside `Form2` before closing (for example in the OK button handler). The caller reads it **after** `ShowDialog()` returns, never before.
- `ShowDialog()` blocks the caller and returns a `DialogResult` (`OK`, `Cancel`, ...). Set the form's `AcceptButton`/`CancelButton` and each button's `DialogResult` property.
- **Closing the startup form ends the application** (by default), even if other forms are open. That is why a "logout" that closes `Form1` kills everything.
- Passing data: public property on the target form (simplest), constructor parameter (immutable), or a shared class. Never make the target form's controls public.

---

## `static`

```csharp
public class Counter
{
    private static int _instances = 0;      // one copy for the whole class
    public int Value { get; set; }          // one per object

    public Counter() { _instances++; }

    public static int Instances              // static property
    {
        get { return _instances; }
    }

    public static void Reset() { _instances = 0; }
}

Counter a = new Counter();
Counter b = new Counter();
int n = Counter.Instances;      // 2 — called on the CLASS, not an object
Counter.Reset();
```

- **Static member = belongs to the class**, shared by all instances, exists before any object is created.
- **Instance member = belongs to each object**, one copy per `new`.
- Call static via the class name: `Math.PI`, `Math.Sqrt`, `File.Exists`, `MessageBox.Show`, `Application.Run`. `a.Instances` is a compile error (`CS0176`).
- A static method **cannot** use instance fields/properties (there is no `this`). It can use other static members and its own locals/parameters.
- `static` is not "global variable" — it is still scoped to the class. Use it for counters, shared configuration, factory methods, extension methods (`docs/13`).
- `const` is implicitly static.

---

## Access modifiers (the four you will see)

| Modifier | Visible from |
|---|---|
| `private` | the same class only (default for class members) |
| `public` | everywhere |
| `protected` | the class and derived classes (`docs/13`) |
| `internal` | the same assembly/project (default for top-level classes) |

For this course: fields `private`, properties/methods that the form needs `public`, everything else `private`. A class with all-public fields is a struct with extra steps.

---

## Traps

1. **Parameterized constructor removes the default one.** `new Product()` fails if you only wrote `Product(string, decimal, int)`. Add `public Product() { }` or chain with `: this(...)`.
2. **Constructor with a return type.** `public void Product()` is a *method*, not a constructor — and `new Product()` then calls the implicit default, leaving fields unset.
3. **`set` validation bypassed by auto-properties.** `{ get; set; }` cannot validate; write the full property.
4. **Object reference aliasing.** `Product b = a; b.Price = 1;` changes `a`. Same as arrays.
5. **`==` on objects compares references.** Two products with the same data are not `==`.
6. **Calling an instance member from `static`** → `CS0120`.
7. **Calling a static member through an instance** → `CS0176`.
8. **A new `Form2` on every button click** → window spam. Keep a field reference or use `ShowDialog`.
9. **Closing `Form1`** ends the app even with `Form2` open.
10. **Fields left unassigned in a constructor** → they get defaults (`null`, `0`), and `null.Name` crashes later. Assign every field on every path.
11. **Public fields** → no validation, no encapsulation; the rubric marks it down.
12. **Naming:** class `PascalCase`, property `PascalCase`, field `_camelCase`, parameter `camelCase`, method `PascalCase`. The compiler does not care; the grader does.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| klass | class | blueprint |
| objekt, instans | object, instance | |
| instansiera | instantiate | `new` |
| fält | field | private data |
| egenskap | property | `get`/`set` |
| bakomliggande fält | backing field | `_price` |
| konstruktor | constructor | same name as class |
| standardkonstruktor | default constructor | parameterless |
| överlagring | overloading | same name, different parameters |
| åtkomstmodifierare | access modifier | `private`, `public` |
| inkapsling | encapsulation | hiding data |
| validering | validation | in `set` |
| statisk | static | class-level |
| instansmedlem | instance member | per object |
| referens | reference | |
| skapa | create | |
| tilldela | assign | |
| ärva | inherit | next chapter |


---

## Exercise — build it yourself

**Now build it.** Build `Product` from the model in **Class = blueprint, object = instance** above (type it by hand) in its own file (`Project → Add → Class`, name `Product.cs`), then a form that:

- adds products from three TextBoxes (`TryParse` the price, `int.TryParse` the quantity),
- rejects negative price (catch `ArgumentException` and show the message),
- shows `Name – Price – TotalValue` in a `ListBox`,
- sums `TotalValue` into a label,
- has a "Påfyllning" button that calls `Restock(5)` on the selected product and refreshes.

Then answer: why does the form never write `p._price`? Because it cannot — and that is the design working.

**Lab 4 (Store)** comes after `docs/12`: this exercise plus categories, a cart, file persistence, and a second form. Do the exercise properly; the lab is a superset. No deadline.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

### `Product.cs`

```csharp
using System;

namespace Produktbutik
{
    public class Product
    {
        // Fields are private. The form cannot touch them directly.
        private string _name;
        private decimal _price;
        private int _quantity;

        public Product()
        {
            _name = "Okänd";
            _price = 0m;
            _quantity = 0;
            Category = "Övrigt";
        }

        public Product(string name, decimal price, int quantity)
        {
            // Assign through the properties so the constructor obeys the same
            // rules as every other caller. Duplicating validation here would
            // let the two copies drift apart.
            Name = name;
            Price = price;
            Quantity = quantity;
            Category = "Övrigt";
        }

        public string Name
        {
            get { return _name; }
            set
            {
                // string.IsNullOrEmpty is taught in docs/05. Trim first so a
                // name made only of spaces is also rejected.
                if (value == null || value.Trim() == "")
                    throw new ArgumentException("Namnet får inte vara tomt.");
                _name = value.Trim();
            }
        }

        public decimal Price
        {
            get { return _price; }
            set
            {
                // A property can reject bad data. The caller sees an exception
                // with a message that explains the rule.
                if (value < 0m)
                    throw new ArgumentException("Priset får inte vara negativt.");
                _price = value;
            }
        }

        public int Quantity
        {
            get { return _quantity; }
            set
            {
                // Quantity is forgiving: a negative count becomes 0.
                // This is a design choice; the important thing is that it is
                // consistent and documented.
                _quantity = value < 0 ? 0 : value;
            }
        }

        public string Category { get; set; }

        // Computed property: no backing field, recalculated on every read.
        public decimal TotalValue
        {
            get { return _price * _quantity; }
        }

        public void Restock(int amount)
        {
            // Ignore zero/negative restocks instead of creating negative stock.
            if (amount > 0)
                _quantity += amount;
        }
    }
}
```

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| TextBox | `txtName` | product name |
| TextBox | `txtPrice` | price |
| TextBox | `txtQuantity` | whole number |
| Button | `btnAdd` | `Text = "Lägg till"` |
| ListBox | `lstProducts` | empty |
| Label | `lblTotal` | `Text = "Lagervärde: 0 kr"` |
| Button | `btnRestock` | `Text = "Påfyllning +5"` |

### `Form1.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace Produktbutik
{
    public partial class Form1 : Form
    {
        // The list stores references to Product objects, not copies.
        private readonly List<Product> _products = new List<Product>();

        public Form1()
        {
            InitializeComponent();
        }

        private void btnAdd_Click(object sender, EventArgs e)
        {
            if (txtName.Text.Trim() == "")
            {
                MessageBox.Show("Ange ett namn.");
                txtName.Focus();
                return;
            }

            if (!decimal.TryParse(txtPrice.Text, out decimal price))
            {
                MessageBox.Show("Ange ett giltigt pris.");
                txtPrice.Focus();
                txtPrice.SelectAll();
                return;
            }

            if (!int.TryParse(txtQuantity.Text, out int quantity))
            {
                MessageBox.Show("Ange ett heltal som antal.");
                txtQuantity.Focus();
                txtQuantity.SelectAll();
                return;
            }

            try
            {
                // The constructor can throw ArgumentException through the
                // Price property. Catch it here so the user sees the message
                // instead of an unhandled-exception dialog.
                Product product = new Product(txtName.Text, price, quantity);
                _products.Add(product);
            }
            catch (ArgumentException ex)
            {
                MessageBox.Show(ex.Message);
                return;
            }

            RefreshProducts();

            txtName.Clear();
            txtPrice.Clear();
            txtQuantity.Clear();
            txtName.Focus();
        }

        private void btnRestock_Click(object sender, EventArgs e)
        {
            if (lstProducts.SelectedIndex < 0)
            {
                MessageBox.Show("Välj en produkt först.");
                return;
            }

            // The selected index matches the list index because RefreshProducts
            // adds the products in the same order.
            Product selected = _products[lstProducts.SelectedIndex];
            selected.Restock(5);

            // Keep the same row selected after the refresh.
            int index = lstProducts.SelectedIndex;
            RefreshProducts();
            lstProducts.SelectedIndex = index;
        }

        private void RefreshProducts()
        {
            lstProducts.Items.Clear();
            decimal total = 0m;

            foreach (Product product in _products)
            {
                // TotalValue is computed by the class, not stored by the form.
                lstProducts.Items.Add(
                    $"{product.Name} – {product.Price:C} – {product.TotalValue:C}");

                total += product.TotalValue;
            }

            lblTotal.Text = $"Lagervärde: {total:C}";
        }
    }
}
```

### Why it is written this way

- The constructor assigns `Price = price`, not `_price = price`. If it bypassed the property, `new Product("X", -1m, 1)` would create an invalid object even though `p.Price = -1m` is rejected.
- `Name` trims in the setter. The form also trims for its own empty check, but the class does not rely on the form being careful.
- `Quantity` clamps negatives to 0 instead of throwing. That is a **policy choice**; the chapter's model uses it, so the solution keeps it. The exam may ask you to explain the difference between “reject” and “clamp”.
- `_products[lstProducts.SelectedIndex]` is safe only because `RefreshProducts` preserves order. If you later sort the ListBox, you must sort the list too, or store the `Product` object in the ListBox and use `SelectedItem`.
- The `try/catch` surrounds only the construction, because that is the only line that can throw `ArgumentException`. Catching a whole method hides bugs you did not intend to handle.
- The form never writes `product._price`: the field is private. It uses `Price`/`Quantity`/`TotalValue`. That is encapsulation working, not a limitation.

---

## Exam check

1. Vilken är skillnaden mellan en klass och ett objekt?

2. Vad skrivs ut?

```csharp
Product a = new Product("Kaffe", 10m, 1);
Product b = a;
b.Price = 99m;
Console.WriteLine(a.Price);
```

3. Du skriver `public Product(string name) { ... }` och inget annat. Vad händer med `new Product()`?
   a) det fungerar, fälten blir 0  b) kompileringsfel, standardkonstruktorn finns inte längre  c) det blir `null`  d) det kastar `FormatException`

4. Varför ska fält vara `private` och egenskaper `public`? Ge ett exempel på vad en `set`-metod kan göra som ett publikt fält inte kan.

5. Vad är skillnaden mellan `Show()` och `ShowDialog()`?

6. Vad betyder `static` för ett fält? Kan en statisk metod komma åt `_price` (en instansvariabel)?

7. Sant/falskt: `p1 == p2` jämför objektens innehåll när `p1` och `p2` är två olika `Product`-objekt med samma värden.

---

### Key

1. Class = blueprint/type; object = an instance created with `new`, with its own copy of the instance fields.
2. `99` — `b` references the same object.
3. **b.** Defining any constructor suppresses the implicit parameterless one.
4. Encapsulation: the class protects invariants. A `set` can reject negative prices, clamp quantities, update a related field, or raise an event; a public field allows any value.
5. `Show()` is modeless (returns immediately, both forms usable); `ShowDialog()` is modal (blocks until closed, returns `DialogResult`).
6. One copy shared by all instances, callable without an object. A static method **cannot** access instance fields — there is no `this`.
7. **False.** `==` on class objects compares references unless `Equals`/`==` is overloaded.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 10.1 Classes and objects | 605–617 | **Read.** Blueprint vs instance; `new`; fields vs methods. |
| 10.2 Passing an object to a method | 618 | **Read.** One page; reference semantics again. |
| 10.3 Properties | 619–625 | **Read twice.** Backing field, `get`/`set`, validation. |
| 10.4 Auto-properties | 626–632 | **Read.** The short form you will use when there is no validation. |
| 10.5 Parameterized constructors and overloading | 633–639 | **Read.** Default vs parameterized; `this`. |
| 10.6 Arrays and lists of objects | 640–647 | **Read.** `List<Product>` is Lab 4. |
| 10.7 Finding classes and responsibilities | 648–654 | **Skim.** Useful for Lab 4's design section. |
| 10.8 Multiple forms | 655–667 | **Read.** `Show` vs `ShowDialog`; passing data. |
| 10.9 Static members | 668–684 | **Read.** Class-level, not instance-level. |

Next: `docs/12` — Ch 11. `ToString`, `null`, `this`, copy constructors, object initializers, and aggregation: the details that separate a passing lab from a good one.
