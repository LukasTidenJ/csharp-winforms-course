# 15 — Ch 14–15: Delegates, lambdas, LINQ

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Run each LINQ line on `List<Product>`; then remove `.ToList()` and watch deferred execution.
> **Optional book:** Ch 14 §14.1–14.4 (pp. 885–916) and Ch 15 §15.1–15.4 (pp. 917–980).
> **Time:** 2–3 h total. Ch 14 first (it is the foundation), then Ch 15 (it is the payoff).
> **You are done when:** you can write `list.Where(p => p.Price > 50).OrderBy(p => p.Name).Select(p => p.Name)` from memory, and explain why nothing happens until you iterate.

---

## Chapter summary — read this first

This chapter passes methods around and queries collections. If you remember one thing: **LINQ is deferred — the query does not run until you enumerate it.**

- A **delegate** is a variable that holds a method.
- A **lambda** is a short inline method: `x => x.Price > 10`.
- **`Action`** returns nothing; **`Func`** returns a value; **`Predicate`** returns `bool`.
- **LINQ query syntax:** `from p in products where ... select ...`.
- **LINQ method syntax:** `products.Where(...).Select(...)` — the same query.
- Common operators: `Where`, `Select`, `OrderBy`, `First`, `FirstOrDefault`, `Any`, `All`, `Count`, `Sum`, `ToList`.
- **Deferred execution** means the query reads the collection when you loop over it, not when you write it.
- **LINQ to SQL** is the book's old ORM; EF Core is the modern equivalent.

Read the sections, then do the LINQ exercise at the end.

---

## Delegates: a variable that holds a method

```csharp
// 1. Declare the delegate TYPE (signature: what the method must look like)
public delegate int MathOperation(int a, int b);

// 2. Methods that match the signature
//    => here is an expression-bodied METHOD (short for { return ...; }),
//    not a lambda. A lambda is a value you assign, as in the next section.
public int Add(int a, int b) => a + b;
public int Multiply(int a, int b) => a * b;

// 3. A variable of the delegate type, pointing at a method
MathOperation op = Add;
Console.WriteLine(op(3, 4));      // 7

op = Multiply;                     // now points at another method
Console.WriteLine(op(3, 4));      // 12
```

- A delegate is a **type-safe function pointer**: it stores a reference to a method with a specific parameter list and return type.
- Assigning a method to a delegate is a **method group conversion** (`= Add`, no parentheses — parentheses would *call* it).
- Calling `op(3,4)` calls whatever method is currently stored.
- Delegates can be passed as arguments, stored in fields/lists, and returned — that is how callbacks work.
- **Event handlers are delegates.** `btn.Click += btn_Click;` adds your method to the `Click` delegate's invocation list; `EventHandler` is a delegate type. `+=`/`-=` subscribe/unsubscribe.
- Multicast: `op += Multiply;` then invoking calls both (for `void` delegates). For value-returning delegates, only the last result is kept — avoid.

Without delegates you would need `if (choice == 1) Add(...) else if (choice == 2) Multiply(...)` everywhere. With delegates the caller decides the behaviour.

**Try it (5 minutes).** Add to a form:

```csharp
private int Apply(int x, MathOperation op) => op(x, 10);

private void btnTest_Click(object sender, EventArgs e)
{
    lbl.Text = Apply(5, Add).ToString();          // 15
    lbl.Text = Apply(5, Multiply).ToString();     // 50
    lbl.Text = Apply(5, (a, b) => a - b).ToString(); // -5
}
```

You just passed a method as an argument, then passed a lambda. That is the whole delegate idea; LINQ below is built on it.

---

## Lambdas: inline methods

```csharp
MathOperation add      = (a, b) => a + b;                 // expression lambda
MathOperation multiply = (a, b) => a * b;
MathOperation safeDiv  = (a, b) => b == 0 ? 0 : a / b;    // expression with a condition

Action<string> log = message =>                       // statement lambda
{
    Console.WriteLine($"[{DateTime.Now:HH:mm}] {message}");
};

Func<int, bool> isEven = n => n % 2 == 0;
Predicate<Product> isCheap = p => p.Price < 50m;
```

Anatomy: `parameters => expression` or `parameters => { statements }`.

- Parameter types are inferred from the target delegate type; you may write them explicitly (`(int a, int b) => ...`).
- One parameter: parentheses optional (`n => n * 2`). Zero: `() => 42`. Two or more: required.
- A lambda with a single expression returns that expression's value; a statement lambda needs `return` if the delegate returns something.
- A lambda **captures** variables from the enclosing method (closure):
  ```csharp
  decimal limit = 50m;
  var cheap = products.Where(p => p.Price < limit);   // limit is captured
  ```
  Captured variables live as long as the delegate. In a `for` loop, the loop variable is one shared variable — copy it to a local inside the loop if you create lambdas there (`for (int i = 0; ...) { int copy = i; ... }`).
- Lambdas are the standard argument for LINQ and for `List<T>.ForEach`, `Sort(Comparison<T>)`, etc.

---

## The built-in delegates — use these instead of declaring your own

| Delegate | Signature | Meaning |
|---|---|---|
| `Action` | `void()` | no params, no return |
| `Action<T>` | `void(T)` | 1 param, no return |
| `Action<T1,T2>` | `void(T1,T2)` | up to 16 params |
| `Func<TResult>` | `TResult()` | no params, returns |
| `Func<T,TResult>` | `TResult(T)` | 1 param, returns |
| `Func<T1,T2,TResult>` | `TResult(T1,T2)` | **last** type parameter is the return type |
| `Predicate<T>` | `bool(T)` | test, returns bool |

```csharp
Action<string> print = s => Console.WriteLine(s);
Func<int, int, int> add = (a, b) => a + b;
Func<Product, bool> expensive = p => p.Price > 100m;
Predicate<int> positive = n => n > 0;
```

`Func<int, string>` = takes an `int`, returns a `string`. The return type is always **last**. `Predicate<T>` is just `Func<T,bool>` with a nicer name; `List<T>.Find`/`Exists`/`RemoveAll` take `Predicate<T>`.

You will rarely declare a custom delegate in this course — `Action`/`Func` cover almost everything except events (which use `EventHandler`).

---

## LINQ: query syntax

```csharp
List<Product> products = GetProducts();

var cheapNames = from p in products
                 where p.Price < 50m
                 orderby p.Name ascending
                 select p.Name;

foreach (string name in cheapNames)
    lst.Items.Add(name);
```

Shape: **`from` → `where` → `orderby` → `select`** (that order; `select` is mandatory and last; `orderby` is two words in C#, unlike SQL's `ORDER BY`).

```csharp
var report = from p in products
             where p.Price > 20m && p.Stock > 0
             orderby p.Price descending, p.Name
             select new { p.Name, p.Price, Value = p.Price * p.Stock };

var grouped = from p in products
              group p by p.Category into g
              select new { Category = g.Key, Count = g.Count(), Total = g.Sum(p => p.Price) };
```

- The range variable (`p`) is read-only and scoped to the query.
- `select new { ... }` creates anonymous objects (`docs/12`) — perfect for list displays.
- `group … by … into g` gives `g.Key` and the group as an `IGrouping<TKey, TElement>`. An `IGrouping` **is** a sequence of the grouped items plus a `Key`; you can `Count()` it, loop it, or aggregate it:

  ```csharp
  var byCategory = products.GroupBy(p => p.Category);
  foreach (var g in byCategory)
      lbl.Text += $"{g.Key}: {g.Count()} st, {g.Sum(p => p.Price):C}\n";
  ```

## LINQ: method syntax (the same thing)

```csharp
var cheapNames = products
    .Where(p => p.Price < 50m)
    .OrderBy(p => p.Name)
    .Select(p => p.Name);

var report = products
    .Where(p => p.Price > 20m && p.Stock > 0)
    .OrderByDescending(p => p.Price)
    .ThenBy(p => p.Name)
    .Select(p => new { p.Name, p.Price, Value = p.Price * p.Stock });
```

Method syntax is **extension methods** (`docs/13`) on `IEnumerable<T>` plus lambdas. Query syntax is compiler sugar that becomes method calls. Use whichever reads better; method syntax is more common in real code and composes better (`a.Where(...).Take(3)`).

**Essential operators:**

| Operator | Does | Returns |
|---|---|---|
| `Where(pred)` | filter | sequence |
| `Select(sel)` | project/transform | sequence |
| `OrderBy` / `OrderByDescending` / `ThenBy` | sort | sequence |
| `First()` / `FirstOrDefault()` | first match | element / default (`null`, `0`) |
| `Single()` / `SingleOrDefault()` | exactly one | element (throws if 0 or >1) |
| `Any()` / `Any(pred)` | does any match? | `bool` |
| `All(pred)` | do all match? | `bool` |
| `Count()` / `Count(pred)` | number of items | `int` |
| `Sum` / `Min` / `Max` / `Average` | aggregate | number |
| `Distinct()` | unique | sequence |
| `Take(n)` / `Skip(n)` | first n / drop n | sequence |
| `ToList()` / `ToArray()` | materialise | `List<T>` / `T[]` |
| `GroupBy(key)` | group equal keys | sequence of `IGrouping` |
| `OfType<T>()` | keep only items of type `T` | sequence |
| `Last()` / `LastOrDefault()` | last match | element / default |
| `SelectMany(sel)` | flatten nested sequences | sequence |

`OfType<T>()` is the LINQ version of `is T`: on a `List<Item>` containing `Perishable` and `Durable`, `items.OfType<Durable>()` gives only the durable ones. Lab 5 uses it for its summary. `GroupBy` plus `Sum`/`Count` is the usual report table.

---

## Deferred execution — the concept question

```csharp
var query = products.Where(p => p.Price < 50m);   // NOTHING has happened yet
products.Add(new Product("Rea", 10m, 1));          // this IS included
foreach (var p in query) { ... }                   // NOW the filter runs
```

- A LINQ query is a **description**, not a result. It runs when you iterate (`foreach`), materialise (`ToList`, `ToArray`, `Count`, `Sum`, `First`), or bind it.
- Consequences: the query sees later changes to the source; iterating twice runs the filter twice; a query over a `Random` or a database hits it again each time.
- If you need a snapshot: `List<Product> snapshot = query.ToList();`
- Deferred execution is why `var q = ...;` then modifying the list then binding still shows new items — and why `Count()` on a database-backed query is a round trip.

---

## Traps

1. **`MathOperation op = Add();`** — parentheses call the method; you assigned its result. Use `= Add`.
2. **Lambda parameter types wrong for the delegate** → `CS1661`/cannot convert.
3. **`Func<int>` vs `Func<int,int>`** — the last type parameter is the return type; `Func<int>` returns `int` and takes nothing.
4. **Statement lambda without `return`** when the delegate returns a value → `CS0161`.
5. **Captured loop variable** in a `for` loop → all lambdas see the final value. Copy to a local.
6. **`orderby` written as `order by`** in LINQ → compile error.
7. **Forgetting `select`** in query syntax → compile error (`CS0742`-family).
8. **Query syntax with `where` after `select`** → not allowed; the order is fixed.
9. **Assuming a query already ran** — deferred execution; nothing happens until iteration/materialisation.
10. **`First()` on an empty sequence** → `InvalidOperationException`; use `FirstOrDefault()` and null-check.
11. **`Single()` when two match** → throws; `SingleOrDefault` also throws if >1.
12. **Modifying the source collection while iterating a query over it** → `InvalidOperationException` (same as `foreach` over a `List`).
13. **`Count()` vs `Count`** — `List<T>` has a `Count` property; LINQ's is the `Count()` method on `IEnumerable<T>`. Both exist on a `List`; the property wins without parentheses.
14. **`OrderBy` returns a new sequence** — it does not sort the original list. `products = products.OrderBy(...).ToList();` if you need it sorted in place.
15. **Lambda `p => p.Price > 50` passed to `Select`** — you get `bool`s, not products. `Where` filters, `Select` projects.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| delegat | delegate | type-safe method reference |
| metodgrupp | method group | `= Add` |
| anonym metod | anonymous method | `delegate(...) { }` |
| lambda-uttryck | lambda expression | `=>` |
| återanrop | callback | |
| händelsehanterare | event handler | a delegate |
| fördröjd exekvering | deferred execution | query runs on iteration |
| frågesyntax | query syntax | `from … select` |
| metodsyntax | method syntax | `.Where(...)` |
| projektion | projection | `Select` |
| filtrering | filtering | `Where` |
| sortering | sorting | `OrderBy` |
| aggregering | aggregation | `Sum`, `Average` |
| sekvens | sequence | |
| uppräkning | enumeration | `foreach` |
| samling | collection | |


---

## Exercise — build it yourself

**Now build it.** In Lab 4's store (or a scratch form):

- `products.Where(p => p.Price < 50).Select(p => p.Name)` → fill a ListBox.
- `products.OrderByDescending(p => p.Price).Take(3)` → "top 3".
- `products.GroupBy(p => p.Category)` → count and total per category.
- `products.Any(p => p.Stock == 0)` → warning label.
- `Func<Product, decimal>` for a discount strategy; pass different lambdas to one `ApplyDiscount` method.
- Sort a `List<Product>` with `products.Sort((a, b) => a.Price.CompareTo(b.Price));` — a `Comparison<T>` delegate, no LINQ. `CompareTo` returns negative/0/positive and works on any comparable type (`int`, `decimal`, `string`, `DateTime`), not just strings.
- `products.OfType<Durable>()` / `products.OfType<Perishable>()` if you did Lab 5 — count and sum each type.

**Lab 5's report** can use LINQ for the summary table (`GroupBy` + `Sum`) — cheap marks if the report asks for aggregates.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

This solution assumes the `Product` class from `docs/11`/`docs/12`, with `Name`, `Price`, `Category`, and `Stock`. If your Lab 4 model has more properties, the LINQ lines still work.

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| Button | `btnRun` | `Text = "Kör rapport"` |
| Button | `btnDiscount` | `Text = "10 % rabatt"` |
| ListBox | `lstCheap` | products under 50 |
| ListBox | `lstTop` | top 3 by price |
| ListBox | `lstGroups` | per-category summary |
| ListBox | `lstSorted` | sorted copy |
| Label | `lblWarning` | empty, red |

### `Product.cs`

```csharp
namespace Butik
{
    public class Product
    {
        public Product(string name, decimal price, string category, int stock)
        {
            Name = name;
            Price = price;
            Category = category;
            Stock = stock;
        }

        public string Name { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
        public int Stock { get; set; }

        public override string ToString()
        {
            return $"{Name} ({Price:C})";
        }
    }
}
```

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

        public Form1()
        {
            InitializeComponent();
            CreateSampleData();
        }

        private void CreateSampleData()
        {
            // In Lab 4 this list comes from your repository/CSV loader.
            _products.Add(new Product("Kaffe", 49.90m, "Dryck", 20));
            _products.Add(new Product("Te", 39.90m, "Dryck", 0));
            _products.Add(new Product("Kaka", 25.00m, "Bakverk", 30));
            _products.Add(new Product("Limpa", 35.00m, "Bakverk", 5));
            _products.Add(new Product("Choklad", 89.90m, "Godis", 8));
        }

        private void btnRun_Click(object sender, EventArgs e)
        {
            // Where filters, Select projects. The result is a sequence of names.
            lstCheap.Items.Clear();
            foreach (string name in _products
                .Where(p => p.Price < 50m)
                .Select(p => p.Name))
            {
                lstCheap.Items.Add(name);
            }

            // OrderByDescending + Take gives the three most expensive.
            // If you need to keep the result, call .ToList().
            lstTop.Items.Clear();
            foreach (Product product in _products
                .OrderByDescending(p => p.Price)
                .Take(3))
            {
                lstTop.Items.Add($"{product.Name} – {product.Price:C}");
            }

            // GroupBy returns one IGrouping per key. Each group can be
            // counted and summed with the same LINQ methods as a list.
            lstGroups.Items.Clear();
            foreach (var group in _products.GroupBy(p => p.Category))
            {
                lstGroups.Items.Add(
                    $"{group.Key}: {group.Count()} st, " +
                    $"{group.Sum(p => p.Price):C}");
            }

            // Any stops at the first match and returns bool.
            lblWarning.Text = _products.Any(p => p.Stock == 0)
                ? "Slut i lager!"
                : "";

            // Sort a COPY with a Comparison<T> delegate. This is not LINQ;
            // List<T>.Sort takes a method that compares two items.
            List<Product> sorted = new List<Product>(_products);
            sorted.Sort((a, b) => a.Price.CompareTo(b.Price));

            lstSorted.Items.Clear();
            foreach (Product product in sorted)
                lstSorted.Items.Add($"{product.Name} – {product.Price:C}");
        }

        private void btnDiscount_Click(object sender, EventArgs e)
        {
            // Func<Product, decimal> is a delegate: "give me a product,
            // I return a decimal". Different lambdas = different strategies.
            ApplyDiscount(p => p.Price * 0.9m);
        }

        private void ApplyDiscount(Func<Product, decimal> strategy)
        {
            foreach (Product product in _products)
                product.Price = strategy(product);

            // The list shows the new prices after the next report run.
            MessageBox.Show("Rabatten är tillämpad. Kör rapporten igen.");
        }
    }
}
```

### Why it is written this way

- `Where` filters; `Select` projects. `Where(p => p.Price < 50m).Select(p => p.Name)` produces names, not `Product` objects.
- `OrderByDescending` returns a **new** sequence and does not modify `_products`. `Take(3)` is lazy until the `foreach` asks for items.
- `GroupBy` returns `IEnumerable<IGrouping<string, Product>>`. `group.Key` is the category; `group.Count()` and `group.Sum(...)` work because a group is a sequence.
- `Any` is a bool test, not a filter. Use `Any` when you only need “does at least one match?”; use `Where` when you need the matching items.
- `List<Product> sorted = new List<Product>(_products)` creates a copy before sorting. Sorting `_products` directly would change the order everywhere else.
- `sorted.Sort((a, b) => a.Price.CompareTo(b.Price))` passes a **lambda** where a `Comparison<Product>` delegate is expected. `CompareTo` returns a negative number, zero, or a positive number, which is exactly the contract `Sort` needs.
- `Func<Product, decimal>` is a built-in generic delegate: the last type parameter is the return type. `ApplyDiscount` does not know the discount rule; the caller supplies it as a lambda.
- The discount mutates `Product.Price`. If `Price` had a private setter, this line would not compile — another example of a model decision affecting the form.
- `OfType<Durable>()` / `OfType<Perishable>()` only compile if you did Lab 5 and those classes exist. In a standalone store exercise, skip that bullet; in Lab 5, add:

```csharp
int durableCount = items.OfType<Durable>().Count();
decimal perishableValue = items.OfType<Perishable>().Sum(i => i.InventoryValue);
```

---

## Exam check

1. Vad är en delegat?

2. Vilken delegattyp passar för en metod som tar en `string` och returnerar `bool`?
   a) `Action<string>`  b) `Func<string, bool>`  c) `Func<bool, string>`  d) `Predicate<string, bool>`

3. Vad skrivs ut?

```csharp
List<int> nums = new List<int> { 1, 2, 3, 4, 5, 6 };
var result = nums.Where(n => n % 2 == 0).Select(n => n * 10);
foreach (int n in result) Console.Write(n + " ");
```

4. Vad menas med fördröjd exekvering (deferred execution) i LINQ?

5. Skriv om som metodsyntax:

```csharp
var q = from p in products
        where p.Price > 100
        orderby p.Name
        select p.Name;
```

6. Vad är skillnaden mellan `First()` och `FirstOrDefault()`?

7. Sant/falskt: `OrderBy` sorterar listan på plats.

---

### Key

1. A type that holds a reference to a method with a specific signature; lets you pass behaviour as a value (callbacks, event handlers).
2. **b.** `Func<string, bool>` — one input, `bool` return.
3. `20 40 60` — filter evens, multiply by 10.
4. The query is a description; it executes only when enumerated/materialised (`foreach`, `ToList`, `Count`, …). Changes to the source before enumeration are included.
5. `var q = products.Where(p => p.Price > 100).OrderBy(p => p.Name).Select(p => p.Name);`
6. `First()` throws `InvalidOperationException` if the sequence is empty; `FirstOrDefault()` returns `default` (`null` for classes, `0` for numbers).
7. **False.** It returns a new sorted sequence; the original list is unchanged (use `.ToList()` to keep the result).

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 14.1 Delegates | 885–890 | **Read.** A variable that holds a method. |
| 14.2 Anonymous methods | 891–892 | Skim. The `delegate(...) { }` form is history. |
| 14.3 Lambda expressions | 893–898 | **Read twice.** The `=>` syntax you will actually use. |
| 14.4 Built-in delegates | 899–907 | **Read.** `Action`, `Func`, `Predicate`. |
| 15.1 Introduction to LINQ (query syntax) | 917–927 | **Read.** `from … where … orderby … select`. |
| 15.2 LINQ method syntax | 928–933 | **Read.** The same query as `list.Where(...).OrderBy(...)`. |
| 15.3 More LINQ extension methods | 934–950 | **Read twice.** This is how you will write it. |
| 15.4 LINQ to SQL | 951–980 | Skim. Know "ORM" and that LINQ works over objects, SQL, XML. The book's LINQ to SQL designer is .NET Framework-only; on .NET 8+ the equivalent is EF Core (not required here). |

Next: `docs/16` — the Swedish terms glossary, then the labs and the exam bank.
