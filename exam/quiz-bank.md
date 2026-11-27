# Exam quiz bank

**85 questions, one per concept the exam can ask.** Format: single choice unless marked **[flersvarsfråga]** (select all that apply). The real exam is 20 questions of these two shapes; 12/20 passes.

**How to use:** answer on paper *before* the key. For every miss, add one line to `exam/weak-spots.md` with the reason, not just the letter. Do a chapter's questions the day you read the chapter, then again in the last week.

**Language:** the questions are in English because the book's terms are English. The real exam is in Swedish — train that wording with `docs/16-swedish-terms.md` and the three Swedish mocks.

---

## Ch 1–2 — foundations, forms, events

**Q1.** What does the C# compiler produce?

- A. machine code the CPU runs directly
- B. Intermediate Language (IL), compiled further by the CLR at runtime
- C. a Python script
- D. a text file Windows reads line by line

**Q2.** Which sequence is the book's program-development process?

- A. design the logic → create the UI → write code → test → debug
- B. write code → design UI → compile → ship → test
- C. compile → design → debug → write → ship
- D. plan → compile → design → test → rewrite

**Q3.** In the designer, you change a button's `Name` from `button1` to `btnClose`. What else must change?

- A. nothing, the designer rewrites the handler
- B. every reference to `button1` in code, including the handler's name if you rename it
- C. the form's `Text`
- D. the project's namespace

**Q4.** What is the difference between a control's `Name` and its `Text`?

- A. none
- B. `Name` is the identifier used in code; `Text` is what the user sees
- C. `Text` is used in code; `Name` is what the user sees
- D. `Name` only exists for forms

**Q5.** `this.Close()` is called in `Form1_Load`. What happens?

- A. the form closes before it is shown, and the app exits
- B. nothing
- C. compile error
- D. the form stays open

**Q6.** [flersvarsfråga] Which are true about event handlers?

- A. the signature is usually `(object sender, EventArgs e)`
- B. the designer wires them with `+=`
- C. they are delegates
- D. they must be `static`

**Q7.** A `Label` is used to…

- A. accept keyboard input
- B. display text the user cannot edit
- C. display an image only
- D. group radio buttons

---

## Ch 3 — data, operators, parsing

**Q8.** `Console.WriteLine(7 / 2);` prints…

- A. `3.5`  B. `3`  C. `4`  D. `3,5`

**Q9.** `Console.WriteLine(7 % 2);` prints…

- A. `1`  B. `3`  C. `0`  D. `3.5`

**Q10.** `Console.WriteLine("Sum: " + 3 + 4);` prints…

- A. `Sum: 7`  B. `Sum: 34`  C. `7`  D. compile error

**Q11.** `Console.WriteLine(3 + 4 + " är summan");` prints…

- A. `34 är summan`  B. `7 är summan`  C. `3 + 4 är summan`  D. compile error

**Q12.** Which type should store money?

- A. `double`  B. `float`  C. `decimal`  D. `int`

**Q13.** What does `int.TryParse("12", out int n)` return, and what is `n`?

- A. `12`, `n` is `0`
- B. `true`, `n` is `12`
- C. `false`, `n` is `12`
- D. it throws `FormatException`

**Q14.** `double d = 3.9; int i = (int)d;` — `i` is…

- A. `4`  B. `3`  C. `3.9`  D. compile error

**Q15.** `Math.Round(2.5)` returns…

- A. `3`  B. `2`  C. `2.5`  D. `0`

**Q16.** What is wrong?

```csharp
int x;
Console.WriteLine(x);
```

- A. nothing  B. `x` is an unassigned local → compile error  C. prints `0`  D. prints `null`

**Q17.** Which is a valid named constant?

- A. `const double Vat = 0.25;`
- B. `constant double Vat = 0.25;`
- C. `readonly const Vat = 0.25;`
- D. `final double Vat = 0.25;`

**Q18.** On a Swedish machine, `1234.5.ToString("F2")` most likely shows…

- A. `1,234.50`  B. `1234,50`  C. `1 234,50`  D. `1234.5`

**Q19.** [flersvarsfråga] Which are value types?

- A. `int`  B. `string`  C. `bool`  D. `double`

---

## Ch 4 — decisions

**Q20.** What does `&&` do that `&` does not?

- A. nothing
- B. short-circuits: the right side is not evaluated when the left is false
- C. converts to `bool`
- D. compares strings

**Q21.** Why does `if (name != null && name.Length > 0)` not crash when `name` is null?

- A. `Length` handles null
- B. `&&` short-circuits after `name != null` is false
- C. `!=` converts null to `""`
- D. it can crash; the order does not matter

**Q22.** `if (flag = true)` — what is the problem?

- A. none
- B. assignment, not comparison; in C# the result is `bool`, so this assigns `true` and always enters
- C. compile error always
- D. `flag` must be `int`

**Q23.** `string a = "Hej"; string b = "Hej";` — `a == b` is…

- A. `false`, different objects
- B. `true`, `==` compares string content
- C. compile error
- D. `true` only with `Equals`

**Q24.** In the book's classic `switch` (constant cases, no patterns), which type is **not** used as the governing type?

- A. `int`  B. `char`  C. `string`  D. `double`

**Q25.** Two `RadioButton`s on the same form are not mutually exclusive. Most likely cause?

- A. they are in different containers (`GroupBox`/`Panel`)
- B. `Checked` is false
- C. they have the same `Name`
- D. `AutoCheck` is true

**Q26.** What is the safest way to read an `int` from a `TextBox`?

- A. `int.Parse(txt.Text)`
- B. `Convert.ToInt32(txt.Text)`
- C. `int.TryParse(txt.Text, out int n)` + check the result
- D. `(int)txt.Text`

**Q27.** In a `switch`, what happens if a `case` has no `break` and falls into the next case?

- A. allowed, like C
- B. compile error (`CS0163`) unless the case is empty
- C. runs both cases
- D. exits the method

---

## Ch 5 — loops, files, Random

**Q28.** Which loop always runs at least once?

- A. `while`  B. `for`  C. `do-while`  D. `foreach`

**Q29.** What is printed?

```csharp
for (int i = 0; i < 5; i++)
{
    if (i == 2) continue;
    if (i == 4) break;
    Console.Write(i);
}
```

- A. `01234`  B. `013`  C. `0134`  D. `012`

**Q30.** `Random.Next(1, 7)` returns…

- A. 1–7  B. 1–6  C. 0–6  D. 0–7

**Q31.** Why does `new Random()` inside a tight loop often produce the same number?

- A. `Random` is static
- B. the seed is time-based and the calls happen within the same tick
- C. `Next` caches
- D. it does not; this is a myth

**Q32.** `new StreamWriter("data.txt")` on an existing file…

- A. appends  B. overwrites  C. throws  D. renames the old file

**Q33.** Which loop reads a text file line by line correctly?

- A. `while (reader.EndOfStream) { ... }`
- B. `while (!reader.EndOfStream) { line = reader.ReadLine(); ... }`
- C. `foreach (var line in reader)`
- D. `reader.ReadLine()` once

**Q34.** `int a = 5; int b = a++; int c = ++a;` — values?

- A. a=7,b=5,c=7  B. a=7,b=6,c=6  C. a=6,b=5,c=6  D. a=7,b=6,c=7

---

## Ch 6 — methods

**Q35.** A `void` method…

- A. returns 0
- B. performs a task and returns nothing
- C. must be `static`
- D. cannot take parameters

**Q36.** What is printed?

```csharp
static void Change(int x) { x = 99; }
int n = 1;
Change(n);
Console.WriteLine(n);
```

- A. `99`  B. `1`  C. `0`  D. compile error

**Q37.** Same, but `static void Change(ref int x)`. Result?

- A. `99`  B. `1`  C. `0`  D. compile error

**Q38.** Difference between `ref` and `out`?

- A. none
- B. `ref` must be assigned before the call; `out` must be assigned inside the method
- C. `out` is for classes only
- D. `ref` returns a value

**Q39.** [flersvarsfråga] Which are true about method overloading?

- A. same name, different parameter lists
- B. can differ only by return type
- C. the compiler picks by arguments at the call site
- D. can be in the same class

---

## Ch 7 — arrays and lists

**Q40.** For `int[] a = new int[5];`, the valid indices are…

- A. 1–5  B. 0–4  C. 0–5  D. 1–4

**Q41.** `a[5]` on that array throws…

- A. `ArgumentOutOfRangeException`  B. `IndexOutOfRangeException`  C. `NullReferenceException`  D. nothing

**Q42.** `int[] a = {1,2,3}; int[] b = a; b[0] = 9;` — `a[0]` is…

- A. `1`  B. `9`  C. `0`  D. compile error

**Q43.** `List<int>` uses which property for its size?

- A. `Length`  B. `Count`  C. `Size`  D. `Capacity`

**Q44.** Removing items from a `List<T>` inside `foreach` causes…

- A. nothing  B. `InvalidOperationException`  C. skipped items only  D. a compile error

**Q45.** `int[,] g = new int[3,4];` — `g.Length` is…

- A. 3  B. 4  C. 7  D. 12

**Q46.** `Array.BinarySearch` requires…

- A. unique values  B. a sorted array  C. a `List<T>`  D. strings only

**Q47.** `Array.Sort(a)`…

- A. returns a new sorted array
- B. sorts `a` in place
- C. only works on `List<T>`
- D. sorts descending

---

## Ch 8 — strings

**Q48.** `"Programming".Substring(3, 4)` is…

- A. `"gram"`  B. `"ogra"`  C. `"gramm"`  D. `"Pro"`

**Q49.** `"abc".IndexOf("z")` returns…

- A. `0`  B. `-1`  C. `3`  D. throws

**Q50.** What is printed?

```csharp
string s = "hej";
s.ToUpper();
Console.WriteLine(s);
```

- A. `HEJ`  B. `hej`  C. `Hej`  D. compile error

**Q51.** Why use `StringBuilder` in a loop?

- A. it is required for `string`
- B. `string` is immutable; `+=` allocates a new string every iteration
- C. it supports `foreach`
- D. it converts to `int`

**Q52.** `"a,b,,c".Split(',').Length` is…

- A. 3  B. 4  C. 5  D. 2

**Q53.** `$"{price:C}"` formats `price` as…

- A. a percentage  B. currency for the current culture  C. an integer  D. a date

**Q54.** `"  hej  ".Trim()` returns…

- A. `"  hej  "`  B. `"hej"`  C. `"hej  "`  D. `"  hej"`

---

## Ch 9 — structs, enums, dictionaries, tuples

**Q55.** A `struct` differs from a `class` in that a struct…

- A. is a value type and is copied on assignment
- B. cannot have methods
- C. cannot have properties
- D. is always immutable

**Q56.** `DateTime d = new DateTime(2026, 12, 9); d.AddDays(1); Console.WriteLine(d.Day);` prints…

- A. `10`  B. `9`  C. `1`  D. compile error

**Q57.** For `enum Color { Red, Green = 5, Blue }`, `(int)Color.Blue` is…

- A. `2`  B. `5`  C. `6`  D. `0`

**Q58.** `default(Color)` is…

- A. `Red` (0)  B. `Green`  C. `Blue`  D. `null`

**Q59.** Reading a missing key with `dict["missing"]`…

- A. returns `null`  B. returns `0`  C. throws `KeyNotFoundException`  D. adds the key

**Q60.** The safe dictionary read is…

- A. `dict["k"]`
- B. `dict.TryGetValue("k", out int v)`
- C. `dict.Get("k")`
- D. `dict.Keys.Contains("k")` then `dict["k"]` — works, but does two lookups (the key can disappear between them)

---

## Ch 10 — classes and objects

**Q61.** A class is to an object as…

- A. a variable is to a value
- B. a blueprint is to a house
- C. a method is to a parameter
- D. a file is to a folder

**Q62.** A constructor…

- A. has the class's name and no return type
- B. has the class's name and returns the object
- C. is always `void`
- D. is called manually after `new`

**Q63.** You define only `public Product(string name)`. What happens to `new Product()`?

- A. works, name is null
- B. compile error — the implicit parameterless constructor is gone
- C. works, calls the string constructor with null
- D. throws at runtime

**Q64.** Why prefer a property over a public field?

- A. properties are faster
- B. the `set` can validate and the class controls its data
- C. fields cannot be `int`
- D. properties are required by WinForms

**Q65.** `static` means…

- A. one copy per object
- B. one copy for the class, callable without an object
- C. the member cannot change
- D. the member is private

**Q66.** A static method can directly use…

- A. instance fields
- B. `this`
- C. other static members and its own locals/parameters
- D. the form's controls

**Q67.** `ShowDialog()` differs from `Show()` by…

- A. being modal and returning a `DialogResult`
- B. opening faster
- C. being non-modal
- D. requiring a constructor

**Q68.** `Product b = a;` where `a` is a `Product`…

- A. copies the object
- B. copies the reference; `b` and `a` are the same object
- C. creates a clone
- D. is a compile error

---

## Ch 11 — more classes

**Q69.** `lst.Items.Add(product)` shows `Lab4.Product`. Fix?

- A. add `.ToString()`
- B. `public override string ToString()`
- C. make the class `public`
- D. use `List<string>`

**Q70.** `p?.Name ?? "saknas"` when `p` is null gives…

- A. `NullReferenceException`  B. `"saknas"`  C. `null`  D. `""`

**Q71.** A copy constructor that does `_list = other._list;` performs…

- A. a deep copy  B. a shallow copy — both objects share the list  C. a compile error  D. a clone of each element

**Q72.** The argument-less object-initializer form `new Product { Price = 10m }` requires…

- A. a parameterless constructor
- B. a static class
- C. `init` properties only
- D. an interface

**Q73.** An immutable class…

- A. has public setters
- B. cannot change state after construction; methods return new instances
- C. must be `static`
- D. cannot have properties

**Q74.** "Order has OrderLines" is…

- A. inheritance  B. aggregation/composition  C. an interface  D. a static field

---

## Ch 12 — inheritance, polymorphism, interfaces

**Q75.** What is printed?

```csharp
class A { public virtual string M() => "A"; }
class B : A { public override string M() => "B"; }
A x = new B();
Console.WriteLine(x.M());
```

- A. `A`  B. `B`  C. compile error  D. `AB`

**Q76.** `new Shape()` where `Shape` is `abstract`…

- A. works  B. compile error  C. returns null  D. throws at runtime

**Q77.** A class can inherit…

- A. many base classes  B. one base class and many interfaces  C. only interfaces  D. one interface

**Q78.** `protected` members are visible to…

- A. everyone
- B. the class and derived classes
- C. the same assembly only
- D. nobody

**Q79.** `override` vs `new` in a derived class:

- A. same thing
- B. `override` replaces the virtual method (polymorphic); `new` hides it
- C. `new` is required
- D. `override` only works on abstract methods

**Q80.** A method `public static string Short(this Ship s)` must be…

- A. in a static class, first parameter marked `this`
- B. in the same class as `Ship`
- C. `virtual`
- D. an interface member

**Q81.** [flersvarsfråga] Which are true about interfaces?

- A. a class can implement several
- B. they can contain fields
- C. members are implicitly public
- D. they define a contract

---

## Ch 13–15 — databases, delegates, LINQ

**Q82.** A primary key…

- A. can repeat  B. uniquely identifies a row  C. is always a string  D. is optional

**Q83.** Correct SQL string literal?

- A. `WHERE Name = "Kaffe"`  B. `WHERE Name = 'Kaffe'`  C. `WHERE Name == 'Kaffe'`  D. `WHERE Name = Kaffe`

**Q84.** `Func<int, string>` is a delegate that…

- A. takes a string, returns int
- B. takes an int, returns string
- C. takes nothing, returns int
- D. takes two ints

**Q85.** A LINQ query is executed…

- A. when it is assigned
- B. when enumerated/materialised (`foreach`, `ToList`, `Count`)
- C. at compile time
- D. only on the UI thread

---

## Answer key

**Q1 B.** Roslyn emits IL; the CLR/JIT turns IL into machine code per method.
**Q2 A.** Design the logic → create the UI → write code → test → debug; the book's five steps.
**Q3 B.** `Name` is the code identifier; renaming it breaks every reference and the handler name (unless you rename consistently).
**Q4 B.** `Name` = identifier in code, `Text` = displayed caption.
**Q5 A.** `Load` runs before the form is shown; closing there ends the app.
**Q6 A B C.** Handlers are delegates with `(object, EventArgs)`; no `static` requirement.
**Q7 B.** Label = read-only display; TextBox accepts input.
**Q8 B.** `int / int` is integer division, truncates.
**Q9 A.** `%` remainder.
**Q10 B.** Left-to-right: string first → concatenation: `"Sum: 3"` then `"Sum: 34"`.
**Q11 B.** Numbers first → `7`, then concatenation.
**Q12 C.** `decimal` has exact base-10 semantics; `double` has binary rounding.
**Q13 B.** `TryParse` returns `bool`; on success `n` gets the value.
**Q14 B.** Cast truncates.
**Q15 B.** Banker's rounding: `2.5` → `2` (to even).
**Q16 B.** Unassigned local is a compile error (`CS0165`).
**Q17 A.** `const` + type + name + initializer.
**Q18 B.** `F2` is fixed-point with two decimals and no group separator, so Swedish culture gives `1234,50`. (`N2` would add a group separator: `1 234,50`.)
**Q19 A C D.** `string` is a reference type.
**Q20 B.** `&&` short-circuits; `&` always evaluates both.
**Q21 B.** Short-circuit protects the dereference.
**Q22 B.** `=` assigns; `flag` becomes `true`, condition is `true`.
**Q23 B.** `string` overloads `==` to compare content.
**Q24 D.** The book's classic switch uses integral types, `char`, `string`, `bool`, and enums. C# 7 pattern switches can also match `double`/`decimal`, but that is outside this course.
**Q25 A.** Radio buttons are exclusive only within the same container.
**Q26 C.** `TryParse` never throws; check the `bool`.
**Q27 B.** Non-empty fall-through needs `break`/`return`/`goto`; `CS0163`.
**Q28 C.** Post-test.
**Q29 B.** 0,1 printed; 2 skipped; 3 printed; 4 breaks.
**Q30 B.** Max is exclusive.
**Q31 B.** Time-based seed repeats within the same tick; one `Random` field.
**Q32 B.** `StreamWriter(path)` truncates; use `AppendText`/`new StreamWriter(path, true)`.
**Q33 B.** Check `!EndOfStream` before each read.
**Q34 A.** `b=5` (post), `a` becomes 6, `++a` makes 7 and `c=7`.
**Q35 B.** No return value.
**Q36 B.** Value parameter: the copy changes, `n` does not.
**Q37 A.** `ref` aliases the caller's variable.
**Q38 B.** `ref` in/out, initialized by caller; `out` assigned by callee.
**Q39 A C D.** Return type alone cannot distinguish overloads (B false).
**Q40 B.** Zero-based, `Length` 5 → 0–4.
**Q41 B.** `IndexOutOfRangeException`.
**Q42 B.** Arrays are reference types; `b` aliases `a`.
**Q43 B.** `Count` (property).
**Q44 B.** The enumerator detects modification.
**Q45 D.** Total elements 3×4.
**Q46 B.** Binary search requires sorted input.
**Q47 B.** In-place; `OrderBy` is the LINQ one that returns a new sequence.
**Q48 A.** Start index 3, length 4: g-r-a-m.
**Q49 B.** Not found = −1.
**Q50 B.** Strings are immutable; the result of `ToUpper()` was discarded.
**Q51 B.** Repeated concatenation copies the whole string each time.
**Q52 B.** Four parts: `"a"`, `"b"`, `""`, `"c"`.
**Q53 B.** Currency symbol per current culture.
**Q54 B.** Leading/trailing whitespace removed.
**Q55 A.** Struct = value type, copied; can have methods/properties; not automatically immutable.
**Q56 B.** `AddDays` returns a new `DateTime`; `d` unchanged.
**Q57 C.** Red=0, Green=5, Blue=6.
**Q58 A.** `default` enum = 0 = first member.
**Q59 C.** Indexer throws for a missing key.
**Q60 B.** `TryGetValue` returns `bool`, no exception.
**Q61 B.** Class = blueprint, object = instance.
**Q62 A.** Same name, no return type (not even `void`).
**Q63 B.** Any declared constructor suppresses the implicit parameterless one.
**Q64 B.** Encapsulation + validation.
**Q65 B.** Class-level, shared, no instance.
**Q66 C.** No `this`, no instance fields; static members and parameters only.
**Q67 A.** Modal, blocks, returns `DialogResult`.
**Q68 B.** Reference assignment, not a copy.
**Q69 B.** `ListBox` calls `ToString()`; override it (or add a formatted string).
**Q70 B.** Null-conditional yields null, `??` substitutes.
**Q71 B.** Shallow: the list reference is shared.
**Q72 A.** It calls the parameterless constructor, then sets properties. (With constructor arguments — `new Product("Kaffe") { Price = 10m }` — no parameterless constructor is needed.)
**Q73 B.** State fixed at construction; methods return new instances.
**Q74 B.** "Has-a" = aggregation/composition; inheritance is "is-a".
**Q75 B.** Virtual dispatch uses the runtime type.
**Q76 B.** Abstract classes cannot be instantiated (`CS0144`).
**Q77 B.** Single base class + multiple interfaces.
**Q78 B.** Class + derived classes (not the form).
**Q79 B.** `override` participates in polymorphism; `new` hides.
**Q80 A.** Static class, static method, `this` on the first parameter.
**Q81 A C D.** Interfaces have no instance fields, members are implicitly public, they are contracts.
**Q82 B.** Unique, non-null row identifier.
**Q83 B.** Single quotes for string literals; `==` is C#, not SQL.
**Q84 B.** Last type parameter is the return type.
**Q85 B.** Deferred execution: the query runs when enumerated/materialised.

---

## Score tracker

| Date | Score /85 | Chapters below 70% | Weak-spots entries added |
|---|---|---|---|
| | | | |
| | | | |

Below 70% on a chapter → reread that chapter's brief and its "Traps" list, then redo only those questions the next day.
