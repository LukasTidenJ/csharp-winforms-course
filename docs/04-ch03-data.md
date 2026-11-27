# 04 — Ch 3: Processing data

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Build the Kvitto form, make it crash on `abc`, then catch and fix it.
> **Optional book:** Ch 3 §3.1–3.7 and §3.9–3.10 (pp. 115–163, 164–174). Skim §3.11–3.12.
> **Time:** 3–4 h. This is the densest chapter in the book and the one Lab 1 tests.
> **You are done when:** you can predict the output of `5 / 2`, `5 / 2.0`, `5 % 2`, `"5" + 2`, and `int.Parse("")` — and fix each.

---

## Chapter summary — read this first

This chapter turns text into numbers and numbers back into text. If you remember one thing: **`TextBox.Text` is always a string** — even when the user types `42`.

- **Types:** `int` whole numbers, `double` decimals, `decimal` money, `char` one character, `string` text, `bool` true/false.
- **Integer division** throws away the remainder: `9 / 2` is `4`. Use `9.0 / 2` for `4.5`.
- **`%`** gives the remainder: `9 % 2` is `1`.
- **`Parse`** converts text and throws `FormatException` on bad input; **`TryParse`** returns `true`/`false` instead.
- **`ToString`** formats output: `"N2"`, `"F2"`, `"C"`, `"P1"`.
- **`try`/`catch`** handles runtime errors without crashing the app.
- **Fields** live as long as the form; **locals** die when the method ends.

Read the sections, then build the Kvitto exercise at the end.

---

## Types you must know cold

| C# type | Swedish | Size | Range / values | Default (field) | Literal |
|---|---|---|---|---|---|
| `int` | heltal | 4 B | −2 147 483 648 … 2 147 483 647 | `0` | `42`, `-7` |
| `long` | långt heltal | 8 B | ±9.2·10¹⁸ | `0` | `42L` |
| `double` | flyttal | 8 B | ~±1.7·10³⁰⁸, 15–16 digits | `0.0` | `3.14`, `2.0` |
| `decimal` | decimaltal (pengar) | 16 B | ±7.9·10²⁸, 28–29 digits | `0m` | `19.99m` |
| `char` | tecken | 2 B | one UTF-16 character | `'\0'` | `'A'` |
| `string` | teckensträng | ref | text or `null` | `null` | `"hej"` |
| `bool` | boolesk | 1 B | `true` / `false` | `false` | `true` |

**Choosing:** whole counts → `int`; measurements and science → `double`; **money → `decimal`** (exact base-10, no `0.1 + 0.2 = 0.30000000000000004`); yes/no → `bool`; one character → `char`; text → `string`.

`double` is binary floating point: `0.1` cannot be represented exactly. `decimal` is base-10: exactly what a cash register needs. The exam asks "vilken typ för pris?" → `decimal`.

**Declaration, assignment, initialisation:**

```csharp
int count;              // declaration; local variable is UNASSIGNED
count = 5;              // assignment
int total = 0;          // declaration + initialisation
int a = 1, b = 2;       // two in one line (legal, use sparingly)
const double TaxRate = 0.25;   // named constant: must be initialised here, never changes
```

Using an **unassigned local** is a compile error (`CS0165: Use of unassigned local variable`). A **field** (declared in the class, outside any method) is automatically `0`/`false`/`null` — that difference is exam material.

---

## Arithmetic — the five rules

```csharp
int    x = 5 / 2;        // 2      integer division TRUNCATES
double y = 5 / 2.0;      // 2.5    one operand is double → double division
int    r = 5 % 2;        // 1      remainder (modulo)
int    z = 2 + 3 * 4;    // 14     * / % before + -
int    w = (2 + 3) * 4;  // 20     parentheses first
```

Order of precedence (high → low): `()` → unary `-` `!` → `* / %` → `+ -` → comparisons → `&&` → `||` → assignment. When unsure, parenthesise — it costs nothing and examiners love it.

**Combined assignment:** `x += 3` is `x = x + 3`; same for `-=`, `*=`, `/=`, `%=`. **Increment:** `x++` adds 1. Prefix vs postfix matters only inside a larger expression (Ch 5).

**Overflow:** `int big = int.MaxValue; big = big + 1;` wraps to `−2 147 483 648` (unchecked by default). For money-sized sums use `long`/`decimal`. `int.MaxValue` and `int.MinValue` are worth remembering.

**`+` is overloaded:** number + number adds; **string + anything concatenates**:

```csharp
"5" + 2      // "52"   string wins
5 + 2 + ""   // "7"    left to right: 5+2 first
"" + 5 + 2   // "52"   string first → everything after concatenates
```

That last pair is a classic exam question. `1 + 2 + "3"` = `"33"`, `"1" + 2 + 3` = `"123"`.

---

## From TextBox to number: `Parse`

```csharp
int    count  = int.Parse(txtCount.Text);
double price  = double.Parse(txtPrice.Text);
decimal money = decimal.Parse(txtMoney.Text);
```

`Parse` reads the *current culture's* format. On a Swedish machine the decimal separator is **comma**: `double.Parse("1,5")` → 1.5, while `double.Parse("1.5")` → **FormatException** (the dot is read as a thousands separator, and `"1.5"` is then malformed). On an English machine it is the reverse. This is why the same program works in the lab and fails at home.

**Culture-proof alternative** (use it whenever input may come from either convention):

```csharp
double d = double.Parse(txt.Text, System.Globalization.CultureInfo.InvariantCulture);
```

`int.Parse("42")` → 42. `int.Parse("4.2")` → FormatException (ints have no decimal part). `int.Parse("")` → FormatException. `int.Parse(null)` → ArgumentNullException.

**Casting** is the other direction, and it *truncates* rather than rounds:

```csharp
double d = 3.9;
int i = (int)d;          // 3   — truncation toward zero
int j = Convert.ToInt32(3.9);  // 4 — rounds to nearest even! 2.5 → 2, 3.5 → 4
int k = (int)Math.Round(3.9);  // 4
```

`Math.Round` uses **banker's rounding** (to even) by default: `Math.Round(2.5)` = `2`, `Math.Round(3.5)` = `4`. If the exam asks "vad blir Math.Round(2.5)?" the answer is **2**, not 3. Use `Math.Round(x, MidpointRounding.AwayFromZero)` to get school rounding.

Implicit conversions widen without loss (`int` → `double` → `decimal`). Narrowing (`double` → `int`) needs an explicit cast, and you accept truncation.

---

## Formatting output: `ToString`

```csharp
double v = 1234.5678;
v.ToString("N2")   // "1 234,57"  (sv-SE; the gap is a non-breaking space)
v.ToString("F2")   // "1234,57"   fixed 2 decimals, no thousands separator
v.ToString("C")    // "1 234,57 kr"  currency, current culture
v.ToString("P1")   // "123 456,8 %"  multiplies by 100
v.ToString("E2")   // "1,23E+003"  scientific
(42).ToString("D5") // "00042"     integer zero-padding
```

- `N` = number with group separators; `F` = fixed; `C` = currency; `P` = percent; `E` = scientific; `D` = digits (integers only).
- The **number after the letter** = decimal places.
- Output follows the machine's culture. On Swedish Windows you get comma and `kr`; on English, dot and `$`. The exam may ask what `1234.5.ToString("N2")` produces — answer with the *format's shape*, and note that the separator depends on culture.
- `ToString()` with no format on a `double` gives the shortest round-trippable text (`2.5`, not `2.500000`).

**Interpolation preview** (Ch 8 makes it official): `$"Total: {total:C}"` is `"Total: " + total.ToString("C")`.

---

## Exceptions and `try`/`catch`

```csharp
try
{
    int count = int.Parse(txtCount.Text);
    lblResult.Text = (100 / count).ToString();
}
catch (FormatException ex)
{
    MessageBox.Show("Ange ett heltal. " + ex.Message);
}
catch (DivideByZeroException)
{
    MessageBox.Show("Nämnaren får inte vara 0.");
}
```

- `try` = "attempt this"; `catch` = "if this exception type is thrown, do this instead".
- The program does **not** crash if the exception is caught. Uncaught → the yellow "unhandled exception" dialog and the app dies.
- Catch **specific** types, most specific first. `catch (Exception ex)` catches everything and hides bugs; use it only as a last resort around user input.
- `ex.Message` is the runtime's text ("Input string was not in a correct format."). `ex.GetType().Name` gives `FormatException`.
- You can throw your own: `throw new ArgumentException("Ålder måste vara positiv");` (Ch 11/12 use this in constructors).

**Three exception families you will meet:** `FormatException` (bad text → number), `DivideByZeroException` (integer `/ 0`; `double / 0` gives `Infinity`, not an exception), `NullReferenceException` (calling a method on `null` — Ch 11).

**`TryParse` is the polite version** (Ch 4 §4.5, but you will want it in Lab 1):

```csharp
int n;
if (int.TryParse(txtCount.Text, out n))
    lblResult.Text = n.ToString();
else
    MessageBox.Show("Inte ett heltal.");
```

No exception, returns `true`/`false`, puts the value in `n`. If parsing fails, `n` is `0`. This is the standard way to validate input, and it is why the `out` keyword exists (Ch 6).

---

## Fields vs locals (the distinction the labs depend on)

```csharp
public partial class Form1 : Form
{
    private int _clickCount = 0;      // FIELD: lives as long as the form
    private decimal _total = 0m;      // FIELD: survives between button clicks

    public Form1()
    {
        InitializeComponent();
    }

    private void btnAdd_Click(object sender, EventArgs e)
    {
        int amount = 10;              // LOCAL: dies at the closing brace
        _clickCount++;
        _total += amount;
        lblStatus.Text = $"{_clickCount} clicks, {_total:C}";
    }
}
```

| | Local variable | Field |
|---|---|---|
| Declared | inside a method | in the class body |
| Lifetime | until the method returns | until the object is garbage-collected |
| Default value | **none** (must assign before use) | `0` / `false` / `null` |
| Visible to | that method only | all methods of the class |
| Used for | scratch values | state that must persist |

If a value must survive from one button click to the next, it **must** be a field. That single sentence is the difference between a working calculator and one that resets every click.

Naming: this course uses `_camelCase` for private fields (the book uses `_name` in later chapters and plain `name` in early ones; either is fine on the exam — just be consistent in code).

---

## `Math` — the members worth memorising

```csharp
Math.Pow(2, 10)     // 1024      double
Math.Sqrt(16)       // 4
Math.Abs(-7)        // 7
Math.Round(3.567, 2) // 3.57
Math.Max(3, 9)      // 9
Math.Min(3, 9)      // 3
Math.PI             // 3.14159...
```

All take/return `double` (except `Max`/`Min` overloads for `int`). Assigning `Math.Sqrt` to `int` needs a cast.

---

## Traps

1. **Integer division.** `5 / 2` = `2`. Fix: `5 / 2.0` or `(double)5 / 2`. This one bug causes more wrong lab totals than any other.
2. **`%` is remainder, not percent.** `17 % 5` = `2`. Percent formatting is `ToString("P")`.
3. **`"5" + 2` = `"52"`.** Parse before you add.
4. **`Parse` throws on empty input.** Empty TextBox is the most common runtime crash in student labs. `TryParse` or `try`/`catch`.
5. **Swedish decimal comma.** `double.Parse("1.5")` fails on sv-SE. Use the value the user's culture produces, or `InvariantCulture`.
6. **`Math.Round(2.5)` = `2`** (banker's rounding). Use `MidpointRounding.AwayFromZero` for 3.
7. **`(int)3.9` = `3`** (truncate), `Convert.ToInt32(3.9)` = `4` (round). They are not interchangeable.
8. **`decimal` needs `m`.** `decimal d = 1.5;` is a compile error (double → decimal); write `1.5m`.
9. **Overflow wraps silently.** `int.MaxValue + 1` is negative. Money → `decimal`.
10. **Unassigned local** → compile error; unassigned **field** → `0`/`null`. Do not confuse the two defaults.
11. **`const` must be initialised at declaration** and cannot be assigned later. `const` is implicitly `static`.
12. **Culture in `ToString`.** `ToString("N2")` on sv-SE gives `1 234,57` (non-breaking space as group separator); the exam may show either. Read the culture stated in the question; if none, say "beroende på kultur".

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| heltal | integer | `int`, `long` |
| flyttal | floating-point number | `double` |
| decimaltal | decimal number | `decimal`, money |
| teckensträng | string | `string` |
| tecken | character | `char` |
| boolesk, sanningsvärde | boolean | `bool` |
| variabel | variable | |
| deklaration | declaration | `int x;` |
| initiering | initialisation | `int x = 0;` |
| tilldelning | assignment | `x = 5;` |
| uttryck | expression | |
| operator, operand | operator, operand | |
| prioritet, precedens | precedence | |
| heltalsdivision | integer division | truncates |
| rest, moduloräkning | remainder, modulo | `%` |
| typkonvertering | type conversion | |
| implicit, explicit | implicit, explicit | widening vs cast |
| typcast | cast | `(int)d` |
| avrunda | round | `Math.Round` |
| trunkera | truncate | cast does this |
| undantag | exception | |
| kasta, fånga | throw, catch | |
| konstant | constant | `const` |
| fält | field | class-level variable |
| omfång | scope | |
| livstid | lifetime | |
| standardvärde | default value | |
| formatering | formatting | `ToString("N2")` |


---

## Exercise — build it yourself

**Now build it.** A "Kvitto" form — three TextBoxes (`txtPrice`, `txtCount`, `txtVat`), one button, one result label.

- Parse price as `decimal`, count as `int`, VAT as `decimal` (e.g. `0.25`).
- Compute `subtotal = price * count`, `vat = subtotal * vatRate`, `total = subtotal + vat`.
- Show with `subtotal.ToString("C")`, etc.
- Then enter `abc` and empty strings and watch it die. Wrap the parsing in `try`/`catch (FormatException)` and show a Swedish message.
- Finally, make one of the values a **field** and confirm it survives a second click.

**Lab 1 is due 27 Nov at 23:59** — `labs/lab1-calculator.md`. It is exactly this exercise plus division and a clear button. Do the lab, not more exercises.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Exam check

1. Vad skrivs ut?

```csharp
int a = 7, b = 2;
Console.WriteLine(a / b);
Console.WriteLine(a / (double)b);
Console.WriteLine(a % b);
```

2. Vad är `lbl.Text` efter dessa rader?

```csharp
int x = 10;
string s = "x = " + x + 1;
lbl.Text = s;
```

3. Vilken typ ska användas för ett pris i kronor, och varför?
   a) `int`  b) `double`  c) `decimal`  d) `string`

4. Vad händer när `int.Parse("")` körs, och vilket undantag fångas?

5. Vad returnerar `Math.Round(2.5)` och varför? Hur får man 3?

6. Sant/falskt: en lokal variabel som deklareras utan värde får `0`. En fältvariabel får `0`.

7. Vilket värde har `i` efter `int i = (int)3.99;`? Och efter `Convert.ToInt32(3.99)`?

---

### Key

1. `3`, `3.5`, `1`. Integer division truncates; one `double` operand switches to floating point.
2. `"x = 101"` — left to right: `"x = " + 10` is `"x = 10"`, then `+ 1` concatenates `"1"`.
3. **c.** `decimal` is exact base-10; `double` produces `0.30000000000000004`-style errors; `int` cannot hold öre.
4. `FormatException` (empty string is not a valid integer). Caught with `catch (FormatException)`.
5. `2`, because `Math.Round` uses banker's rounding (to even). `Math.Round(2.5, MidpointRounding.AwayFromZero)` gives `3`.
6. **Half false.** The *local* has no default and cannot be read before assignment (compile error); the *field* gets `0`.
7. `3` and `4`. Cast truncates; `Convert.ToInt32` rounds.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 3.1 Reading input with TextBox | 115–117 | **Read.** `Text` is always a string. |
| 3.2 A first look at variables | 118–128 | **Read.** Declaration, assignment, scope. |
| 3.3 Numeric data types | 129–133 | **Read.** `int`, `double`, `decimal`; ranges. |
| 3.4 Performing calculations | 134–139 | **Read twice.** Integer division and `%` decide exam marks. |
| 3.5 Input/output of numeric values | 140–146 | **Read.** `int.Parse`, `double.Parse`, `decimal.Parse`. |
| 3.6 Formatting with `ToString` | 147–153 | **Read.** `"N2"`, `"C"`, `"P"`, `"F2"`. |
| 3.7 Simple exception handling | 154–158 | **Read.** `try`/`catch`, `FormatException`. |
| 3.8 Named constants | 163 | **Read.** 1 page, `const`. |
| 3.9 Declaring variables as fields | 164–171 | **Read.** Field vs local; default values. |
| 3.10 The `Math` class | 172–173 | **Read.** `Pow`, `Sqrt`, `Round`, `PI`. |
| 3.11 More GUI details | 174–182 | **Skim.** Tab order, focus, Accept/Cancel buttons. |
| 3.12 Debugger for logic errors | 183–188 | **Skim.** Breakpoints; you will live in the debugger later. |

Next: `docs/05` — Ch 4, decisions. Everything from here on assumes you can parse and format.
