# Cheat sheet — one page of facts, one page of blanks

> Read the filled page the day before your exam. Then cover the right column and reproduce the blanks from memory. If you can fill the blank page twice, you know the exam.

---

## Filled

### Types

| Type | Size | Swedish | Default | Literal |
|---|---|---|---|---|
| `int` | 4 B | heltal | `0` | `42` |
| `long` | 8 B | långt heltal | `0` | `42L` |
| `double` | 8 B | flyttal | `0.0` | `3.14` |
| `decimal` | 16 B | decimaltal | `0m` | `49.90m` |
| `char` | 2 B | tecken | `'\0'` | `'A'` |
| `string` | ref | sträng | `null` | `"hej"` |
| `bool` | 1 B | boolesk | `false` | `true` |

Money → `decimal`. Whole numbers → `int`. Text → `string`. Yes/no → `bool`.

### Conversion

```csharp
int.Parse(s)            // throws FormatException
int.TryParse(s, out int n)   // returns bool, n = 0 on failure
(double)7 / 2           // 3.5 — cast one operand
(int)3.9                // 3 — truncates
Convert.ToInt32(3.9)    // 4 — rounds
Math.Round(2.5)         // 2 — banker's rounding (to even)
```

`int / int` = integer division. `%` = remainder. `"a" + 1 + 2` = `"a12"`; `1 + 2 + "a"` = `"3a"`.

### Operators (high → low)

`()` → `++ -- !` (unary) → `* / %` → `+ -` → `< <= > >=` → `== !=` → `&&` → `||` → `= += -=`

`&&`/`||` short-circuit; `&`/`|` do not. `=` assigns, `==` compares. `x++` returns then increments; `++x` increments then returns.

### Control flow

```csharp
if (cond) { } else if (cond) { } else { }
switch (x) { case 1: ...; break; default: ...; break; }   // int/char/string/bool/enum
for (int i = 0; i < n; i++) { }
while (cond) { }
do { } while (cond);        // at least once, semicolon
foreach (var x in collection) { }   // read-only
break;      // leave loop/switch
continue;   // next iteration
```

`switch` case labels are constants; `case x > 10:` is invalid (relational patterns look like `case > 10:`, C# 9+). Non-empty fall-through needs `break` (`CS0163`).

### Methods

```csharp
static int Add(int a, int b) { return a + b; }   // value params
static void Change(ref int x) { x = 1; }         // caller must initialize
static bool TryGet(out int x) { x = 1; return true; }  // callee must assign
```

Overload = same name, different parameter list. Return type alone does not distinguish.

### Classes

```csharp
public class Product
{
    private string _name;                       // field
    public string Name                          // property
    {
        get { return _name; }
        set { if (string.IsNullOrEmpty(value)) throw new ArgumentException(); _name = value; }
    }
    public decimal Price { get; set; }          // auto-property
    public int Id { get; }                      // read-only
    public Product() { }                        // parameterless
    public Product(string name) : this() { Name = name; }
    public override string ToString() => $"{Name} ({Price:C})";
}
```

- Any declared constructor removes the implicit parameterless one (classes).
- `this` = current object; `base` = base part; `static` = one per class.
- Class = reference type; struct = value type; `string` = immutable reference type.
- `==` on class objects = reference equality unless overloaded.

### OOP

| Concept | Keyword | Meaning |
|---|---|---|
| Inheritance | `: Base` | is-a; one base class |
| Override | `virtual` + `override` | runtime dispatch |
| Hide | `new` | compile-time hiding, no polymorphism |
| Abstract class | `abstract` | cannot instantiate; may have abstract members |
| Interface | `interface` | contract; multiple; no instance fields |
| Extension | `static` class + `this` first param | adds methods to existing types |
| Protected | `protected` | class + derived |
| Sealed | `sealed` | no further inheritance/override |

### Exceptions

```csharp
try { risky(); }
catch (FormatException) { ... }
catch (IOException ex) { MessageBox.Show(ex.Message); }
finally { cleanup(); }
```

`NullReferenceException`, `IndexOutOfRangeException`, `FormatException`, `DivideByZeroException` (integers only), `InvalidCastException`, `KeyNotFoundException`, `InvalidOperationException` (collection modified during `foreach`, empty `First()`).

### Collections

| Need | Use | Size |
|---|---|---|
| fixed same-type group | `T[]` | `Length`, 0-based |
| resizable | `List<T>` | `Count` |
| key → value | `Dictionary<K,V>` | `Count` |
| 2-D grid | `T[,]` | `GetLength(dim)`, `Length` = total |
| rows of different length | `T[][]` | `Length` per row |

`List<T>`: `Add`, `Insert`, `Remove`, `RemoveAt`, `Clear`, `Contains`, `IndexOf`, `Sort`. Do not remove inside `foreach` — iterate backwards.

### Strings

```csharp
s.Length; s.Substring(start, length); s.IndexOf("x");   // -1 if missing
s.Split(','); s.Trim(); s.ToUpper(); s.ToLower(); s.Replace("a", "b");
s.Contains("x"); s.StartsWith("a"); s.EndsWith("z"); s.PadLeft(5);
string.Join(" ", array); $"x = {x:N2}";  s.ToString("C");  // culture-aware
```

Immutable: every method returns a new string. `+=` in a loop is O(n²); use `StringBuilder`.

### WinForms

| Control | Purpose | Key members |
|---|---|---|
| `Label` | read-only text | `Text` |
| `TextBox` | input | `Text`, `MaxLength`, `Multiline`, `ReadOnly` |
| `Button` | action | `Click` |
| `CheckBox` | independent on/off | `Checked` |
| `RadioButton` | one of a group | `Checked`; group by container |
| `ListBox` | list | `Items`, `SelectedIndex`, `SelectedItem` |
| `ComboBox` | dropdown | `Items`, `SelectedIndex`, `SelectedItem`, `Text` |
| `PictureBox` | image | `Image`, `SizeMode` |
| `Timer` | periodic | `Interval`, `Tick`, `Start/Stop` |
| `MenuStrip` | menu | `&` mnemonics |
| `DataGridView` | table | `DataSource`, `Columns`, `SelectedRows` |

`Name` = code identifier, `Text` = visible caption. `TabIndex` = tab order. `AcceptButton`/`CancelButton` on the form. `Show()` modeless; `ShowDialog()` modal → `DialogResult`. Closing the startup form exits the app. `ComboBox.DataSource` is not used in this course.

### Files

```csharp
File.ReadAllText(path); File.WriteAllText(path, text);
File.ReadAllLines(path); File.WriteAllLines(path, lines);
File.Exists(path); File.AppendAllText(path, line + Environment.NewLine);

using (StreamWriter w = new StreamWriter(path, append: true))
    w.WriteLine(line);

using (StreamReader r = new StreamReader(path))
    while (!r.EndOfStream) { string line = r.ReadLine(); }
```

`StreamWriter(path)` overwrites; `append: true` adds. Path: `Application.StartupPath` for files next to the `.exe`. Always `try/catch (IOException)`.

### SQL

```sql
SELECT Name, Price FROM Products WHERE Price > 100 ORDER BY Price DESC;
SELECT * FROM Products WHERE Name LIKE 'K%';
SELECT COUNT(*), AVG(Price) FROM Products;
SELECT p.Name, c.Name FROM Products p INNER JOIN Categories c ON p.CategoryId = c.Id;
```

Strings in **single quotes**; `IS NULL` not `= NULL`; `<>` (or `!=`) for not equal — the book uses `<>`; `AND` before `OR`; `ORDER BY` last. `DataGridView` edits stay in the bound `DataTable` until `adapter.Update(table)` runs (book's `UpdateAll` is .NET Framework-only).

### LINQ

```csharp
var q = from p in products
        where p.Price > 50
        orderby p.Name
        select p.Name;

var q2 = products.Where(p => p.Price > 50)
                 .OrderBy(p => p.Name)
                 .Select(p => p.Name);
```

Deferred: runs on `foreach`/`ToList`/`Count`/`First`. `First()` throws when empty; `FirstOrDefault()` returns `null`/`0`. `OrderBy` returns a new sequence. `Func<T,TResult>` last type = return. `Action<T>` returns void. `Predicate<T>` returns `bool`.

### Top 12 traps

1. `int / int` truncates; cast one operand for a real division.
2. `=` vs `==`; `if (x = 5)` is CS0029; `if (flag = true)` compiles and is always true.
3. `&&` before `||`; parenthesise mixed conditions.
4. `TryParse` everywhere a user types a number.
5. Unassigned local = compile error; unassigned field = default.
6. Array/list index 0-based; `Length`/`Count` are one past the last index.
7. `foreach` + remove = `InvalidOperationException`.
8. `string` immutable; `ToUpper()` result must be assigned.
9. Parameterized constructor removes the default one.
10. `virtual`/`override` for polymorphism; `new` only hides.
11. Deferred LINQ: nothing runs until enumeration.
12. Swedish decimals: comma; `"C"`/`"N2"` use current culture.

---

## Blank recall page

Cover everything above. Fill these from memory, then check.

**Types:** `int` __ B, `double` __ B, `decimal` __ B, `char` __ B. Money uses ______. Default `bool` = ______, default `string` = ______.

**Conversions:** `int.Parse` throws ______. `TryParse` returns ______. `(int)3.9` = ______. `Convert.ToInt32(3.9)` = ______. `Math.Round(2.5)` = ______.

**Operators:** precedence: `()` → ______ → ______ → ______ → ______ → ______ → ______ → `=`. `x++` returns ______; `++x` returns ______.

**Control:** `do-while` runs at least ______ and ends with ______. `switch` case labels are ______ (`case x > 10:` is invalid; C# 9+ relational patterns look like `case > 10:`). Missing `break` in a non-empty case = ______.

**Methods:** `ref` must be ______ before the call; `out` must be ______ inside the method. Overload differs by ______, not by ______.

**Classes:** a constructor has ______ and no ______. Declaring any constructor removes ______. `static` = ______ per class. `this` = ______. Class = ______ type; struct = ______ type. `==` on objects compares ______ by default.

**OOP:** inheritance = ______-a; aggregation = ______-a. `virtual` + ______ = polymorphism. `new` ______, does not override. Abstract class cannot be ______. A class inherits ______ base class and ______ interfaces. Extension method: ______ class, ______ first parameter.

**Collections:** array size = ______; `List<T>` size = ______. `int[,]` total = ______; dimension size = ______. Removing from a `List` inside `foreach` throws ______.

**Strings:** `Substring(3, 4)` starts at ______ and takes ______ characters. `IndexOf` missing = ______. `Split` keeps empty entries unless ______. `string` is ______, so `ToUpper()` must be ______. Loop concatenation needs ______.

**WinForms:** `Name` = ______, `Text` = ______. `Show()` = ______, `ShowDialog()` = ______ and returns ______. Closing the startup form ______.

**Files:** `StreamWriter(path)` ______ the file; append needs ______. Read lines with `while (!reader.______)`. Files next to the `.exe`: ______.

**SQL:** strings use ______ quotes. Not equal is ______. Null test is ______. Sort clause is ______ and comes ______. Grid edits persist with ______.

**LINQ:** query syntax order: ______ → ______ → ______ → ______. Deferred execution: runs on ______. `First()` on empty throws ______; `FirstOrDefault()` returns ______. `OrderBy` returns ______.

**Top traps:** 1 ______ 2 ______ 3 ______ 4 ______ 5 ______ 6 ______ 7 ______ 8 ______ 9 ______ 10 ______ 11 ______ 12 ______.
