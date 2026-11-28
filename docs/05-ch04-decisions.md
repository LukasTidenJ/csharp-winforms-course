# 05 — Ch 4: Decisions

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Build Prisberäknare; remove the `GroupBox` to see the radios regroup, then put it back.
> **Optional book:** Ch 4 (pp. 199–269), all sections.
> **Time:** 3 h.
> **You are done when:** you can hand-evaluate a nested `if` with `&&`/`||`, explain why `TryParse` exists, and say which control holds "one of many" vs "any number".

---

## Chapter summary — read this first

This chapter makes the program choose. If you remember one thing: **`if`/`else` chooses between blocks; `switch` chooses between constant cases.**

- **`bool`** holds `true` or `false`; comparisons produce a `bool`.
- **`&&` and `||`** combine conditions; they short-circuit, so the left side can protect the right side.
- **Strings** compare with `==` (content) and `CompareTo`/`ToUpper` when case matters.
- **Validate input** with `TryParse` before doing arithmetic; never trust `TextBox.Text`.
- **Radio buttons** are mutually exclusive inside one container (`GroupBox`); **check boxes** are independent.
- **`switch`** works on constant cases and needs `break`; `case x > 10:` is not valid in the book's style.
- **`ListBox`** uses `SelectedIndex`; `-1` means nothing is selected.
- **`MessageBox.Show`** can return a `DialogResult` (`Yes`/`No`/`Cancel`).

Read the sections, then build the Prisberäknare exercise at the end.

---

## The shapes

```csharp
// 1. if — do something, or not
if (temperature < 0)
    lblStatus.Text = "Frost";

// 2. if/else — exactly one branch runs
if (score >= 50)
    lblResult.Text = "Godkänd";
else
    lblResult.Text = "Underkänd";

// 3. if/else if chain — first true branch wins, rest are skipped
if (score >= 90)      grade = 'A';
else if (score >= 80) grade = 'B';
else if (score >= 70) grade = 'C';
else if (score >= 60) grade = 'D';
else                  grade = 'F';

// 4. nested — a decision inside a decision
if (age >= 18)
{
    if (hasLicense)
        lbl.Text = "Får köra";
    else
        lbl.Text = "Får inte köra";
}
else
{
    lbl.Text = "För ung";
}
```

Braces `{ }` are optional for a single statement, **required** for several. Always use them: the "dangling else" and the "added a second line that silently isn't in the if" bugs both disappear.

**Order matters in a chain.** `if (score >= 90) … else if (score >= 80) …` works because the first match exits the chain. Writing `if (score >= 80)` first would give every 95 a B.

---

## Operators

| Operator | Meaning | Example true when |
|---|---|---|
| `>` `<` `>=` `<=` | numeric/char ordering | `x > 5` |
| `==` | equal | `x == 5` |
| `!=` | not equal | `x != 5` |
| `&&` | AND — both | `age >= 18 && hasLicense` |
| `\|\|` | OR — at least one | `day == "lör" \|\| day == "sön"` |
| `!` | NOT | `!isValid` |

Truth table for `&&` / `||`:

```
  A     B     A && B    A || B
false false   false     false
false true    false     true
true  false   false     true
true  true    true      true
```

**Short-circuit evaluation:** `A && B` does not evaluate `B` if `A` is false; `A || B` does not evaluate `B` if `A` is true. This is not trivia — it is a safety feature:

```csharp
if (name != null && name.Length > 0)   // safe: Length is not touched when name is null
if (count != 0 && total / count > 10)  // safe: no division by zero
```

Swap the order and you get `NullReferenceException` / `DivideByZeroException`. The exam asks "varför är ordningen viktig?" — answer: short-circuit.

**Precedence:** `!` → `* / %` → `+ -` → `< <= > >=` → `== !=` → `&&` → `||`. So `!a && b || c` = `((!a) && b) || c`. Parenthesise when a human will read it.

`&` and `|` also exist (non-short-circuit bitwise/logical). In conditions, use `&&`/`||`; exam may show `&` and ask the difference — no short-circuit.

---

## The conditional operator `?:` — one-line if/else

When both branches only **produce a value**, `?:` is shorter than an `if`:

```csharp
string category = age >= 18 ? "vuxen" : "barn";
decimal price    = isMember ? 80m : 100m;
lbl.Text         = count == 1 ? "1 rad" : $"{count} rader";
```

Read `condition ? whenTrue : whenFalse`. It is an **expression**: it produces a value, so it can sit on the right side of an assignment or inside interpolation. It cannot contain statements or `return` a block; if you need side effects, use `if`/`else`.

- The two branches must produce compatible types (`80m` and `100m` are both `decimal`).
- Nested `?:` is legal but unreadable; use `if`/`else if` instead.
- Precedence is low: `condition ? x : y + 1` means `condition ? x : (y + 1)`. Parenthesise when mixing.

This operator appears in property validation in `docs/11` and in lambdas in `docs/15`; learn the shape now.

---

## Comparing strings

```csharp
if (answer == "ja")                    // case-SENSITIVE content comparison
if (answer.ToUpper() == "JA")          // normalise first
if (answer.Equals("ja", StringComparison.OrdinalIgnoreCase))  // best
if (name.CompareTo("M") < 0)           // alphabetical: negative = before
```

- In C#, `==` on `string` compares **content**, not references. (In Java it compares references — do not carry that habit over.) The exam loves this.
- `==` is case-sensitive and culture-sensitive-ish; `ToUpper()`/`ToLower()` **return a new string** (strings are immutable, Ch 8) — `answer.ToUpper();` alone does nothing. You must assign or compare the result.
- `Equals(other, StringComparison.OrdinalIgnoreCase)` compares case-insensitively without allocating a new string. `StringComparison` is an enum; `OrdinalIgnoreCase` is the safe choice for Swedish text and passwords. It is the preferred alternative to `ToUpper() == ...`.
- `CompareTo`: `< 0` this comes before, `0` equal, `> 0` after. Uppercase/lowercase ordering surprises; normalise first.
- `string.Empty` and `""` are the same content. `string.IsNullOrEmpty(s)` checks both null and empty — useful for validation.

---

## `TryParse` — the input-validation workhorse

```csharp
int age;
if (int.TryParse(txtAge.Text, out age))
{
    if (age >= 0 && age <= 120)
        lbl.Text = "OK";
    else
        lbl.Text = "Orimlig ålder";
}
else
{
    lbl.Text = "Ange ett heltal";
}
```

- Returns `true` if the text was a valid number, `false` otherwise. **Never throws** for bad text.
- `out` parameter: the method writes the parsed value into your variable. On failure it writes `0`.
- Since C# 7 you may declare inline: `if (int.TryParse(txtAge.Text, out int age))`. Your project is C# 10 or newer, so this works — the book mostly uses the older two-line style; both are correct.
- `double.TryParse`, `decimal.TryParse` follow the same pattern.

**Rule for labs:** every number that comes from a TextBox goes through `TryParse` (or a `try`/`catch` with a specific message). No exceptions.

**`return;` — leave the handler now.** Inside a button-click handler, `return;` ends the method immediately; nothing after it runs. You will see this in validation code:

```csharp
if (!int.TryParse(txtAge.Text, out int age))
{
    lblError.Text = "Ange ett heltal.";
    return;                     // stop here; do not use the invalid age
}
// only valid ages reach this line
lblError.Text = "";
```

`return;` belongs to methods (`docs/07` explains them fully). For now read it as “give up on this click and wait for the next one”.

---

## Radio buttons, check boxes, groups

| Control | Question it answers | Key property | Selection |
|---|---|---|---|
| `RadioButton` | pick **one** of a set | `Checked` (bool) | mutually exclusive **within the same container** |
| `CheckBox` | pick **any number** | `Checked` (bool), `CheckState` (3-state if `ThreeState`) | independent |
| `GroupBox` / `Panel` | groups radio buttons | — | radio buttons in different containers are different groups |

```csharp
if (radSmall.Checked)      price = 50;
else if (radMedium.Checked) price = 80;
else if (radLarge.Checked)  price = 120;

if (chkCheese.Checked)  price += 10;
if (chkBacon.Checked)   price += 15;
```

Two radio buttons directly on the form are one group even if they look unrelated — put each logical set in its own `GroupBox`. This is a favourite exam trap ("varför kan man välja båda?" → same container).

**Designer steps for a radio group** (the part beginners get wrong):

1. Drag a **GroupBox** onto the form **first**. Set its `Text` to e.g. `Storlek`.
2. Drag each `RadioButton` **inside** the GroupBox. Watch for the GroupBox border to highlight before you drop — dropping on top of the form puts the radio outside the group.
3. Click the GroupBox border and move it: all radios must move with it. If one stays behind, it is not inside; drag it in.
4. Set each radio's `(Name)` (`radSmall`, `radMedium`, `radLarge`) and `Text` (`Liten`, `Mellan`, `Stor`).
5. Set `Checked = true` on the default radio (`radSmall`) in Properties. Without it, no radio is selected at start (`SelectedIndex`-style `-1` for radios is “none”).

### Three controls the labs use

| Control | Use | Key members | Watch out |
|---|---|---|---|
| `NumericUpDown` | number with up/down arrows, bounded | `Minimum`, `Maximum`, `Value` (**decimal**), `Increment`, `DecimalPlaces` | `Value` is `decimal`; cast: `(int)numQuantity.Value` |
| `DateTimePicker` | pick a date | `Value` (`DateTime`), `Format` (`Short`/`Long`/`Custom`), `ShowCheckBox` | `.Value.Date` drops the time part |
| `StatusStrip` | bottom status bar | add `ToolStripStatusLabel`, set its `Text` | it is not a `Label`; the item is `toolStripStatusLabel1.Text` |

```csharp
// NumericUpDown: quantity 1–99, default 1
numQuantity.Minimum = 1;
numQuantity.Maximum = 99;
numQuantity.Value = 1;
int quantity = (int)numQuantity.Value;

// DateTimePicker: best-before date
DateTime bestBefore = dtpBestBefore.Value.Date;

// StatusStrip: one label added in the designer
statusLabel.Text = $"{products.Count} produkter";
```

**Tab order.** The user should be able to press Tab through the form in reading order. By default it follows the order controls were created, which is rarely what you want. In the designer: **View → Tab Order**, then click the controls in the order you want (1, 2, 3…), then press Esc. `TabIndex` is the number; lower comes first. Include the TextBoxes and the main button, skip decorative labels or set their `TabStop = false`.

`CheckState.Indeterminate` only exists when `ThreeState = true`; `Checked` is `true` for both `Checked` and `Indeterminate` in that mode — read `CheckState` if it matters.

---

## `switch`

```csharp
switch (choice)
{
    case 1:
        lbl.Text = "Kaffe";
        break;
    case 2:
        lbl.Text = "Te";
        break;
    case 3:
    case 4:                     // fall-through of EMPTY cases is allowed
        lbl.Text = "Juice";
        break;
    default:
        lbl.Text = "Ogiltigt val";
        break;
}
```

- Works on `int`, `char`, `string`, `bool` and later `enum` (`docs/10`). **Not** on `double`, `decimal`, or ranges.
- Every non-empty case must end with `break`, `return`, `throw`, or `goto case`. C# forbids implicit fall-through (unlike C/Java) — a missing `break` is a compile error, not a silent bug.
- `default` runs when nothing matched; optional but always write it.
- Modern C# has switch *expressions* (`x switch { … }`) — not in this book, not in your exam.

`switch` is a readability choice. If the branches test different *variables* or ranges, use `if`/`else if`.

---

## `ListBox`

```csharp
lstNames.Items.Add("Anna");          // append
lstNames.Items.Add(txtName.Text);
lstNames.Items.Remove("Anna");       // by value
lstNames.Items.Clear();
int n = lstNames.Items.Count;

if (lstNames.SelectedIndex != -1)    // -1 = nothing selected
{
    string picked = lstNames.SelectedItem.ToString();
    lbl.Text = picked;
}
```

- `SelectedIndex` is `−1` when nothing is selected; `SelectedItem` is then `null`. **Always check before using** — this is the ListBox version of the null trap.
- `SelectionMode = MultiExtended` allows several; then `SelectedItems` (a collection) instead of `SelectedItem`.
- `Items` holds `object`s; `ToString()` on the item gives its text.
- **Prepend:** `lstNames.Items.Insert(0, text);` puts the new item at the top instead of the bottom.

### `ComboBox` — a drop-down ListBox

A `ComboBox` is the same idea as a `ListBox`, but only one item is visible until the user clicks the arrow. It is the right control for a small fixed choice (size, category, month).

```csharp
cboSize.Items.Add("Liten");
cboSize.Items.Add("Mellan");
cboSize.Items.Add("Stor");
cboSize.SelectedIndex = 0;                 // select the first item
cboSize.DropDownStyle = ComboBoxStyle.DropDownList;  // read-only; user cannot type

string chosen = cboSize.SelectedItem.ToString();     // safe only if SelectedIndex != -1
```

| Member | Meaning |
|---|---|
| `Items.Add` | add a choice |
| `SelectedIndex` | 0-based position; `−1` = nothing selected |
| `SelectedItem` | the selected object; cast/`ToString()` it |
| `Text` | the text shown; with `DropDownList` it equals the selected item |
| `DropDownStyle` | `DropDownList` = pick only; `DropDown` = user may type |

Designer steps: drag a `ComboBox` from Toolbox, set `(Name)` to `cboSize`, then either add items in the `Items` property (click `…`) or add them in `Form1_Load` as above. In `docs/06` the Load example uses exactly this pattern.

---

## MessageBox with a choice

```csharp
DialogResult answer = MessageBox.Show(
    "Vill du avsluta?", "Bekräfta",
    MessageBoxButtons.YesNo, MessageBoxIcon.Question);

if (answer == DialogResult.Yes)
    this.Close();
```

Three-way choices use `MessageBoxButtons.YesNoCancel`; the third answer is `DialogResult.Cancel`:

```csharp
DialogResult answer = MessageBox.Show(
    "Spara ändringar?", "Bekräfta",
    MessageBoxButtons.YesNoCancel, MessageBoxIcon.Warning);

if (answer == DialogResult.Yes)
{
    // call your save method here; then continue
}
else if (answer == DialogResult.Cancel)
    return;                 // abort the operation
// No → continue without saving
```

`MessageBox.Show` **returns** a `DialogResult` — it is a value-returning method (`docs/07`). Ignoring the return value is legal but pointless unless you only inform.

---

## Traps

1. **`=` vs `==`.** `if (x = 5)` does not compile for `int` (assignment is not a bool), but for `bool` it does: `if (flag = true)` compiles and always runs. Read every condition twice.
2. **`&&` vs `&`.** `&` evaluates both sides; `&&` short-circuits. In `if (s != null & s.Length > 0)` the second side runs even when `s` is null → crash.
3. **String `==` compares content.** "It compares references" is false in C#.
4. **`ToUpper()` without assignment.** Strings are immutable; the call returns a new string.
5. **Comparing `double` with `==`.** `0.1 + 0.2 == 0.3` is `false`. Compare `Math.Abs(a - b) < 0.0001`, or use `decimal` for money.
6. **Both radio buttons `Checked`.** Same container = one group; the designer lets you check both at design time, the runtime enforces one. Split with `GroupBox`.
7. **`SelectedIndex` used without checking `−1`.** Runtime `ArgumentOutOfRangeException` or `NullReferenceException`.
8. **`case` labels are not conditions.** `case x > 10:` does not compile. C# 9+ has a relational-pattern form (`case > 10:`), but the book does not use it; use `if` for ranges and computed conditions when following the book.
9. **Missing `break`.** Compile error `CS0163` ("Control cannot fall through from one case label to another").
10. **`else if` written as separate `if`s.** Separate `if`s all run; a chain stops at the first match. If the branches are mutually exclusive, chain them.
11. **Culture in `TryParse`.** Same comma/dot issue as `Parse` — a Swedish user typing `1,5` is fine on sv-SE, a `1.5` is not.
12. **`TryParse` and negatives/whitespace.** `int.TryParse(" 42 ")` succeeds (whitespace trimmed); `"4 2"` fails.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| villkor | condition | |
| villkorssats | conditional statement | `if` |
| jämförelseoperator | comparison operator | `>`, `==`, ... |
| logisk operator | logical operator | `&&`, `\|\|`, `!` |
| kortslutning | short-circuit | `&&`/`\|\|` |
| nästlad | nested | |
| flagga | flag | `bool` variable |
| validering | validation | |
| ogiltig inmatning | invalid input | |
| kryssruta | check box | any number |
| radioknapp | radio button | exactly one |
| gruppruta | group box | radio container |
| listruta | list box | |
| markerad | checked / selected | |
| val, alternativ | choice, option | |
| standardval | default choice | |
| fall | case | `switch` |
| bryta, avbryta | break | |
| jämföra | compare | |


---

## Exercise — build it yourself

**Now build it.** A "Prisberäknare" with `radSmall`/`radMedium`/`radLarge` in a `GroupBox`, `chkStudent`, `txtAge`, `btnCalc`, `lblPrice`.

- Base price from radio (50/80/120).
- Student discount 10 % if `chkStudent.Checked` (use `decimal`, `0.9m`).
- If age `< 18` add a note "ungdomspris" (nested if).
- Validate age with `TryParse`; show a Swedish error and `return;` early (the box above shows the pattern).
- Format with `ToString("C")`.
- Then remove the `GroupBox`, run, and observe that all three radios now form one group — put it back.

That exercise is 70 % of **Lab 1** (`labs/lab1-calculator.md`) minus arithmetic/parsing from `docs/04`. Do it after `docs/04`, then build Lab 1.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| RadioButton | `radSmall` | `Text = "Liten (50 kr)"`, `Checked = true` |
| RadioButton | `radMedium` | `Text = "Mellan (80 kr)"` |
| RadioButton | `radLarge` | `Text = "Stor (120 kr)"` |
| GroupBox | `grpSize` | contains the three radios |
| CheckBox | `chkStudent` | `Text = "Student"` |
| TextBox | `txtAge` | age in whole years |
| Button | `btnCalc` | `Text = "Beräkna"` |
| Label | `lblPrice` | empty |

Put all three radio buttons **inside** the GroupBox. That is what makes them one group: one can be checked at a time.

### `Form1.cs`

```csharp
using System;
using System.Windows.Forms;

namespace Prisberäknare
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnCalc_Click(object sender, EventArgs e)
        {
            // Age is optional information here, but if it is present it must be a number.
            // TryParse returns false instead of throwing, so no try/catch is needed.
            if (!int.TryParse(txtAge.Text, out int age))
            {
                MessageBox.Show("Ange åldern som ett heltal.");
                return;                 // stop before changing lblPrice
            }

            // Pick the base price from the checked radio.
            // The else branch is a safe fallback if the designer default was changed.
            decimal price;
            if (radSmall.Checked)
                price = 50m;
            else if (radMedium.Checked)
                price = 80m;
            else
                price = 120m;

            // 10 % student discount = pay 90 % of the price.
            // 0.9m is a decimal literal, so the whole calculation stays in decimal.
            if (chkStudent.Checked)
                price *= 0.9m;

            // A nested decision: age under 18 adds information, it does not change the price.
            string note = "";
            if (age < 18)
                note = " (ungdomspris)";

            lblPrice.Text = price.ToString("C") + note;
        }
    }
}
```

### Why it is written this way

- `int.TryParse` is the right tool for a TextBox value that may be empty. It gives a `bool` result and an `out` value in one call, with no exception.
- `return;` after the error is an **early exit**. It keeps the happy path unindented and guarantees that a bad age never produces a price.
- `50m`, `80m`, `120m`, and `0.9m` are `decimal` literals. Without `m`, `0.9` is a `double`, and `price *= 0.9` would not compile without a cast.
- The radio choice is read with `if`/`else if` rather than `switch`, because only one can be true and the checks are simple.
- The GroupBox is a **container**. Without it, all three radios would be in the form's container and still form one group; the exercise asks you to remove it and observe that the visual grouping changes, then put it back.
- The note is appended after formatting the price, so the currency formatting applies only to the number.

---

## Exam check

1. Vad skrivs ut?

```csharp
int x = 5;
if (x > 3 && x < 10 || x == 0)
    Console.WriteLine("A");
else
    Console.WriteLine("B");
```

2. Vad skrivs ut, och varför?

```csharp
bool flag = false;
if (flag = true)
    Console.WriteLine("ja");
else
    Console.WriteLine("nej");
```

3. Vilket undantag undviks med `int.TryParse` jämfört med `int.Parse`?
   a) `NullReferenceException`  b) `FormatException`  c) `DivideByZeroException`  d) `IndexOutOfRangeException`

4. Du har tre radioknappar direkt på formuläret och tre i en `GroupBox`. Hur många kan vara markerade samtidigt?

5. Vad skrivs ut?

```csharp
string s = "Hej";
s.ToUpper();
Console.WriteLine(s);
```

6. Vad händer när denna `switch` kompileras?

```csharp
int x = 1;
switch (x)
{
    case 1: Console.WriteLine("ett");
    case 2: Console.WriteLine("två"); break;
}
```

7. Skriv en `if`-sats som skriver "vuxen" om `ålder` är minst 18 **och** `harLegitimation` är sant, annars "nej". Använd `&&`.

---

### Key

1. `A` — `5 > 3 && 5 < 10` is true, and `||` short-circuits; the `x == 0` part is irrelevant.
2. `ja` — `flag = true` is an **assignment** that evaluates to `true`; the condition is always true. `==` was intended. (This compiles for `bool`, unlike for `int`.)
3. **b.** `TryParse` returns `false` instead of throwing `FormatException` on bad text.
4. **Två** — one per container (the form is one container, the GroupBox another).
5. `Hej` — `ToUpper()` returns a new string; the result was discarded.
6. Kompileringsfel `CS0163`: `case 1` saknar `break` och får inte falla igenom till `case 2`. Lägg till `break;` efter `"ett"`.
7. `if (ålder >= 18 && harLegitimation) Console.WriteLine("vuxen"); else Console.WriteLine("nej");`

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 4.1 The `if` statement | 199–207 | **Read.** Syntax, indentation, blocks. |
| 4.2 The `if`/`else` statement | 208–213 | **Read.** |
| 4.3 Nested decision structures, `if`/`else if` | 214–224 | **Read carefully.** The chain is what labs use. |
| 4.4 Logical operators | 225–229 | **Read twice.** `&&`, `\|\|`, `!`, short-circuit. |
| 4.5 `bool` variables as flags | 230 | **Read.** One page; a flag is just a named condition. |
| 4.6 Comparing strings | 231–234 | **Read.** `==`, `CompareTo`, `ToUpper`. |
| 4.7 Preventing input exceptions with `TryParse` | 235–241 | **Read twice.** Replaces half of `try`/`catch`. |
| 4.8 Input validation | 242 | **Read.** |
| 4.9 Radio buttons and check boxes | 243–250 | **Read.** `Checked`, `CheckState`, groups. |
| 4.10 The `switch` statement | 251–252 | **Read.** `break`, `default`. |
| 4.11 The `ListBox` control | 253–260 | **Read.** `Items`, `SelectedIndex`, `SelectedItem`. |

Next: `docs/06` — Ch 5. Loops, files, `Random`, and the form's `Load` event.
