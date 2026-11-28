# 13 — Ch 12: Inheritance, polymorphism, abstract classes, interfaces

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 90 min. Build `Ship`/`CruiseShip`/`CargoShip` in one `List<Ship>`; add an interface and an extension method.
> **Optional book:** Ch 12 §12.1–12.5 (pp. 745–798), all sections.
> **Time:** 3–4 h. The last big C# concept before the database chapter.
> **You are done when:** you can write `abstract class Ship` with two derived classes, put them in one `List<Ship>`, and get different `Describe()` output per object — and explain why that works.

---

## Chapter summary — read this first

This chapter shares code between related classes. If you remember one thing: **a base-class variable can hold a derived object, and a `virtual`/`override` method chooses the derived version at runtime.**

- **Inheritance** is an “is-a” relationship: `CruiseShip` is a `Ship`.
- **`: base(...)`** passes constructor arguments to the base class.
- **`virtual`** allows a derived class to override; **`override`** replaces the base version.
- **`base.Method()`** calls the base version from inside the override.
- **Polymorphism:** one `List<Ship>` loop can call different `Describe()` methods.
- **`abstract`** classes cannot be instantiated; they exist to be inherited.
- **Interfaces** are “can-do” contracts; a class can implement several.
- **Extension methods** add a method to an existing type without changing it.

Read the sections, then build the fleet exercise at the end.

---

## Inheritance: `is-a`

```csharp
public class Ship                    // base class (superclass)
{
    public string Name { get; set; }
    public int Year { get; set; }

    public Ship(string name, int year)
    {
        Name = name;
        Year = year;
    }

    public virtual string Describe()          // can be overridden
    {
        return $"{Name} ({Year})";
    }
}

public class CruiseShip : Ship, IDescribable   // derived class + interface
{
    public int Passengers { get; set; }

    public CruiseShip(string name, int year, int passengers)
        : base(name, year)                   // call the base constructor FIRST
    {
        Passengers = passengers;
    }

    public override string Describe()        // replaces the base version
    {
        return $"{base.Describe()} – {Passengers} passagerare";
    }
}

public class CargoShip : Ship
{
    public int CargoCapacity { get; set; }

    public CargoShip(string name, int year, int cargo)
        : base(name, year)
    {
        CargoCapacity = cargo;
    }

    public override string Describe()
    {
        return $"{base.Describe()} – {CargoCapacity} ton last";
    }
}
```

- A derived class **inherits** all `public` and `protected` members. `private` members exist but are inaccessible by name (use a property).
- `: base(args)` must run before the derived constructor body; constructors are **not** inherited. If you omit `: base(...)`, the compiler calls `base()` — which fails if the base has no parameterless constructor.
- `protected` = visible to this class **and** derived classes (not to the form).
- `virtual` in the base + `override` in the derived = the derived version runs when called through a base reference.
- `base.Describe()` calls the base implementation from inside the override.
- A derived class can add members (`Passengers`), but cannot remove or change inherited ones.
- `sealed class` cannot be inherited; `sealed override` stops further overriding.
- **C# has single inheritance**: one base class only. Multiple behaviour comes from interfaces.

**`new` hides, `override` replaces** — do not confuse them:

```csharp
public new string Describe() { ... }   // hides base member; base reference still calls base
```

Hiding is almost always a bug in lab code. Use `override`.

---

## Polymorphism

```csharp
List<Ship> fleet = new List<Ship>();
fleet.Add(new CruiseShip("Regal", 1999, 2500));
fleet.Add(new CargoShip("Atlas", 2010, 40000));
fleet.Add(new Ship("Tug", 1980));

foreach (Ship s in fleet)
    lstFleet.Items.Add(s.Describe());     // CruiseShip/CargoShip/Ship version — decided at runtime
```

- A **base-class reference can point at a derived object** (`Ship s = new CruiseShip(...)`). The reverse needs a cast.
- The method that runs is chosen by the **actual object type**, not the variable type — *dynamic dispatch* / *late binding*. That is polymorphism.
- This is why `object`-typed `List` and `ToString()` work everywhere: every type overrides `object`'s virtual members.
- Casting:
  ```csharp
  Ship s = new CruiseShip("Regal", 1999, 2500);
  CruiseShip c = (CruiseShip)s;             // explicit cast, InvalidCastException if wrong

  if (s is CruiseShip) { ... }              // type test
  CruiseShip c2 = s as CruiseShip;          // null if wrong, no exception
  if (s is CruiseShip cs) { cs.Passengers; } // C# 7 pattern — works in your project
  ```
- Without casting you can only use members declared on the **base** type. `s.Passengers` does not compile when `s` is declared `Ship`.
- Polymorphism is the reason to prefer a base-class `List` over three separate lists: one loop, one refresh method, one sort.

---

## Abstract classes

```csharp
public abstract class Shape                // cannot be instantiated
{
    public abstract double Area();         // no body — derived MUST override
    public abstract double Perimeter();

    public virtual string Describe()       // normal virtual method is allowed too
    {
        return $"{GetType().Name}: area {Area():F2}";
    }
}

public class Circle : Shape
{
    public double Radius { get; set; }
    public Circle(double r) { Radius = r; }
    public override double Area() => Math.PI * Radius * Radius;
    public override double Perimeter() => 2 * Math.PI * Radius;
}
```

- `abstract` class: a base that exists only to be inherited. `new Shape()` → compile error.
- `abstract` method: declared, no body; **every** concrete derived class must override it (or be abstract itself).
- A class with even one abstract member must be abstract.
- `virtual` = optional override; `abstract` = mandatory override.
- Use abstract when the base cannot supply a sensible implementation (`Area` of a generic shape). Use virtual when it can (`Describe`).
- An abstract class can have fields, constructors, and implemented methods — it is a normal class that cannot be instantiated.

---

## Interfaces: `can-do`

```csharp
public interface IDescribable
{
    string Describe();                      // book style: no access modifier, no body
}

public interface IStorable
{
    string ToCsv();                      // one line for a CSV file
}

public class Playlist : IDescribable, IStorable
{
    public string Name { get; set; }
    public int Count { get; set; }

    public string Describe() => $"{Name} ({Count} låtar)";
    public string ToCsv()    => $"{Name};{Count}";
}
```

`CruiseShip` already implements `IDescribable` in the inheritance example above; `Playlist` shows a class with no base class that still implements both interfaces. That is the point of interfaces: unrelated types can share a capability. The interface is declared *below* its first use; C# reads the whole file before compiling, so declaration order inside one file does not matter.

A property can be part of a contract too:

```csharp
public interface IDiscountable
{
    decimal DiscountRate { get; }   // get-only: the class decides the value
}
```

Lab 5 uses exactly this: `Perishable` implements `IDiscountable` and returns `0.5m` near the best-before date, while `Durable` does not implement it at all. The form can ask `if (item is IDiscountable d) ...` without knowing the concrete class.

- An interface is a **contract**: a list of members a class promises to provide. No instance fields, no constructors; in the book's classic style there is no implementation and no `public` keyword on members — they are implicitly public. (C# 8+ allows default interface methods, but this course does not use them.)
- A class **implements** an interface by listing it after the base class and providing every member. Missing one → compile error.
- A class can implement **many** interfaces (plus one base class). That is how C# does multiple "types".
- Code against the interface:
  ```csharp
  List<IDescribable> items = new List<IDescribable>();
  items.Add(new CruiseShip(...));
  items.Add(new Product(...));              // if Product implements IDescribable
  foreach (IDescribable d in items) Console.WriteLine(d.Describe());
  ```
- Naming convention: `I` prefix (`IComparable`, `IDisposable`, `IEnumerable<T>`).
- Common BCL interfaces you already use: `IDisposable` (that is what `using` calls), `IEnumerable<T>` (that is what `foreach` needs), `IComparable<T>` (that is what `List.Sort()` uses).
- **Abstract class vs interface:** "is-a" with shared code → abstract class; "can-do" capability that unrelated classes can share → interface. A `Ship` is a `Ship`; a `Ship` *can be* `IDescribable`, and so can a `Product`.

---

## Extension methods

```csharp
public static class StringExtensions
{
    public static string Truncate(this string value, int maxLength)
    {
        if (string.IsNullOrEmpty(value) || value.Length <= maxLength) return value;
        return value.Substring(0, maxLength) + "…";
    }

    public static bool IsValidPrice(this string text, out decimal price)
    {
        return decimal.TryParse(text, out price) && price >= 0;
    }
}

// usage — looks like an instance method, but is a static method
string title = "Starting out with Visual C#";
lbl.Text = title.Truncate(10);              // "Starting o…"
if (txtPrice.Text.IsValidPrice(out decimal p)) { ... }
```

- Rules: `static class`, `static` method, **first parameter** has `this`, and the class must be in scope (same namespace or a `using`).
- The compiler rewrites `title.Truncate(10)` to `StringExtensions.Truncate(title, 10)`.
- Works on `null` too (no NullReferenceException — the call is static); check inside.
- Cannot override an existing instance method with the same signature — the instance method wins.
- `IEnumerable<T>` is the interface every collection implements; it simply means “something you can `foreach` over.” This is how LINQ adds `Where`/`Select` to every `IEnumerable<T>` (`docs/15`).

---

## Traps

1. **`virtual`/`override` mismatch.** Base without `virtual` + derived `override` → `CS0506`. Base `virtual` + derived without `override` → `CS0114` warning and base version called through a base reference.
2. **Forgetting `: base(...)`** when the base has no parameterless constructor → `CS7036`/`CS1729`.
3. **`private` base field used in derived class** → `CS0122`. Use `protected` or a property.
4. **`new` instead of `override`** → hides, does not replace; polymorphism silently calls the base version.
5. **Casting wrong type** → `InvalidCastException` at runtime; prefer `is`/`as`.
6. **`s.Passengers` on a `Ship` variable** → compile error; cast first.
7. **Instantiating an abstract class** → `CS0144`.
8. **Not overriding an abstract member** → `CS0534`.
9. **Interface member implemented without `public`** → `CS0535` ("does not implement interface member"); interface implementations must be public.
10. **Adding a member to an interface** breaks every implementing class — design interfaces small.
11. **Extension method class not in scope** → "no overload takes 1 argument"; add `using` or put it in the project namespace.
12. **Extension method with the same signature as an instance method** — the instance method always wins; your extension is dead code.
13. **Constructor order:** base constructor body runs before derived constructor body. Fields of the derived class are still default when the base constructor runs — do not call virtual methods from a constructor.
14. **`sealed`** class cannot be inherited; `sealed override` cannot be overridden further.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| basklass | base class | superclass |
| härledd klass | derived class | subclass |
| ärva | inherit | `:` |
| arv | inheritance | is-a |
| överskugga | hide | `new` |
| åsidosätta | override | `override` |
| virtuell | virtual | optional override |
| abstrakt klass | abstract class | cannot instantiate |
| abstrakt metod | abstract method | must override |
| polymorfism | polymorphism | one name, many behaviours |
| dynamisk bindning | dynamic dispatch | runtime choice |
| typomvandling | cast | `(Type)` |
| gränssnitt | interface | contract |
| implementera | implement | |
| kontrakt | contract | |
| förlängningsmetod | extension method | `this` parameter |
| statisk klass | static class | required for extensions |
| skyddad | protected | class + derived |
| förseglad | sealed | no inheritance |
| enkel arv | single inheritance | one base class |


---

## Exercise — build it yourself

**This is Lab 5's core.**

1. `abstract class Ship` with `Name`, `Year`, abstract `Describe()`; `CruiseShip` and `CargoShip` overrides.
2. `List<Ship> fleet`; fill from three TextBoxes; `foreach` into a `ListBox` — one loop, three behaviours.
3. Add `interface IStorable { string ToCsv(); }`; implement on both derived classes (one CSV line each, e.g. `$"C;{Name};{Year}"`).
4. Add `static class ShipExtensions { public static string Short(this Ship s) => ...; }` and use it in the loop.
5. Add a `Ship`-typed ComboBox and a details panel that casts with `as` and falls back gracefully.

**Lab 5 (Warehouse, optional)** comes after this chapter **and** `docs/15`: an abstract `Item`, derived `Perishable`/`Durable`, a `List<Item>`, polymorphism in the report, plus an interface. If you do the exercise, the lab is 45 minutes. No deadline.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

### `Ship.cs`

```csharp
using System;

namespace Fartyg
{
    public abstract class Ship
    {
        // Protected: derived classes can read these, the form cannot.
        protected Ship(string name, int year)
        {
            Name = name;
            Year = year;
        }

        public string Name { get; private set; }
        public int Year { get; private set; }

        // Abstract: every concrete ship MUST provide its own version.
        public abstract string Describe();

        // Short() is an extension method declared below. Calling it here is
        // allowed because extension methods are in scope in the same namespace.
        public override string ToString()
        {
            return this.Short();
        }
    }

    public interface IStorable
    {
        string ToCsv();
    }

    public class CruiseShip : Ship, IStorable
    {
        public CruiseShip(string name, int year, int passengers)
            : base(name, year)
        {
            Passengers = passengers;
        }

        public int Passengers { get; private set; }

        public override string Describe()
        {
            return $"{Name} ({Year}) – kryssning, {Passengers} passagerare";
        }

        public string ToCsv()
        {
            return $"C;{Name};{Year};{Passengers}";
        }
    }

    public class CargoShip : Ship, IStorable
    {
        public CargoShip(string name, int year, int capacityTon)
            : base(name, year)
        {
            CapacityTon = capacityTon;
        }

        public int CapacityTon { get; private set; }

        public override string Describe()
        {
            return $"{Name} ({Year}) – lastfartyg, {CapacityTon} ton";
        }

        public string ToCsv()
        {
            return $"G;{Name};{Year};{CapacityTon}";
        }
    }

    public static class ShipExtensions
    {
        // `this Ship s` makes this an extension method: it is called like
        // an instance method, but it is a static method in a static class.
        public static string Short(this Ship s)
        {
            return $"{s.Name} ({s.Year})";
        }
    }
}
```

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| TextBox | `txtName` | ship name |
| TextBox | `txtYear` | build year |
| TextBox | `txtExtra` | passengers or tonnage |
| RadioButton | `radCruise` | `Text = "Kryssning"`, `Checked = true` |
| RadioButton | `radCargo` | `Text = "Lastfartyg"` |
| Button | `btnAdd` | `Text = "Lägg till"` |
| ComboBox | `cboShips` | `DropDownStyle = DropDownList` |
| Label | `lblDetails` | empty, tall |

### `Form1.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace Fartyg
{
    public partial class Form1 : Form
    {
        // One list of the base type. It can hold any Ship subclass.
        private readonly List<Ship> _fleet = new List<Ship>();

        public Form1()
        {
            InitializeComponent();
        }

        private void btnAdd_Click(object sender, EventArgs e)
        {
            string name = txtName.Text.Trim();

            if (name == "")
            {
                MessageBox.Show("Ange ett namn.");
                return;
            }

            if (!int.TryParse(txtYear.Text, out int year))
            {
                MessageBox.Show("Ange ett giltigt byggår.");
                return;
            }

            if (!int.TryParse(txtExtra.Text, out int extra))
            {
                MessageBox.Show("Ange passagerare eller tonnage som heltal.");
                return;
            }

            try
            {
                // The variable is Ship, but the object is a subclass.
                // This is upcasting; it is always safe.
                Ship ship;
                if (radCruise.Checked)
                    ship = new CruiseShip(name, year, extra);
                else
                    ship = new CargoShip(name, year, extra);

                _fleet.Add(ship);
                cboShips.Items.Add(ship);
                cboShips.SelectedIndex = cboShips.Items.Count - 1;
            }
            catch (ArgumentException ex)
            {
                MessageBox.Show(ex.Message);
            }
        }

        private void cboShips_SelectedIndexChanged(object sender, EventArgs e)
        {
            // SelectedItem is object. `as` returns null if the cast is not
            // valid, instead of throwing like a direct cast would.
            Ship ship = cboShips.SelectedItem as Ship;

            if (ship == null)
            {
                lblDetails.Text = "Välj ett fartyg.";
                return;
            }

            // Three different behaviours through the same Ship-typed variable:
            // Describe() is virtual/abstract, ToCsv() is from the interface,
            // Short() is an extension method.
            lblDetails.Text =
                ship.Describe() + "\n" +
                "CSV: " + ship.ToCsv() + "\n" +
                "Kort: " + ship.Short();
        }
    }
}
```

### Why it is written this way

- `abstract class Ship` cannot be instantiated. It exists to hold shared state (`Name`, `Year`) and to force every subclass to implement `Describe()`.
- `: base(name, year)` runs the base constructor before the derived constructor body. Without it, `Name`/`Year` would never be set.
- `public override string Describe()` replaces the abstract method. The `override` keyword is required; without it you get a warning and polymorphism does not work as intended.
- `List<Ship>` holds `CruiseShip` and `CargoShip` objects because both are `Ship`. The loop calls `Describe()` once; the runtime picks the subclass version. That is polymorphism.
- `IStorable` is a contract: both classes promise `ToCsv()`. The form can call it without knowing which subclass it has.
- `ShipExtensions.Short(this Ship s)` is an extension method. It does not change `Ship`; it adds a callable method for any `Ship` (and subclass) in scope.
- `cboShips.SelectedItem as Ship` is the graceful cast. If the selected item were somehow not a `Ship`, `ship` is null and the fallback runs. A direct `(Ship)` cast would throw `InvalidCastException`.
- `cboShips.Items.Add(ship)` adds the object, not a string. The ComboBox calls `ToString()`. `Ship` overrides it to return `Short()`, so the ComboBox shows `"Aurora (2010)"` instead of `Fartyg.CruiseShip`.

---

## Exam check

1. Vad skrivs ut?

```csharp
class A { public virtual string M() => "A"; }
class B : A { public override string M() => "B"; }

A x = new B();
Console.WriteLine(x.M());
```

2. Vad krävs för att en härledd klass ska få åsidosätta en metod?

3. Vad är skillnaden mellan `abstract` och `virtual`?

4. Varför kan man inte skriva `new Shape()` när `Shape` är abstrakt?

5. Vad är skillnaden mellan en abstrakt klass och ett gränssnitt? Ge ett exempel på när man väljer vardera.

6. Vad måste en förlängningsmetod uppfylla? (Två saker.)

7. Sant/falskt: en klass kan ärva flera basklasser i C#.

8. Vad händer om en härledd klass deklarerar `public new string Describe()` i stället för `override`, och objektet anropas via en basreferens?

---

### Key

1. `B` — the object is a `B`, and `M` is virtual → runtime dispatch.
2. Base method must be `virtual` (or `abstract`); derived method must be `override` with the same signature and return type.
3. `virtual` has an implementation and may be overridden; `abstract` has no implementation, the containing class cannot be instantiated, and derived classes **must** override it.
4. Abstract classes are incomplete by design; the compiler forbids instantiation (`CS0144`).
5. Abstract class: shared state/code + "is-a" (`Ship` → `CruiseShip`), single inheritance. Interface: a capability contract with no state, multiple implementation (`IDisposable`, `IDescribable`).
6. It must be in a `static class`, be a `static` method, and its first parameter must have the `this` modifier (and the class must be in scope).
7. **False.** Single inheritance only; use interfaces for additional contracts.
8. The base version runs when called through a `Ship` reference (hiding, not overriding); only calls through a `CruiseShip` reference see the new method.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 12.1 Inheritance | 745–762 | **Read.** Base/derived, `protected`, `base`, `virtual`/`override`. |
| 12.2 Polymorphism | 763–772 | **Read twice.** The exam's favourite word. |
| 12.3 Abstract classes | 773–778 | **Read.** When the base is a concept, not an object. |
| 12.4 Extension methods | 779–786 | **Read.** `this` parameter, static class. |
| 12.5 Interfaces | 787–797 | **Read.** Contract, `I` naming, multiple interfaces. |
| Review | 798–808 | Skim. |

Next: `docs/14` — Ch 13. Databases, `DataGridView`, and just enough SQL to pass.
