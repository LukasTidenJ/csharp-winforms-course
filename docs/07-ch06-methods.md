# 07 — Ch 6: Methods

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Refactor your calculator into six methods, then step through one call with F11.
> **Optional book:** Ch 6 (pp. 339–389), all sections.
> **Time:** 2.5–3 h.
> **You are done when:** you can write a method that returns a value, one that modifies the caller's variable via `ref`/`out`, and explain why changing a value parameter changes nothing outside.

---

## Chapter summary — read this first

This chapter gives names to blocks of code so you can reuse them. If you remember one thing: **arguments are passed by value by default — the method gets a copy.**

- **`void`** means “returns nothing”; otherwise the method returns a value of the declared type.
- **Parameters** receive arguments; the names inside the method are local to it.
- **By value:** changing an `int` parameter does not change the caller's variable.
- **`ref`** lets the method change the caller's variable; it must already be initialized.
- **`out`** also lets the method assign the caller's variable; the method must assign it before returning.
- **Scope:** a local dies at the end of its block; two methods can reuse the same local name.
- **Debugger:** F9 breakpoint, F10 step over, F11 step into, Shift+F11 step out.

Read the sections, then refactor your calculator in the exercise at the end.

---

## Anatomy

```csharp
private decimal CalculateTotal(decimal price, int quantity)
//      ↑       ↑                ↑              ↑
//  access   return type      name         parameters (type + name)
{
    decimal total = price * quantity;   // local to this method
    return total;                       // sends the value back to the caller
}
```

Call it:

```csharp
decimal sum = CalculateTotal(19.90m, 3);   // arguments: 19.90m, 3
lblTotal.Text = sum.ToString("C");
```

- **Parameter** = the variable in the definition. **Argument** = the value at the call site. Exam asks the difference by name.
- The **return type** is `void` if nothing comes back, otherwise a type (`int`, `string`, `decimal`, `bool`).
- A `void` method may use `return;` to exit early, but cannot `return value;`.
- A non-void method **must** return a value on every path. The compiler enforces it (`CS0161: not all code paths return a value`).
- `return` ends the method immediately — code after it in the same block is unreachable (`CS0162` warning).

---

## `void` vs value-returning

```csharp
// void: does something to the UI / state
private void ShowGreeting(string name)
{
    lblGreeting.Text = "Hej " + name;
}

// value-returning: computes and hands back; does NOT touch the UI
private decimal CalculateVat(decimal net)
{
    return net * 0.25m;
}

// call sites
ShowGreeting(txtName.Text);
decimal vat = CalculateVat(100m);
```

Design rule for this course: **a method that computes should return; a method that displays should be `void`.** Mixing both makes testing and reuse impossible. `CalculateVat` that writes to a label cannot be used in a file export.

---

## By value (the default)

```csharp
private void AddOne(int number)
{
    number = number + 1;        // changes the COPY
}

int x = 10;
AddOne(x);
// x is still 10
```

For the types you know so far — `int`, `double`, `decimal`, `bool`, `char` — the method gets a copy, as shown above. **Arrays, `List<T>`, and objects are reference types**, and they behave differently when passed to a method. You have not met them yet; `docs/08` explains arrays and lists, including the exact `Fill(int[] data)` example and why it can change the caller's contents. Do not skip ahead: finish this chapter with value types and `ref`/`out` first.

---

## `ref` and `out`

```csharp
// ref: caller passes an initialised variable; method may read AND write it
private void Swap(ref int a, ref int b)
{
    int temp = a;
    a = b;
    b = temp;
}

int x = 1, y = 2;
Swap(ref x, ref y);        // both the definition and the call need `ref`
// x == 2, y == 1

// out: method MUST assign before returning; caller need not initialise
private bool TryDivide(decimal a, decimal b, out decimal result)
{
    if (b == 0)
    {
        result = 0;        // must assign even on failure
        return false;
    }
    result = a / b;
    return true;
}

if (TryDivide(10, 4, out decimal q))
    lbl.Text = q.ToString("N2");
```

| | `ref` | `out` |
|---|---|---|
| Caller initialises first? | **Yes** | No |
| Method must assign? | No (may read) | **Yes, on every path** |
| Both call and definition need keyword? | Yes | Yes |
| Purpose | modify existing value | return an extra value / `TryParse` pattern |

`int.TryParse(text, out n)` is the canonical `out` method: the `bool` is the success flag, `out` carries the parsed number.

**Do not overuse `ref`.** If a method needs to return two things, prefer a tuple (`docs/10`) or a small class (`docs/11`). `ref` is for swap-style in-place changes.

---

## Scope and lifetime

```csharp
private void btnA_Click(object sender, EventArgs e)
{
    int local = 5;          // exists only inside this method
}

private void btnB_Click(object sender, EventArgs e)
{
    // `local` is not visible here
}
```

- **Local** variables: from declaration to the end of the enclosing block (`{ }`). Two methods may each have a `count` with no conflict.
- **Parameters** are locals too.
- **Fields** are visible to every method of the class — that is how state survives between calls (`docs/04`).
- A local may **shadow** a field of the same name; inside the method the local wins. Avoid it: `this._total` vs `_total` confusion is a real bug source. (`docs/12` uses `this._total` when a parameter and field share a name.)
- Blocks inside a method also scope: a variable declared inside a `for` body is gone after the loop.

**Call stack, one line:** each call pushes a frame with its parameters and locals; `return` pops it. Deep recursion → `StackOverflowException` (not catchable). Recursion is Appendix K material, not this course.

---

## Debugging methods

| Key | Command | Use |
|---|---|---|
| F9 | toggle breakpoint | stop on a line |
| F5 | continue | run to next breakpoint |
| F10 | Step Over | execute the line, **do not enter** called methods |
| F11 | Step Into | enter the method being called |
| Shift+F11 | Step Out | finish the current method, return to caller |
| F5 while stopped | continue | |

Set a breakpoint in the caller, press F11 on the call, and watch the parameter values — this is how you find "why is the total zero?" in 30 seconds instead of 30 minutes. Hover a variable to see its value; drag it into Watch.

---

## Traps

1. **Changing a value parameter does nothing outside.** `AddOne(x)` cannot change `x`.
2. **`ref`/`out` forgotten at the call site** → `CS1620`/`CS1503`. The keyword is required in both places.
3. **`out` not assigned on every path** → `CS0177`. Assign `result = 0` before the early `return false`.
4. **Non-void method with a path that returns nothing** → `CS0161`.
5. **`return` in a `void` method with a value** → `CS0127`.
6. **Method name collision with a control/event** — you cannot have two methods with the same name and same parameter list in one class (`CS0111`). Overloading needs *different* parameter lists (`docs/11`).
7. **Calling an instance method from `static`** — `docs/11`. Until then, everything is instance.
8. **Confusing `Console.WriteLine`/`MessageBox.Show` with returning a value.** Printing is not returning.
9. **A method that both computes and writes to a label** — untestable, unreusable. Split it.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| metod | method | |
| anrop, anropa | call | |
| argument | argument | value at the call |
| parameter | parameter | variable in the definition |
| returvärde | return value | |
| returtyp | return type | `void` = none |
| void | void | returns nothing |
| värdetyp | value type | copied |
| referenstyp | reference type | reference copied |
| skicka som parameter | pass as parameter | |
| by value / by reference | by value / by reference | `ref`, `out` |
| omfång | scope | |
| lokal variabel | local variable | |
| anropsstack | call stack | |
| stega in / över / ut | step into / over / out | F11 / F10 / Shift+F11 |
| brytpunkt | breakpoint | |
| överlagring | overloading | same name, different parameters |


---

## Exercise — build it yourself

**Now build it.** Refactor Lab 1's calculator into methods.

```csharp
private decimal ParseDecimal(string text)      // wraps TryParse, returns 0 on failure?
private decimal Add(decimal a, decimal b)
private decimal Subtract(decimal a, decimal b)
private decimal Multiply(decimal a, decimal b)
private bool TryDivide(decimal a, decimal b, out decimal result)   // false on b == 0
private void ShowResult(decimal value)         // the only method that touches the label
```

Then: `btnCalc_Click` becomes 6 lines — parse, switch on operator, call, show. If your handler is still 40 lines, you have not finished the exercise.

**Lab 3 (text editor) and Lab 4 (store) both require this refactor**, and the lab rubric rewards it: "metoder med tydligt ansvar" is a grading line.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

This solution matches Lab 1's control names. If your form uses other names, rename the identifiers — the structure is the same.

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| TextBox | `txtTal1` | first number |
| TextBox | `txtTal2` | second number |
| RadioButton | `radPlus` | `+`, `Checked = true` |
| RadioButton | `radMinus` | `−` |
| RadioButton | `radGånger` | `×` |
| RadioButton | `radDelat` | `÷` |
| GroupBox | `grpOperator` | contains the four radios |
| Button | `btnBeräkna` | `Text = "Beräkna"` |
| Button | `btnRensa` | `Text = "Rensa"` |
| Button | `btnStäng` | `Text = "Stäng"` |
| Label | `lblResultat` | empty |

### `Form1.cs`

```csharp
using System;
using System.Windows.Forms;

namespace Lab1Calculator
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnBeräkna_Click(object sender, EventArgs e)
        {
            // Four lines: read input, choose operation, calculate, show.
            if (!TryReadInput(out decimal a, out decimal b))
                return;

            if (!TryCalculate(a, b, out decimal result))
                return;

            ShowResult(result);
        }

        private bool TryReadInput(out decimal a, out decimal b)
        {
            // Read both numbers before doing any math. If either is bad,
            // put the cursor in the offending box and stop.
            if (!TryReadDecimal(txtTal1.Text, out a))
            {
                ShowError("Tal 1 måste vara ett giltigt tal.", txtTal1);
                b = 0m;
                return false;
            }

            if (!TryReadDecimal(txtTal2.Text, out b))
            {
                ShowError("Tal 2 måste vara ett giltigt tal.", txtTal2);
                return false;
            }

            return true;
        }

        private bool TryReadDecimal(string text, out decimal value)
        {
            // One place that knows how a TextBox becomes a decimal.
            // TryParse uses the current culture, so "1,5" works on sv-SE.
            return decimal.TryParse(text, out value);
        }

        private decimal ParseDecimal(string text)
        {
            // The exercise also asks for this signature, but returning 0 on
            // failure is dangerous: 0 is a valid number and looks like success.
            // It is kept here for comparison; the handler uses TryReadDecimal.
            return decimal.TryParse(text, out decimal value) ? value : 0m;
        }

        private decimal Add(decimal a, decimal b)
        {
            return a + b;
        }

        private decimal Subtract(decimal a, decimal b)
        {
            return a - b;
        }

        private decimal Multiply(decimal a, decimal b)
        {
            return a * b;
        }

        private bool TryDivide(decimal a, decimal b, out decimal result)
        {
            // Division has a condition that the other operations do not.
            // A bool result lets the caller decide what to tell the user.
            if (b == 0m)
            {
                result = 0m;
                return false;
            }

            result = a / b;
            return true;
        }

        private bool TryCalculate(decimal a, decimal b, out decimal result)
        {
            // This is the "switch on operator" step. Only one branch runs.
            if (radPlus.Checked)
            {
                result = Add(a, b);
                return true;
            }

            if (radMinus.Checked)
            {
                result = Subtract(a, b);
                return true;
            }

            if (radGånger.Checked)
            {
                result = Multiply(a, b);
                return true;
            }

            if (radDelat.Checked)
            {
                // Division can fail, so it returns false and the caller stops.
                return TryDivide(a, b, out result);
            }

            // The designer sets radPlus by default, so this should be
            // unreachable. It is a safe fallback, not the normal path.
            result = 0m;
            MessageBox.Show("Välj ett räknesätt.");
            return false;
        }

        private void ShowResult(decimal value)
        {
            // The label is formatted in exactly one place.
            // "N2" gives two decimals with thousands separators.
            lblResultat.Text = value.ToString("N2");
        }

        private void ShowError(string message, TextBox box)
        {
            MessageBox.Show(message);
            box.Focus();
            box.SelectAll();
        }

        private void btnRensa_Click(object sender, EventArgs e)
        {
            txtTal1.Clear();
            txtTal2.Clear();
            lblResultat.Text = "";
            radPlus.Checked = true;
            txtTal1.Focus();
        }

        private void btnStäng_Click(object sender, EventArgs e)
        {
            this.Close();
        }
    }
}
```

### Why it is written this way

- The handler is short because each method has **one job**. That is what “metoder med tydligt ansvar” means in the lab rubric.
- `TryReadDecimal` keeps `TryParse` in one place. If you later decide to accept both comma and dot, you change one method instead of every handler.
- `TryDivide` returns `bool` because division by zero is a **rule of the operation**, not an exception the user should see as a crash.
- `TryCalculate` selects the operation and returns `false` for both “divide by zero” and “no operator selected”. The handler only needs to know “did it work?”.
- `ShowResult` is the only method that formats `lblResultat`. If the lab asks for `N2` instead of `C`, you change one line.
- `ParseDecimal` is deliberately **not** used. A method that returns `0` on failure cannot tell “the user typed 0” from “the user typed abc”. The exercise asks you to notice this design problem.
- `_` is not needed here; no field state is kept. After `Rensa`, the form is back to its starting values.

### A 6-line variant

If your teacher insists on the literal six-line handler, this also satisfies the exercise:

```csharp
private void btnBeräkna_Click(object sender, EventArgs e)
{
    if (!TryReadInput(out decimal a, out decimal b)) return;
    if (!TryCalculate(a, b, out decimal result)) return;
    ShowResult(result);
}
```

The braces and blank lines add physical lines, but the logic is the same three steps.

---

## Exam check

1. Vad skrivs ut?

```csharp
private void Change(int n) { n = 99; }

int x = 1;
Change(x);
Console.WriteLine(x);
```

2. Vad skrivs ut?

```csharp
private void Change(ref int n) { n = 99; }

int x = 1;
Change(ref x);
Console.WriteLine(x);
```

3. Vilken metodsignatur är korrekt för en metod som returnerar ett heltal och tar två `int`-parametrar?
   a) `private void Add(int a, int b)`  b) `private int Add(int a, int b)`  c) `private Add(int a, int b): int`  d) `private int Add(a, b)`

4. Vad måste en `out`-parameter göra innan metoden returnerar?
   a) ingenting  b) vara initialiserad av anroparen  c) tilldelas ett värde i metoden  d) vara `static`

5. Vilken är skillnaden mellan en parameter och ett argument?

6. Ett metoden `CalculateVat` skriver resultatet direkt till `lblVat.Text` i stället för att returnera det. Nämn två problem.

7. Vad gör F10 respektive F11 i debuggern?

---

### Key

1. `1` — value parameter, copy changed.
2. `99` — `ref` aliases the caller's variable.
3. **b.**
4. **c.** The compiler enforces assignment on every path.
5. Parameter = the variable declared in the method definition; argument = the actual value/expression supplied at the call.
6. It cannot be reused (file export, another form), cannot be unit-tested without a UI, and mixes calculation with presentation. Return the value and let the caller display it.
7. F10 = execute the line without entering called methods; F11 = step into the called method.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 6.1 Introduction to methods | 339–340 | **Read.** Why: one job, one name, called from many places. |
| 6.2 `void` methods | 341–347 | **Read.** Definition vs call; parameter vs argument. |
| 6.3 Passing arguments to methods (by value) | 348–358 | **Read.** The copy. |
| 6.4 Passing arguments by reference (`ref`) | 359–365 | **Read.** The alias. |
| 6.5 Value-returning methods | 366–378 | **Read twice.** `return`, return type, using the result. |
| 6.6 Debugging | 379–389 | **Skim.** Step Into (F11), Step Over (F10), Step Out (Shift+F11). |

Next: `docs/08` — Ch 7, arrays and `List<T>`. The chapter where "reference type" stops being a phrase and becomes a bug you can see.
