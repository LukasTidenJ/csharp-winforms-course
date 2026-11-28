# 31 — Inheritance

**Goal:** Build a base class and a derived class that reuses its code, passes values up with `base(...)`, and replaces a `virtual` method with `override`.

**Before this:** `lessons/30-tostring-null-forms.md`

**Time:** 20–30 min.

---

## The idea

Inheritance lets one class build on another. The **base class** holds what all objects have in common; the **derived class** adds its own details and inherits every public or protected member. The derived class *is a* kind of the base: a `FoodProduct` **is a** `Product`.

Write a colon after the derived class name to name its base: `class FoodProduct : Product`. C# allows one base class only. A derived object contains all base fields plus its own, and inherited methods work on it unchanged.

Constructors are not inherited. The base part must be built first, so a derived constructor calls the base constructor with `: base(name, price)`. Without that call the compiler tries `base()` with no arguments, which fails when the base has no parameterless constructor.

A method marked `virtual` in the base may be replaced by an `override` in a derived class. The version that runs is chosen by the actual object, not by the variable's type. Inside the override, `base.Describe()` runs the base version so you extend it instead of repeating it.

## Type it

Add a `ListBox` named `lstItems` and a `Button` named `btnShow` (`Text = "Visa"`). Double-click the button. Put the handler inside `Form1` and the two classes below it:

```csharp
private void btnShow_Click(object sender, EventArgs e)
{
    lstItems.Items.Clear();

    Product coffee = new Product("Kaffe", 49.90m);
    FoodProduct milk = new FoodProduct("Mjölk", 12.50m, new DateTime(2026, 12, 1));

    lstItems.Items.Add(coffee.Describe());
    lstItems.Items.Add(milk.Describe());

    Product item = milk;                    // base variable, derived object
    lstItems.Items.Add("Via Product: " + item.Describe());
}

public class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }

    public Product(string name, decimal price)
    {
        Name = name;
        Price = price;
    }

    public virtual string Describe()
    {
        return $"{Name} {Price:F2} kr";
    }
}

public class FoodProduct : Product
{
    public DateTime BestBefore { get; set; }

    public FoodProduct(string name, decimal price, DateTime bestBefore)
        : base(name, price)                 // build the Product part first
    {
        BestBefore = bestBefore;
    }

    public override string Describe()
    {
        // base.Describe() reuses "name price kr" instead of repeating it.
        return $"{base.Describe()} – bäst före {BestBefore:yyyy-MM-dd}";
    }
}
```

Press F5 and click **Visa**. The third line proves the point: the variable is typed `Product`, yet `Describe()` runs `FoodProduct`'s override.

**Why**

- Inheritance removes duplication: `Name`, `Price` and their constructor live in one place.
- `: base(name, price)` guarantees the base part is valid before the derived part is built.
- `virtual` gives permission to override; `override` takes it. A method without `virtual` cannot be overridden.
- The version that runs comes from the object, not from the declared variable type.
- `private` base members are inherited but cannot be used by name in the derived class; use `protected` or a property when subclasses need them.
- Inheritance models *is-a*. If "X is a Y" sounds wrong, use a field instead.

## Exercise — build it yourself

1. Add `class Toy : Product` with the extra property `int MinAge`.
2. Give it a constructor `Toy(string name, decimal price, int minAge)` that calls `: base(name, price)`.
3. Override `Describe()` to return the base text plus `– leksak från 3 år`, using the real age.
4. In `btnShow_Click`, create a toy and add its `Describe()` to the list.
5. Add `protected string PriceText()` to `Product`, returning `$"{Price:F2} kr"`, and call it from both `Describe()` methods. This shows what `protected` allows.

## Solution — compare after you finish

| Control | Name | Property |
|---|---|---|
| ListBox | `lstItems` | — |
| Button | `btnShow` | `Text` = `Visa` |

Add the helper to `Product` and let its `Describe()` use it:

```csharp
protected string PriceText()            // visible here and in subclasses
{
    return $"{Price:F2} kr";
}

public virtual string Describe()
{
    return $"{Name} {PriceText()}";
}
```

Then add the new class and one more line in the handler:

```csharp
public class Toy : Product
{
    public int MinAge { get; set; }

    public Toy(string name, decimal price, int minAge)
        : base(name, price)
    {
        MinAge = minAge;
    }

    public override string Describe()
    {
        return $"{base.Describe()} – leksak från {MinAge} år";
    }
}

// inside btnShow_Click:
Toy blocks = new Toy("Klossar", 199.00m, 3);
lstItems.Items.Add(blocks.Describe());      // Toy.Describe
```

`FoodProduct` stays unchanged, because `base.Describe()` now picks up `PriceText()` automatically.

**Why**

- `Toy` stores no price logic of its own; it inherits `Name`, `Price` and `PriceText()`.
- `PriceText()` is `protected`, so both `Describe()` methods can use it but the form cannot.
- Each override starts from `base.Describe()`, so a later change to the base text reaches every subclass.

## Check yourself

1. Why must `FoodProduct`'s constructor call `: base(name, price)`?
2. What is the difference between `virtual` and `override`?

**Key:** 1. Constructors are not inherited; the base part must be built first, and `Product` has no parameterless constructor. 2. `virtual` marks a base method as replaceable; `override` supplies the replacement in a derived class.

**Next:** `lessons/32-polymorphism-abstract.md` — put different subclasses in one list and let each answer in its own way.
