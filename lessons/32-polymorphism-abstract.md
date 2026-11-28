# 32 — Polymorphism and abstract

**Goal:** Keep objects of several subclasses in one base-typed list and let each object run its own version of a method, with an `abstract` base class that cannot be instantiated.

**Before this:** `lessons/31-inheritance.md`

**Time:** 25–30 min.

---

## The idea

**Polymorphism** means "many shapes": one variable type can refer to objects of several types, and the object itself decides which method body runs. A `List<Product>` may hold `FoodProduct` and `Toy` objects. When you loop with `foreach (Product product in products)` and call `product.Describe()`, the runtime looks at the actual object and runs *its* `override`. This is **dynamic dispatch**: the choice is made while the program runs, not when it compiles.

The declared type still matters. A base-typed variable sees only the members declared in the base class. `product.Describe()` compiles because `Product` declares `Describe`; `product.MinAge` would not compile, even when the object happens to be a `Toy`.

An **abstract class** is a base class that exists only to be inherited: `new Product(...)` is a compile error. It can still hold normal properties and methods, and it can declare **abstract members** — members with a signature and no body. Every concrete subclass must override each abstract member, or the compiler rejects the subclass. Use `virtual` when the base has a sensible default that subclasses *may* replace; use `abstract` when there is no default and subclasses *must* supply one.

## Type it

Add `lstItems` (ListBox) and `btnShow` (Button, `Text = "Visa"`). Double-click the button, put the handler in `Form1`, and put the classes below the form:

```csharp
private void btnShow_Click(object sender, EventArgs e)
{
    List<Product> products = new List<Product>();
    products.Add(new FoodProduct("Mjölk", 12.50m, new DateTime(2026, 12, 1)));
    products.Add(new Toy("Klossar", 199.00m, 3));

    lstItems.Items.Clear();
    foreach (Product product in products)        // one loop, two objects
    {
        lstItems.Items.Add(product.Describe());  // the object chooses the body
    }
}

public abstract class Product                    // cannot be instantiated
{
    public string Name { get; set; }
    public decimal Price { get; set; }

    protected Product(string name, decimal price)
    { Name = name; Price = price; }

    public abstract string Describe();           // no body: subclasses answer
}

public class FoodProduct : Product
{
    public DateTime BestBefore { get; set; }

    public FoodProduct(string name, decimal price, DateTime bestBefore)
        : base(name, price)
    { BestBefore = bestBefore; }

    public override string Describe()
    {
        return $"{Name} {Price:F2} kr – bäst före {BestBefore:yyyy-MM-dd}";
    }
}

public class Toy : Product
{
    public int MinAge { get; set; }

    public Toy(string name, decimal price, int minAge)
        : base(name, price)
    { MinAge = minAge; }

    public override string Describe()
    {
        return $"{Name} {Price:F2} kr – leksak från {MinAge} år";
    }
}
```

Press F5 and click **Visa**: two different lines come out of one loop, and the list never asks which subclass an element is.

**Why**

- `List<Product>` accepts every subclass, so one loop handles all products; a fourth subclass needs no loop change.
- `product.Describe()` is decided by the object at runtime — that is polymorphism, not an `if` chain on type.
- `Product` is `abstract` because a bare "product" has no meaningful description; it supplies only shared data.
- The `protected` constructor lets subclasses call `base(...)` while stopping the form from creating a `Product`.

## Exercise — build it yourself

1. Add `public abstract string Category { get; }` to `Product`, and implement it in `FoodProduct` (`"färskvara"`) and `Toy` (`"leksak"`).
2. Add `class Drink : Product` with `double Liters`, a constructor `Drink(string name, decimal price, double liters)`, `Category` = `"dryck"`, and a `Describe()` that ends with the volume and `liter`, using `Liters.ToString("0.0")`.
3. In `btnShow_Click`, add a `Drink` ("Juice", 22.90m, 1.5) to the list.
4. Print `product.Category` before the description, for example `"färskvara: Mjölk ..."`.

## Solution — compare after you finish

| Control | Name | Property |
|---|---|---|
| ListBox | `lstItems` | — |
| Button | `btnShow` | `Text` = `Visa` |

```csharp
// inside Product:
public abstract string Category { get; }          // every subclass must answer

public override string Category { get { return "färskvara"; } }   // inside FoodProduct
public override string Category { get { return "leksak"; } }      // inside Toy
public class Drink : Product
{
    public double Liters { get; set; }

    public Drink(string name, decimal price, double liters)
        : base(name, price)
    { Liters = liters; }

    public override string Category { get { return "dryck"; } }

    public override string Describe()
    { return $"{Name} {Price:F2} kr – {Liters:0.0} liter"; }
}

// inside btnShow_Click:
products.Add(new Drink("Juice", 22.90m, 1.5));
lstItems.Items.Add(product.Category + ": " + product.Describe());  // replaces Add
```

**Why**

- `Category` is abstract, so the compiler forces every new subclass to say what it is; there is no default to forget.
- `Drink` inherits `Name` and `Price` for free; it adds only `Liters` and its two answers.
- The loop still compiles untouched: it mentions only `Product` members, and each object supplies values.
- The prefix comes from the object, not from a list of strings kept in the form.

## Check yourself

1. Why is `new Product("Kaffe", 49.90m)` a compile error, and what should you do instead?
2. `Product p = new Toy("Klossar", 199m, 3); p.Describe()` — which `Describe` runs, and can you read `p.MinAge`?

**Key:** 1. `Product` is abstract and may not be created; create a concrete subclass such as `Toy` or `FoodProduct`. 2. `Toy`'s override runs; `p.MinAge` does not compile because `MinAge` is not declared in `Product`.

**Next:** `lessons/33-interfaces-extension.md` — promise a capability with an interface and add a helper to an existing type.
