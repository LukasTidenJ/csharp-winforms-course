# 10 — Ch 9: Structured data — struct, enum, DateTime, Dictionary, tuple

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Build Bokhandel; convert `Book` from `struct` to `class` and note what does *not* change.
> **Optional book:** Ch 9 (pp. 537–602), all sections.
> **Time:** 2.5 h.
> **You are done when:** you can choose `struct` vs `class` with a reason, get a value out of a `Dictionary` without crashing, and explain why `dt.AddDays(1);` changes nothing.

---

## Chapter summary — read this first

This chapter groups related values and looks things up by key. If you remember one thing: **a `struct` copies its data; a class (next chapter) shares a reference.**

- **`struct`** bundles a few fields into one value; assigning it copies every field.
- **`DateTime`** is immutable: `AddDays` returns a new value, it does not change the old one.
- **`DateTime.Now`** includes the time; **`DateTime.Today`** is midnight.
- **`TimeSpan`** is a duration; `TotalDays` is a `double`, `Days` is the whole-day part.
- **`enum`** gives names to a fixed set of values; the first is `0` by default.
- **`Dictionary<TKey, TValue>`** looks up a value by key; `TryGetValue` avoids `KeyNotFoundException`.
- **Tuples** group several values without writing a class; deconstruct with `var (a, b) = ...`.

Read the sections, then build the Bokhandel exercise at the end.

---

## `struct` — a small bundle of values

```csharp
public struct Point
{
    public int X;
    public int Y;

    public Point(int x, int y)      // a struct constructor must assign ALL fields
    {
        X = x;
        Y = y;
    }

    public double DistanceTo(Point other)
    {
        int dx = X - other.X;
        int dy = Y - other.Y;
        return Math.Sqrt(dx * dx + dy * dy);
    }
}

Point p = new Point(3, 4);
Point q = p;              // COPY: q is independent
q.X = 99;                 // p.X is still 3
double d = p.DistanceTo(new Point(0, 0));   // 5
```

- A **value type**: assignment copies all fields; passing to a method copies; no `null` (unless `Nullable<Point>`).
- Can have fields, properties, methods, constructors. **Cannot inherit** and cannot be inherited.
- Default value = all fields zeroed (`new Point()` → `(0,0)`); a struct may also declare an explicit parameterless constructor in C# 10+.
- Arrays/lists of structs store the data inline (good for small, numerous items).

**`struct` vs `class`** — the exam table:

| | `struct` | `class` |
|---|---|---|
| Kind | value type | reference type |
| Assignment | copies the data | copies the reference |
| Lives on | stack/inline (conceptually) | heap |
| `null` | no (unless nullable) | yes |
| Inheritance | ❌ | ✅ |
| Default | zeroed fields | `null` reference |
| Use for | small, immutable data: Point, Color, Money, a 2-field record | everything with identity/behaviour |

Rule of thumb from the book: use a struct for a few related values that behave like a single value; use a class when you need inheritance, `null`, or shared identity.

---

## `DateTime` and `TimeSpan`

```csharp
DateTime now   = DateTime.Now;          // date + time, local
DateTime today = DateTime.Today;        // date, 00:00

int year  = now.Year;
int month = now.Month;                  // 1–12
int day   = now.Day;
DayOfWeek dow = now.DayOfWeek;          // an enum (see the enum section below): Monday ... Sunday

DateTime nextWeek = now.AddDays(7);     // RETURNS a new DateTime
DateTime later    = now.AddHours(2).AddMinutes(30);
DateTime parsed   = DateTime.Parse("2026-11-26");
DateTime exact    = new DateTime(2026, 12, 9, 9, 0, 0);

string iso = now.ToString("yyyy-MM-dd");          // 2026-11-26
string sv  = now.ToString("dddd d MMMM yyyy");    // torsdag 26 november 2026 (sv-SE)

TimeSpan diff = new DateTime(2026, 12, 9) - DateTime.Today;
double days = diff.TotalDays;
int hours   = diff.Hours;               // component, 0–23
```

- `DateTime` is a **struct** and **immutable**: `now.AddDays(1);` alone does nothing. Assign the result.
- `Now` includes time; `Today` is midnight. Comparing them for equality almost always fails.
- Subtraction gives a `TimeSpan`; `TotalDays`/`TotalHours` are doubles, `Days`/`Hours` are components.
- Format strings: `yyyy` year, `MM` month, `dd` day, `HH` 24h, `mm` minutes, `ss` seconds, `dddd` weekday name, `MMMM` month name. Culture decides names and separators.
- `DateTime.TryParse(text, out dt)` mirrors `int.TryParse` and is what you use on user input.

---

## `enum` — a type with named values

```csharp
public enum OrderStatus
{
    New,          // 0
    Paid,         // 1
    Shipped,      // 2
    Cancelled     // 3
}

OrderStatus s = OrderStatus.Paid;
if (s == OrderStatus.Paid) lbl.Text = "Betald";

switch (s)
{
    case OrderStatus.New:     lbl.Text = "Ny"; break;
    case OrderStatus.Paid:    lbl.Text = "Betald"; break;
    case OrderStatus.Shipped: lbl.Text = "Skickad"; break;
    default:                  lbl.Text = "Okänd"; break;
}

string name = s.ToString();                    // "Paid"
OrderStatus fromText = (OrderStatus)Enum.Parse(typeof(OrderStatus), "Paid");
bool ok = Enum.TryParse("Paid", out OrderStatus parsed);
```

`typeof(OrderStatus)` produces a **`Type` object** — a description of the type, needed by APIs such as `Enum.Parse`. You do not use `typeof` often; recognise it as “the type itself, not an instance”. `Enum.TryParse` is the safe version: it returns `false` instead of throwing.

- Under the hood an enum is an integer type (`int` by default). `New` = 0 unless you assign: `Paid = 5` makes `Shipped = 6` unless overridden.
- **0 should be a meaningful default** — an enum variable that was never assigned is `0`. Adding `None = 0` is a common guard.
- Any integer can be cast to an enum, even an undefined one: `(OrderStatus)99` is legal and `ToString()` gives `"99"`. `Enum.IsDefined` checks.
- An enum is a **value type**, can be a `switch` subject (`docs/05`), a `Dictionary` key, a method parameter — much safer than passing `"Paid"` strings.
- Declare enums at **namespace level** (outside the class) or nested in a class; not inside a method.

---

## `Dictionary<TKey, TValue>` — lookup by key

```csharp
Dictionary<string, decimal> prices = new Dictionary<string, decimal>();
prices.Add("kaffe", 25m);
prices["te"] = 20m;                       // add or overwrite
prices["kaffe"] = 27m;                    // overwrite, no exception

decimal p = prices["kaffe"];              // KeyNotFoundException if missing!
bool has = prices.ContainsKey("te");
int n = prices.Count;

if (prices.TryGetValue("juice", out decimal juice))
    lbl.Text = juice.ToString("C");
else
    lbl.Text = "Finns inte";

foreach (KeyValuePair<string, decimal> kv in prices)
    lst.Items.Add($"{kv.Key}: {kv.Value:C}");

// KeyValuePair<K,V> is what a Dictionary hands you in foreach:
// kv.Key is the key, kv.Value is the value. You can also write var kv.

prices.Remove("te");
```

- **Key must be unique.** `Add` on an existing key throws `ArgumentException`; the indexer overwrites.
- **The indexer throws `KeyNotFoundException`** when the key is absent. `TryGetValue` is the safe, single-lookup pattern — use it whenever the key may be missing.
- Iteration order is **not guaranteed** (current .NET usually preserves insertion order, but never rely on it). Sort `prices.Keys` if order matters.
- Keys should be immutable-ish (`string`, `int`, enum). A `Dictionary` is a **reference type**; `Dictionary<A,B> b = a;` aliases.
- `using System.Collections.Generic;` at the top.

**When:** counting occurrences, lookup tables (postcode → city), configuration, caching. When you need order, use a `List<T>` of a struct/class instead.

---

## Tuples — several values, no class

```csharp
// return two things
private (bool ok, decimal result) TryDivide(decimal a, decimal b)
{
    if (b == 0) return (false, 0);
    return (true, a / b);
}

var (ok, value) = TryDivide(10, 4);        // deconstruct
if (ok) lbl.Text = value.ToString("N2");

// named tuple as a variable
(string name, int age) person = ("Anna", 25);
lbl.Text = person.name + " " + person.age;

// unnamed: Item1, Item2
(int, int) pair = (1, 2);
```

- A tuple is a **value type** (`ValueTuple`), cheap, and ideal for a method returning "success + value" or "min + max".
- Names (`ok`, `result`) are compile-time only; at runtime it is `Item1`, `Item2`.
- Tuples are not a replacement for a class when the data has behaviour or is passed around widely. For a lab model with methods, write a class (`docs/11`).
- `==` works on tuples element-wise; `Equals` too.

---

## Traps

1. **Struct assignment copies.** `Point q = p; q.X = 9;` leaves `p.X` untouched — unlike a class.
2. **Struct in a `List<T>`:** `list[0].X = 5;` is a compile error (`CS1612`) because `list[0]` returns a copy. Read into a local, modify, write back: `var t = list[0]; t.X = 5; list[0] = t;`. This is a strong hint to use a class instead.
3. **`DateTime` is immutable.** `dt.AddDays(1);` discards the result.
4. **`DateTime.Now == DateTime.Today`** is false except exactly at midnight.
5. **`Enum.Parse` is case-sensitive** and throws `ArgumentException` on an unknown name. `Enum.TryParse` returns false instead.
6. **Enum 0.** An unassigned enum is `0`; if no member is 0, you hold an undefined value. Add `None = 0`.
7. **`prices["missing"]`** throws. `TryGetValue`.
8. **`Dictionary.Add` duplicate key** throws. Use the indexer to overwrite.
9. **Assuming dictionary order.** It is unspecified.
10. **Culture in `DateTime.Parse`/`ToString`.** `"11/26/2026"` fails on sv-SE (day/month order). Use ISO `yyyy-MM-dd` for storage and `TryParse` for input.
11. **`TimeSpan.Hours` vs `TotalHours`.** The first is the component (0–23), the second the whole duration as a double.
12. **Tuple names lost** when assigned to `(int, int)`: you get `Item1`/`Item2`. Names are not runtime metadata.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| struktur | struct | value type bundle |
| fält | field | |
| uppräkningstyp, enum | enumerated type | named constants |
| värde | value | |
| nyckel | key | |
| värde (i ordlista) | value | key→value |
| ordlista, dictionary | dictionary | |
| nyckel-värde-par | key–value pair | |
| slå upp | look up | |
| datum, tid | date, time | |
| tidsintervall | time span | `TimeSpan` |
| tupel | tuple | |
| oföränderlig | immutable | `DateTime`, `string` |
| standardvärde | default value | enum 0 |
| tilldela | assign | |
| jämföra | compare | |


---

## Exercise — build it yourself

**Now build it.** Build "Bokhandel" — `txtTitle`, `txtPrice`, `btnAdd`, `lstBooks`, `lblTotal`.

- `struct Book { public string Title; public decimal Price; }` and a `List<Book>` field. (Public fields are acceptable for this tiny struct; `docs/11` explains why classes use properties instead.)
- Add via `TryParse` for price; show `$"{b.Title} – {b.Price:C}"`.
- A `Dictionary<string, int>` counting how many times each title was added.
- Show `DateTime.Now.ToString("HH:mm")` in a status label.
- Then convert `Book` to a `class` and observe that nothing else changes — that is the point: the choice is about semantics, not syntax.

**Lab 4 (store)** starts from this: a `Product` class (`docs/11`) held in a `List<Product>`, with a `Dictionary` for category lookup and `DateTime` for order timestamps.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| TextBox | `txtTitle` | book title |
| TextBox | `txtPrice` | price, e.g. `149,90` |
| Button | `btnAdd` | `Text = "Lägg till"` |
| ListBox | `lstBooks` | empty |
| Label | `lblTotal` | `Text = "Totalt: 0 kr"` |
| Label | `lblStatus` | empty, for the dictionary count and time |

### `Form1.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace Bokhandel
{
    public partial class Form1 : Form
    {
        // A struct is a value type. The list stores copies of each Book value.
        private readonly List<Book> _books = new List<Book>();

        // Dictionary: title -> number of copies added.
        private readonly Dictionary<string, int> _titleCounts =
            new Dictionary<string, int>();

        public Form1()
        {
            InitializeComponent();
        }

        private void btnAdd_Click(object sender, EventArgs e)
        {
            string title = txtTitle.Text.Trim();

            if (title == "")
            {
                MessageBox.Show("Ange en titel.");
                txtTitle.Focus();
                return;
            }

            if (!decimal.TryParse(txtPrice.Text, out decimal price))
            {
                MessageBox.Show("Ange ett giltigt pris.");
                txtPrice.Focus();
                txtPrice.SelectAll();
                return;
            }

            // Build the struct value. All fields must be assigned before use.
            Book book;
            book.Title = title;
            book.Price = price;

            _books.Add(book);

            // Dictionary indexer: if the key is missing, create it with 0,
            // then add 1. If it exists, just add 1.
            if (_titleCounts.ContainsKey(title))
                _titleCounts[title]++;
            else
                _titleCounts[title] = 1;

            RefreshBooks();

            lblStatus.Text =
                $"{title}: {_titleCounts[title]} exemplar – " +
                DateTime.Now.ToString("HH:mm");

            txtTitle.Clear();
            txtPrice.Clear();
            txtTitle.Focus();
        }

        private void RefreshBooks()
        {
            lstBooks.Items.Clear();
            decimal total = 0m;

            foreach (Book book in _books)
            {
                // Struct fields are read with dot notation, just like properties.
                lstBooks.Items.Add($"{book.Title} – {book.Price:C}");
                total += book.Price;
            }

            lblTotal.Text = $"Totalt: {total:C}";
        }
    }

    // A struct groups a few small values. Public fields are acceptable for
    // this tiny exercise; docs/11 explains why a class would use properties.
    public struct Book
    {
        public string Title;
        public decimal Price;
    }
}
```

### Why it is written this way

- `Book` is a **struct**, so `_books.Add(book)` stores a copy of the value. Later changes to the local `book` variable would not change the stored copy. That is the value-type behaviour the chapter is teaching.
- The dictionary is updated with `ContainsKey` + indexer, which is the explicit beginner pattern. `_titleCounts[title]++` alone would throw `KeyNotFoundException` the first time.
- `DateTime.Now.ToString("HH:mm")` uses the current local time. `HH` is 24-hour; `hh` would be 12-hour and needs `tt` for AM/PM.
- `RefreshBooks` recomputes the total from the list after every add. It does not keep a separate `_total` field that could get out of sync.
- `decimal` is correct for prices. `double` would introduce tiny binary rounding errors that show up when totals are formatted.
- Converting `Book` from `struct` to `class` changes one keyword, but it changes semantics: a class variable holds a reference, and the list would store references to the same object. For this exercise, nothing else needs to change.

---

## Exam check

1. Vilken är den viktigaste skillnaden mellan en `struct` och en `class`?
   a) struct kan inte ha metoder  b) struct är en värdetyp som kopieras vid tilldelning  c) class kan inte ärvas  d) struct lagras alltid på disk

2. Vad skrivs ut?

```csharp
Point a = new Point(1, 2);
Point b = a;
b.X = 99;
Console.WriteLine(a.X);
```

3. Vad gör den här raden, och vad är felet?

```csharp
DateTime.Now.AddDays(7);
```

4. Vilket värde har `d` om `enum Status { New, Paid, Shipped }` och man skriver `Status d = default;`? Varför är det en bra idé att lägga `None = 0` först?

5. Vad händer vid `prices["katt"]` om nyckeln inte finns, och vilken metod undviker problemet?

6. Du vill returnera både ett lyckat resultat och ett värde från en metod. Vilket är lämpligast i den här kursen?
   a) `out`-parameter + `bool`  b) tuple  c) båda fungerar; tuple är ofta tydligare  d) en global variabel

7. Vad är `TimeSpan`-objektet när man subtraherar två `DateTime`?

---

### Key

1. **b.** Struct = value type (copy on assignment); class = reference type.
2. `1` — `b` is a copy.
3. It computes a date one week later and **throws the result away**; `DateTime` is immutable. Correct: `DateTime next = DateTime.Now.AddDays(7);`.
4. `New` (0). `None = 0` makes "not set" a valid, meaningful state instead of an accidental first member.
5. `KeyNotFoundException`. `TryGetValue("katt", out var v)` returns `false`.
6. **c.** Both work; a tuple reads better at the call site, `out` is the older idiom (`TryParse`).
7. A `TimeSpan` representing the difference (e.g. `14.09:00:00`); use `.TotalDays` / `.TotalHours` for the whole duration.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 9.1 Introduction | 537 | **Skim.** One page. |
| 9.2 Structures | 538–553 | **Read.** Declaration, fields, arrays of structs, passing by value. |
| 9.3 `DateTime` and `TimeSpan` | 554–561 | **Read.** Properties, `AddDays`, formatting, difference. |
| 9.4 Enumerated types | 562–568 | **Read.** Named constants with a type. |
| 9.5 Dictionaries | 569–583 | **Read twice.** Key→value, `TryGetValue`. |
| 9.6 Tuples | 584–602 | **Read.** Returning several values without a class. |

Next: `docs/11` — Ch 10. Classes, properties, constructors: the chapter that turns your struct into a real object.
