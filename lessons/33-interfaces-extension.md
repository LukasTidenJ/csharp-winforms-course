# 33 — Interfaces and extension methods

**Goal:** Define a contract with an interface, let classes that share no base class implement it, hold them in one interface-typed list, and add a helper method to an existing type with an extension method.

**Before this:** `lessons/32-polymorphism-abstract.md`

**Time:** 25–30 min.

---

## The idea

An **interface** is a pure contract. It lists member signatures — names, parameters and return types — with no fields and no method bodies. It says what a class *can do*, never what a class *is*. By convention an interface name starts with `I`: `IDiscountable`, `IComparable`.

A class implements an interface by adding it after the colon: `class FoodProduct : Product, IDiscountable`. C# allows **one base class** but **many interfaces**, so "is a" belongs in the base class and "can do" belongs in interfaces. The class must implement every interface member as a `public` member, or it does not compile. An interface-typed variable can refer to any object that implements it, so `List<IDiscountable>` can hold a `FoodProduct` (a `Product`) and a `Coupon` (no base class at all). Through the interface variable you see only the interface members.

An **extension method** adds a method to a type you do not own, without inheritance and without changing that type. It lives in a `static` class, is `static`, and its first parameter starts with `this`. You then call it as if it were an instance method: `amount.ToKr()`. The compiler quietly rewrites that call as `MoneyExtensions.ToKr(amount)`. An extension method sees only public members, and a real instance method always wins over an extension with the same name.

## Type it

Add `lstItems` (ListBox) and `btnShow` (Button, `Text = "Visa"`). Put the handler in `Form1` and the rest below it:

```csharp
private void btnShow_Click(object sender, EventArgs e)
{
    List<IDiscountable> discounts = new List<IDiscountable>();
    discounts.Add(new FoodProduct("Mjölk", 12.50m, DateTime.Now.AddDays(1)));
    discounts.Add(new Coupon("SOMMAR", 20m));       // not a Product at all
    lstItems.Items.Clear();
    decimal total = 0m;
    foreach (IDiscountable item in discounts)       // the contract is the common type
    {
        lstItems.Items.Add(item.DiscountText());
        total = total + item.Discount();
    }

    lstItems.Items.Add("Summa rabatt: " + total.ToKr());
}

public interface IDiscountable
{
    decimal Discount();        // kronor taken off
    string DiscountText();     // one line for the receipt
}

public class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
    public Product(string name, decimal price) { Name = name; Price = price; }
}

public class FoodProduct : Product, IDiscountable
{
    public DateTime BestBefore { get; set; }

    public FoodProduct(string name, decimal price, DateTime bestBefore)
        : base(name, price) { BestBefore = bestBefore; }

    public decimal Discount()
    {
        if (BestBefore < DateTime.Now.AddDays(3)) { return Price * 0.5m; }
        return 0m;
    }

    public string DiscountText()
    { return "Färskvara " + Name + ": -" + Discount().ToKr(); }
}

public class Coupon : IDiscountable                // no base class needed
{
    public string Code { get; set; }
    public decimal Amount { get; set; }

    public Coupon(string code, decimal amount) { Code = code; Amount = amount; }

    public decimal Discount() { return Amount; }
    public string DiscountText() { return "Kupong " + Code + ": -" + Amount.ToKr(); }
}

public static class MoneyExtensions
{
    public static string ToKr(this decimal amount)  // "this" makes it an extension
    { return amount.ToString("F2") + " kr"; }
}
```

**Why**

- The interface is the common type: `Coupon` and `FoodProduct` need no shared base class to sit in one list.
- A class can implement many interfaces, so capabilities compose; a base class can only be inherited once.
- `IDiscountable` forces both classes to offer the same two members, so the loop needs no type checks.
- `ToKr()` keeps one formatting rule in one place and works on every `decimal`, including ones you did not create.

## Exercise — build it yourself

1. Add `class GiftCard : IDiscountable` with `decimal Balance` and a constructor `GiftCard(decimal balance)`.
2. `Discount()` returns 5% of `Balance`; `DiscountText()` returns for example `"Presentkort: -25,00 kr"`, using `ToKr()`.
3. Add `new GiftCard(500m)` to the list in `btnShow_Click` and confirm the total grows.

## Solution — compare after you finish

| Control | Name | Property |
|---|---|---|
| ListBox | `lstItems` | — |
| Button | `btnShow` | `Text` = `Visa` |

```csharp
public class GiftCard : IDiscountable
{
    public decimal Balance { get; set; }

    public GiftCard(decimal balance) { Balance = balance; }

    public decimal Discount() { return Balance * 0.05m; }

    public string DiscountText() { return "Presentkort: -" + Discount().ToKr(); }
}

// inside btnShow_Click, before the loop:
discounts.Add(new GiftCard(500m));
```

**Why**

- `GiftCard` implements the contract without inheriting anything, which is exactly what interfaces are for.
- `Discount()` owns the 5% rule, so `DiscountText()` asks for the amount instead of repeating the maths.
- `DiscountText()` reuses `ToKr()`, so every receipt line formats money the same way.
- The handler changes by one line; the loop already worked for any `IDiscountable`.
- No class needed to know about `GiftCard` beforehand — it joined through the interface.

## Check yourself

1. A class already inherits `Product`. How do you add `IDiscountable`, and what must the class then contain?
2. What does `this` in `this decimal amount` change about how the method is called?

**Key:** 1. `class X : Product, IDiscountable` — and the class must implement every member of `IDiscountable` as `public`. 2. Nothing at the call site: it lets you write `amount.ToKr()` instead of `MoneyExtensions.ToKr(amount)`.

**Next:** `lessons/34-delegates-linq.md` — put a method in a variable, pass it as a lambda, and query a list.
