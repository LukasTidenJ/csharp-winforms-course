# 34 — Delegates, lambdas, LINQ

**Goal:** Store a method in a variable with `Func` or `Action`, pass behaviour into a method as a lambda, and filter, transform, sort, total and group a list with LINQ.

**Before this:** `lessons/33-interfaces-extension.md`

**Time:** 30–35 min.

---

## The idea

A **delegate** is a type whose values are methods. A delegate variable can point at any method with the right signature, and you call it like a method. The two built-in families cover almost everything: `Func<...>` returns a value, and `Action<...>` returns `void`. In `Func<Product, bool>` the **last** type parameter is the return type, so this means "takes a `Product`, returns a `bool`".

A **lambda** is an unnamed method written where it is used: `p => p.Price < 50m`. Everything left of `=>` is the parameter list, everything right is the body (an expression, or a block in braces). The compiler infers the parameter types from the delegate type, so `p` is a `Product` here. A lambda can also read local variables from the surrounding method.

**LINQ** is a library of extension methods on sequences — lists and arrays — that take delegates. `Where` filters with a `Func<T, bool>`, `Select` transforms each element, `OrderBy` sorts, `Sum`, `Count` and `Average` reduce to one number, and `GroupBy` splits a sequence into groups. Chain them because each one returns a new sequence. Nothing runs until you iterate the result with `foreach`, or force it with `ToList()` or `Count()`. This is **deferred execution**: the chain describes the work; the loop performs it.

`GroupBy` returns a sequence of **groups**. A group is an `IGrouping<TKey, TItem>`: it has a `Key` (the value you grouped on) and it is itself a sequence of the matching items, so you can loop over a group or call `Count()`/`Sum()` on it.

## Type it

`lstItems` (ListBox) and `btnShow` (Button, `Text = "Visa"`). Put this in `Form1.cs` (add `using System.Linq;` at the top):

```csharp
private void btnShow_Click(object sender, EventArgs e)
{
    List<Product> products = CreateProducts();
    lstItems.Items.Clear();
    Func<Product, bool> cheap = p => p.Price < 50m;
    ShowMatching(products, cheap, "Under 50 kr");
    ShowMatching(products, p => p.Name.StartsWith("K"), "Börjar på K");

    // Where filters, OrderBy sorts, Select transforms, ToList runs it.
    List<string> names = products
        .Where(p => p.Category == "färskvara")
        .OrderBy(p => p.Name)
        .Select(p => p.Name)
        .ToList();
    lstItems.Items.Add("--- Färskvaror ---");
    foreach (string name in names) { lstItems.Items.Add(name); }
    decimal total = products.Sum(p => p.Price);
    lstItems.Items.Add("Antal: " + products.Count() + ", summa: " + total.ToString("F2") + " kr");

    lstItems.Items.Add("--- Per kategori ---");
    foreach (IGrouping<string, Product> group in products.GroupBy(p => p.Category))
    {
        lstItems.Items.Add(group.Key + ": " + group.Count() + " st, " + group.Sum(p => p.Price).ToString("F2") + " kr");
    }
}

private void ShowMatching(List<Product> products, Func<Product, bool> test, string title)
{
    lstItems.Items.Add("--- " + title + " ---");
    foreach (Product product in products)
    {
        // the lambda runs here
        if (test(product)) { lstItems.Items.Add(product.Name + " " + product.Price.ToString("F2")); }
    }
}

private List<Product> CreateProducts()
{
    List<Product> products = new List<Product>();
    products.Add(new Product("Kaffe", 49.90m, "färskvara"));
    products.Add(new Product("Klossar", 199.00m, "leksak"));
    products.Add(new Product("Kaka", 19.90m, "färskvara"));
    products.Add(new Product("Te", 39.90m, "färskvara"));
    return products;
}

public class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
    public string Category { get; set; }
    public Product(string name, decimal price, string category)
    { Name = name; Price = price; Category = category; }
}
```

**Why**

- `Func<Product, bool>` is a type, so a test can be a parameter; `ShowMatching` accepts any test without an `if` for each.
- The lambda is the method body without a name or a class — the smallest way to pass behaviour.
- Each LINQ operator takes a sequence and returns a new one, so the chain reads top to bottom and the original list is unchanged.
- `ToList()` forces execution and gives `List<string>`; `foreach` forces it too, one element at a time.

## Exercise — build it yourself

1. Add `txtLimit` (TextBox), `btnFilter` (Button, `Text = "Filtrera"`) and `lblCount` (Label).
2. In `btnFilter_Click`, read the limit with `decimal.TryParse`; on failure show `"Skriv ett tal"` and return.
3. List names of products with `Price <= limit`, most expensive first, using `Where`, `OrderByDescending` and `Select`, ending in `ToList()`.
4. Put the number of matches in `lblCount`, for example `"3 träffar"`.
5. Add a `Func<Product, string>` named `row` that formats `Name + " (" + Category + ")"`, then print the list through `Select(row)`.

## Solution — compare after you finish

| Control | Name | Property |
|---|---|---|
| TextBox | `txtLimit` | `Text` = `50` |
| Button | `btnFilter` | `Text` = `Filtrera` |
| Label | `lblCount` | `Text` = `""` |

```csharp
private void btnFilter_Click(object sender, EventArgs e)
{
    decimal limit;

    // TryParse returns false instead of throwing on bad input.
    if (!decimal.TryParse(txtLimit.Text, out limit))
    { lblCount.Text = "Skriv ett tal"; return; }

    Func<Product, string> row = p => p.Name + " (" + p.Category + ")";

    List<string> matches = CreateProducts()
        .Where(p => p.Price <= limit).OrderByDescending(p => p.Price)
        .Select(row).ToList();

    lstItems.Items.Clear();
    foreach (string text in matches) { lstItems.Items.Add(text); }
    lblCount.Text = matches.Count + " träffar";
}
```

**Why**

- `Where` and `Select` take different shapes: a `bool` test keeps an item, a `string` result replaces it.
- `OrderByDescending` sorts before `Select`, while the elements are still `Product` objects with a `Price`.
- `ToList()` runs the query once; `matches.Count` then reads the finished list.
- `TryParse` guards the comparison, so an empty box gives a message rather than an exception.

## Check yourself

1. What does `Func<Product, bool>` describe, and which LINQ operator expects one?
2. `products.Where(p => p.Price > 100m);` on its own line — why do you see no result?

**Key:** 1. A method that takes a `Product` and returns a `bool`; `Where` uses it to decide which elements to keep. 2. The query is deferred; nothing runs until it is iterated (`foreach`) or forced (`ToList`, `Count`).

**Next:** `lessons/35-database-capstone.md` — store the rows in a real database and show them in a grid.
