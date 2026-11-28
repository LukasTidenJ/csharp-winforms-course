# 06 — Ch 5: Loops, files, random numbers

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Build Tärningsspelet; move `new Random()` into the click handler and compare the sequences (on .NET 6+ the repeat may not show — the one-field habit is what matters).
> **Optional book:** Ch 5 §5.1–5.5 and §5.7–5.8 (pp. 271–322, 323–335). Skim §5.6 dialogs if you already know them.
> **Time:** 3–4 h.
> **You are done when:** you can write a `for` loop, a sentinel `while`, a file write/read pair, and a dice roll — and explain why `new Random()` inside a loop is a bug.

---

## Chapter summary — read this first

This chapter repeats work, saves data, and adds chance. If you remember one thing: **`for` when you know the count, `while` when you do not, `do`/`while` when it must run at least once.**

- **`while`** tests first; **`do`/`while`** tests after, so the body runs at least once.
- **`for (int i = 0; i < n; i++)`** is the counting loop; do not change `i` inside the body unless you mean it.
- **`break`** leaves the loop; **`continue`** jumps to the next iteration.
- **`++i`** increments before use; **`i++`** increments after use.
- **Files:** `StreamWriter` writes, `StreamReader` reads, `using` closes them, `EndOfStream` stops the read loop.
- **Relative paths** land in `bin\Debug`; use `Application.StartupPath` when you need a stable folder.
- **`Random`:** keep one field; `Next(1, 7)` returns 1–6 because the upper bound is exclusive.
- **`Load`** runs once before the form is first shown.

Read the sections, then build the Tärningsspelet exercise at the end.

---

## The three loops

```csharp
// while — pretest: may run ZERO times
int i = 0;
while (i < 5)
{
    lst.Items.Add(i);
    i++;                    // forget this → infinite loop
}

// for — pretest, with init/update built in: use when the count is known
for (int j = 0; j < 5; j++)
{
    lst.Items.Add(j);
}

// do-while — posttest: runs AT LEAST ONCE, note the semicolon
int n = 0;
do
{
    n++;                    // body runs before the test
} while (n < 3);
```

| Loop | Test | Minimum runs | Use when |
|---|---|---|---|
| `while` | before body | 0 | "keep going until…" (unknown count) |
| `for` | before body | 0 | count is known, or index over a collection |
| `do-while` | after body | **1** | validate input, retry menu |

`for (int i = 0; i < n; i++)` iterates `n` times with `i = 0 … n−1`. `i <= n` iterates `n+1` times — the off-by-one is the most common loop bug.

**`break`** exits the loop immediately; **`continue`** skips to the next iteration:

```csharp
for (int i = 1; i <= 10; i++)
{
    if (i == 5) continue;   // skip 5
    if (i == 8) break;      // stop at 8
    lst.Items.Add(i);
}
// adds 1 2 3 4 6 7
```

**Nested loops:** the inner loop completes fully for each outer iteration. `for i 1..3 { for j 1..2 { … } }` runs the body 6 times.

**Accumulator pattern** (memorise):

```csharp
decimal total = 0m;

for (int i = 1; i <= 5; i++)
    total += i * 10m;      // 10 + 20 + 30 + 40 + 50 = 150
```

The accumulator starts at the identity value (`0` for addition, `1` for multiplication) and is updated inside the loop. `total` must be declared **before** the loop, or it dies at the closing brace.

**Sentinel pattern:** some loops end when a special value arrives (`−1`, `999`, `"SLUT"`). The classic version reads a stream, so it is shown in the Files section below. Do **not** write a `do-while` that reads the same TextBox on every pass — the text cannot change while the handler is running, so the loop can freeze the app.

---

## `++` and `--`: prefix vs postfix

```csharp
int a = 5;
int b = a++;      // b = 5, a = 6   postfix: use, THEN increment
int c = ++a;      // a = 7, c = 7   prefix: increment, THEN use
a--;              // a = 6
```

Rule: **the value of `a++` is the old value; the value of `++a` is the new value.** In a `for` update (`i++`) the difference is invisible; inside an expression (`arr[i++]`, `total += n++`) it matters and the exam will ask.

---

## Files

> **Add one `using` first.** `File`, `StreamWriter`, `StreamReader`, and `Path` live in `System.IO`. At the top of `Form1.cs`, below the other `using` lines, add:
>
> ```csharp
> using System.IO;
> ```
>
> Without it you get `CS0246: The type or namespace name 'File' could not be found`. `docs/08` needs the same line for `File.ReadAllLines`.

```csharp
// WRITE (creates or overwrites)
StreamWriter output = File.CreateText("data.txt");
output.WriteLine("Anna;25");
output.WriteLine("Bo;31");
output.Close();                     // MUST close, or the buffer may not reach disk

// APPEND (creates if missing, keeps content)
StreamWriter more = File.AppendText("data.txt");
more.WriteLine("Cia;19");
more.Close();

// APPEND with the StreamWriter constructor (same result; append: true)
StreamWriter appender = new StreamWriter("data.txt", append: true);
appender.WriteLine("David;40");
appender.Close();

// READ line by line
StreamReader input = File.OpenText("data.txt");
while (!input.EndOfStream)
{
    string line = input.ReadLine();
    string[] parts = line.Split(';');       // Split returns a string array
    lst.Items.Add(parts[0] + " är " + parts[1]);
}
input.Close();
```

> **Array mini-primer (full treatment in `docs/08`).** `string[] parts` means “a numbered row of strings”. `line.Split(';')` cuts one line at every `;` and returns the pieces. `parts[0]` is the first piece, `parts[1]` the second, and `parts.Length` is how many there are. Indexes start at **0**, so the last piece is `parts[parts.Length - 1]`. If the line has no `;`, `parts[1]` throws `IndexOutOfRangeException` — check `parts.Length` first when the file is user-edited.

**Sentinel loop with a file** (this is the safe version of the pattern):

```csharp
StreamReader input = File.OpenText("numbers.txt");
decimal sum = 0m;
string line;

while ((line = input.ReadLine()) != null && line != "999")
{
    sum += decimal.Parse(line);
}
input.Close();
lblSum.Text = sum.ToString("N2");
```

`ReadLine()` returns `null` at end of file, so the condition stops cleanly. `999` is the sentinel. Never use this pattern with a TextBox that cannot change during the loop.

- `File.CreateText` **truncates** an existing file. `AppendText` does not. Choosing wrong loses data.
- `File.OpenText` throws `FileNotFoundException` if the file is missing — guard with `File.Exists(path)` or catch it.
- `ReadLine()` at end of file returns `null`; `EndOfStream` is the cleaner test.
- **Close what you open.** An unclosed `StreamWriter` may leave the last lines in a buffer; on Windows the file can also stay locked.
- **`using`** closes for you even if an exception is thrown — the modern habit, and the book shows it in Ch 13:
  ```csharp
  using (StreamWriter output = File.CreateText("data.txt"))
  {
      output.WriteLine("Anna;25");
  }   // Close() called automatically here
  ```
- **Path:** a bare `"data.txt"` lands in the *working directory* — when you press F5 that is usually `bin\Debug`, **not** your project folder. Look there when "the file isn't created". Use `Path.Combine(Application.StartupPath, "data.txt")` if you need a predictable location, or an absolute path while learning.
- Encoding: `File.CreateText` writes UTF-8 without BOM. Swedish letters are fine; if another program shows `Ã¥`, it guessed the wrong encoding.
- **Whole-file shortcuts:** when you want the entire file as one string, `File.ReadAllText(path)` and `File.WriteAllText(path, text)` are simpler than a reader/writer pair. They also throw `IOException`/`UnauthorizedAccessException`; wrap them in `try`/`catch`. `File.WriteAllText` overwrites, like `CreateText`. `docs/09` shows the UTF-8 variants for Lab 3.

---

## Open/SaveFileDialog

```csharp
OpenFileDialog open = new OpenFileDialog();
open.Filter = "Text files (*.txt)|*.txt|All files (*.*)|*.*";
open.InitialDirectory = Application.StartupPath;

if (open.ShowDialog() == DialogResult.OK)
{
    StreamReader reader = File.OpenText(open.FileName);
    txtContent.Text = reader.ReadToEnd();
    reader.Close();
}
```

`SaveFileDialog` is identical with `save.FileName` and `save.ShowDialog()`. Set `DefaultExt = "txt"` and `AddExtension = true` so a user who types `anteckning` still gets `anteckning.txt`. `Filter` syntax: `"description|pattern|description|pattern"` — the **first** pair is the default. `ShowDialog()` returns `DialogResult.OK` or `Cancel`; always check before touching `FileName`, or the user who pressed Cancel gives you `""`.

---

## Random numbers

```csharp
private Random _rand = new Random();     // FIELD: create once

int die   = _rand.Next(1, 7);            // 1..6   (max EXCLUDED)
int card  = _rand.Next(1, 53);           // 1..52
int any   = _rand.Next();                // 0..int.MaxValue-1
double p  = _rand.NextDouble();          // 0.0 <= p < 1.0
```

- **`Next(min, max)` returns `min … max−1`.** `Next(1, 7)` is a die; `Next(1, 6)` is 1–5. This is the #1 Random bug.
- **Create `Random` once**, as a field. `new Random()` seeds from the system clock; two created in the same millisecond can produce the **same sequence**. In a loop:
  ```csharp
  for (int i = 0; i < 5; i++)
  {
      Random r = new Random();       // WRONG: one Random per iteration (repeated or correlated values)
      lst.Items.Add(r.Next(1, 100));
  }
  ```
  On older .NET Framework this really does repeat; .NET 6+ improves the seeding, so the repeat may not show. Do not rely on seeing a bug to prove the rule: creating one `Random` outside the loop is the correct habit.
- **See the seed effect deterministically:** `new Random(12345).Next()` twice gives the same number both times. Run it in a button handler and show both values:
  ```csharp
  int a = new Random(12345).Next();
  int b = new Random(12345).Next();
  MessageBox.Show(a + " / " + b);      // identical
  ```
- Shuffle a list (Fisher–Yates): for `i` from `Count−1` down to 1, swap `i` with `Next(0, i+1)`.

---

## The `Load` event

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    cboSize.Items.Add("Liten");
    cboSize.Items.Add("Stor");
    cboSize.SelectedIndex = 0;

    txtStatus.Text = "Redo";   // the form is loaded and the controls exist
    lblStatus.Text = "Redo";
}
```

- Fires **once**, after the form is created but **before** it is shown to the user.
- Use it to populate lists, set defaults, read a settings/data file, enable/disable controls.
- **Do not** call `this.Close()` here — the form closes before it is ever visible and the app exits.
- Do not do long work here (file downloads, huge loops); the window will appear frozen.
- `Form1_Load` is wired in the designer like any event (`this.Load += Form1_Load;`). To create it: form → Properties → ⚡ → `Load`.

---

## Traps

1. **`Next(1, 6)` gives 1–5.** Max is exclusive.
2. **`new Random()` inside a loop** → repeated/correlated values (guaranteed on old .NET Framework, possible elsewhere). One field.
3. **Off-by-one in `for`.** `<` gives `n` iterations, `<=` gives `n+1`.
4. **Missing `i++`** in a `while` → frozen app. If the UI stops responding, you have an infinite loop; Shift+F5 stops it.
5. **`do-while` without the final `;`** → compile error. And `do-while` always runs once, even when the condition is false from the start.
6. **`File.CreateText` on an existing file** → old content gone.
7. **Unclosed writer** → missing last lines / locked file.
8. **Relative path** → file appears in `bin\Debug`, not next to your `.cs`. Check before you conclude the code failed.
9. **`File.OpenText` on a missing file** → `FileNotFoundException` at runtime.
10. **`reader.ReadLine()` in a `while` without `EndOfStream`/null check** → `NullReferenceException` when you `.Split` the null line.
11. **`Split` then `parts[1]` without checking `parts.Length`** → `IndexOutOfRangeException` on a malformed line.
12. **Forgetting `using System.IO;`** → `CS0246` for `File`, `StreamWriter`, `StreamReader`, `Path`.
13. **Editing a TextBox in a loop without `Application.DoEvents()`** → the UI does not repaint until the loop ends. (Do not "fix" it with `DoEvents` in lab code; restructure the work instead.)
14. **`break` inside nested loops** exits only the **inner** loop. Use a flag or `return` to leave both.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| slinga, loop | loop | |
| varv, iteration | iteration | |
| villkor | condition | |
| räknare | counter | |
| ackumulator, summa | accumulator, sum | |
| vaktvärde, sentinel | sentinel value | ends an unknown-count loop |
| oändlig slinga | infinite loop | |
| nästlad slinga | nested loop | |
| stega | step / increment | |
| hoppa över | skip | `continue` |
| avbryta | break out | `break` |
| fil, filström | file, file stream | |
| skriva till fil | write to file | |
| läsa från fil | read from file | |
| lägga till, append | append | `AppendText` |
| radbrytning | line break | |
| katalog, mapp | folder, directory | |
| sökväg | path | |
| slumptal | random number | |
| frö | seed | |
| fördela, blanda | shuffle | |
| läshändelse | Load event | |


---

## Exercise — build it yourself

**Now build it.** Build "Tärningsspelet" — `btnRoll`, `lblDie`, `lblTotal`, `lstHistory`, `btnReset`.

- One `Random` field. Each click: `die = _rand.Next(1, 7)`, add to a running `_total` field, prepend to history with `lstHistory.Items.Insert(0, text);` (the ListBox section in `docs/05` shows `Insert`).
- Disable Roll after 10 rolls (`btnRoll.Enabled = false`) using a counter field.
- Reset: zero the fields, clear the list, re-enable.
- In `Load`: add the title "Tärning 1–6" and set `lblDie.Text = "–"`.
- Then prove the seeding rule deterministically: show `new Random(12345).Next()` twice; the two values are identical. A `Random` created once and reused produces a sequence, not the same value forever.

**Lab 2 (Lotto)** uses every idea in this chapter plus arrays and `List<T>` from `docs/08`: a `for` loop to draw 7 numbers, a `while` loop to reject duplicates, a `List<int>` or `bool[]` to track them, `Random` as a field, and file persistence for the draw history. Do the exercise first; start Lab 2 after `docs/08`.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| Label | `lblTitle` | `Text = "Tärning 1–6"` |
| Button | `btnRoll` | `Text = "Slå"` |
| Label | `lblDie` | `Text = "–"`, large font |
| Label | `lblTotal` | `Text = "Summa: 0"` |
| ListBox | `lstHistory` | empty |
| Button | `btnReset` | `Text = "Nollställ"` |
| Button | `btnSeedDemo` | optional, `Text = "Seed-demo"` |

### `Form1.cs`

```csharp
using System;
using System.Windows.Forms;

namespace Tärningsspelet
{
    public partial class Form1 : Form
    {
        // ONE Random for the whole form. Creating a new Random on every click
        // can repeat the same sequence, especially on older .NET versions.
        private readonly Random _rand = new Random();

        // Fields keep the running total and the roll count between clicks.
        private int _total = 0;
        private int _rolls = 0;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            // Load runs once before the form is first shown.
            // Set the initial display here instead of in the constructor,
            // because the controls already exist at this point.
            lblDie.Text = "–";
            lblTotal.Text = "Summa: 0";
            lstHistory.Items.Clear();
            lstHistory.Items.Add("Tärning 1–6");
        }

        private void btnRoll_Click(object sender, EventArgs e)
        {
            // The button is disabled after 10 rolls, but this guard also
            // protects against a stray Enter key or a future code change.
            if (_rolls >= 10)
                return;

            // Next(1, 7) returns 1–6; the upper bound is exclusive.
            int die = _rand.Next(1, 7);

            _total += die;
            _rolls++;

            lblDie.Text = die.ToString();
            lblTotal.Text = $"Summa: {_total} (kast {_rolls}/10)";

            // Insert at index 0 so the newest roll appears at the top.
            lstHistory.Items.Insert(0, $"Kast {_rolls}: {die} (summa {_total})");

            // Stop after ten rolls. Reset re-enables the button.
            if (_rolls == 10)
                btnRoll.Enabled = false;
        }

        private void btnReset_Click(object sender, EventArgs e)
        {
            _total = 0;
            _rolls = 0;

            lblDie.Text = "–";
            lblTotal.Text = "Summa: 0";
            lstHistory.Items.Clear();
            lstHistory.Items.Add("Tärning 1–6");

            btnRoll.Enabled = true;
        }

        private void btnSeedDemo_Click(object sender, EventArgs e)
        {
            // Two separate Random objects with the same seed produce the same
            // first value. That proves the seed controls the sequence.
            int first = new Random(12345).Next();
            int second = new Random(12345).Next();
            MessageBox.Show($"Samma seed: {first} och {second}");
        }
    }
}
```

### Why it is written this way

- The `Random` object is a **field**, not a local in the click handler. A field keeps its internal state, so each call continues the sequence. A local `new Random()` created repeatedly can return the same value on older runtimes.
- `Next(1, 7)` is the standard “die” call: the lower bound is included, the upper bound is excluded, so the result is 1–6.
- `_total` and `_rolls` are fields for the same reason: they must survive between button clicks. The form object lives until the window closes.
- `Items.Insert(0, ...)` is different from `Items.Add(...)`: it puts the newest entry at the top. Removing it or using `Add` changes the display order, not the logic.
- `Form1_Load` is the correct place for initial UI values. The constructor also works, but `Load` runs after the form is ready and is the pattern used in the rest of the course.
- The `btnRoll.Enabled = false` line is the user-facing limit. The `if (_rolls >= 10) return;` guard is the defensive copy; a disabled button cannot normally be clicked, but the guard makes the method safe on its own.
- The seed demo is deliberately separate. `new Random(12345)` twice gives two generators with the same starting point, so their first values match. That is not how the game uses `Random`: the game creates one generator and asks it for a new value each time.

---

## Exam check

1. Hur många gånger körs kroppen i `for (int i = 1; i <= 10; i++)`? Och i `for (int i = 0; i < 10; i++)`?

2. Vilken slinga körs **minst en gång** även om villkoret är falskt från början?
   a) `while`  b) `for`  c) `do-while`  d) alla

3. Vad skrivs ut?

```csharp
int a = 5;
int b = a++;
int c = ++a;
Console.WriteLine(a + " " + b + " " + c);
```

4. Vilka värden kan `r.Next(1, 7)` returnera? Och `r.Next(0, 2)`?

5. Du skriver:

```csharp
StreamWriter w = File.CreateText("log.txt");
w.WriteLine("första");
w.Close();
StreamWriter w2 = File.CreateText("log.txt");
w2.WriteLine("andra");
w2.Close();
```

Vad står i `log.txt` efteråt? Vad hade `File.AppendText` gett?

6. Varför är detta fel, och hur fixar man det?

```csharp
for (int i = 0; i < 10; i++)
{
    Random r = new Random();
    lst.Items.Add(r.Next(1, 100));
}
```

7. I vilken händelse sätter man lämpligen startvärden och fyller listor? Varför inte i konstruktorn?

---

### Key

1. `10` and `10`. `i = 1 … 10` is ten values; `i = 0 … 9` is ten values.
2. **c.** `do-while` is posttest.
3. `7 5 7`. After `a++`, `a = 6, b = 5`; after `++a`, `a = 7, c = 7`.
4. `1–6` (seven excluded) and `0–1`.
5. Only `andra` — `CreateText` truncates. With `AppendText` in the second call, both lines would be present.
6. A new `Random` per iteration is seeded from the clock; on .NET Framework several created in the same millisecond yield the same sequence. Create one `Random` outside the loop (a field).
7. `Form1_Load`. At constructor time the controls exist (`InitializeComponent` has run) but the form is not shown; `Load` is the designed hook and fires once, just before the form is first displayed (if you hide and re-show the same form, `Load` does not fire again). Constructor work is better kept to `InitializeComponent()` and field initialisers.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 5.1 The `while` loop | 271–281 | **Read.** Pretest, sentinel, accumulator, infinite loops. |
| 5.2 `++` and `--` | 282–282 | **Read.** Prefix vs postfix — 1 page, 1 exam question. |
| 5.3 The `for` loop | 283–290 | **Read.** Init/condition/update; nested loops. |
| 5.4 The `do-while` loop | 291–292 | **Read.** Posttest: runs at least once. |
| 5.5 Files | 293–317 | **Read.** `StreamWriter`, `StreamReader`, `File.CreateText`, `File.OpenText`, `AppendText`. |
| 5.6 Open/SaveFileDialog | 318–322 | **Skim.** `Filter`, `ShowDialog`, `FileName`. |
| 5.7 Random numbers | 323–328 | **Read.** `Next(min, max)` excludes `max`. |
| 5.8 The `Load` event | 329–335 | **Read.** Initial state before the form is shown. |

Next: `docs/07` — Ch 6, methods. After that, lab code stops being one giant event handler.
