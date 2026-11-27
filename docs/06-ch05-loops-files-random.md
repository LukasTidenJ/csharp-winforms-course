# 06 — Ch 5: Loops, files, random numbers

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Build Tärningsspelet; move `new Random()` into the click handler and watch the repeats.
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
int n;
do
{
    n = int.Parse(txtNumber.Text);
} while (n < 1 || n > 10);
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

**Accumulator and sentinel patterns** (memorise):

```csharp
decimal total = 0m;
for (int i = 0; i < prices.Count; i++)
    total += prices[i];

int value;
while (int.TryParse(txtInput.Text, out value) && value != 999)  // 999 = sentinel
{
    sum += value;
    // ... next input ...
}
```

Negative sentinel values (`−1`, `999`) end a loop when the count is unknown. If the sentinel can legitimately occur, use a different mechanism (flag, count).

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

// READ line by line
StreamReader input = File.OpenText("data.txt");
while (!input.EndOfStream)
{
    string line = input.ReadLine();
    string[] parts = line.Split(';');
    lst.Items.Add(parts[0] + " är " + parts[1]);
}
input.Close();
```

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

`SaveFileDialog` is identical with `save.FileName` and `save.ShowDialog()`. `Filter` syntax: `"description|pattern|description|pattern"` — the **first** pair is the default. `ShowDialog()` returns `DialogResult.OK` or `Cancel`; always check before touching `FileName`, or the user who pressed Cancel gives you `""`.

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
- **Create `Random` once**, as a field (or a `static readonly`). `new Random()` seeds from the system clock; two created in the same millisecond produce the **same sequence**. In a loop:
  ```csharp
  for (int i = 0; i < 5; i++)
  {
      Random r = new Random();       // WRONG: one Random per iteration (repeated or correlated values)
      lst.Items.Add(r.Next(1, 100));
  }
  ```
  On older .NET Framework this really does repeat; .NET 6+ improves the seeding, but creating one `Random` outside the loop is still the correct habit.
- Reproducible sequences for testing: `new Random(12345)` — same seed, same numbers.
- Shuffle a list (Fisher–Yates): for `i` from `Count−1` down to 1, swap `i` with `Next(0, i+1)`.

---

## The `Load` event

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    cboSize.Items.Add("Liten");
    cboSize.Items.Add("Stor");
    cboSize.SelectedIndex = 0;

    txtDate.Text = DateTime.Today.ToString("yyyy-MM-dd");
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
11. **Editing a TextBox in a loop without `Application.DoEvents()`** → the UI does not repaint until the loop ends. (Do not "fix" it with `DoEvents` in lab code; restructure the work instead.)
12. **`break` inside nested loops** exits only the **inner** loop. Use a flag or `return` to leave both.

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

- One `Random` field. Each click: `die = _rand.Next(1, 7)`, add to a running `_total` field, prepend to history.
- Disable Roll after 10 rolls (`btnRoll.Enabled = false`) using a counter field.
- Reset: zero the fields, clear the list, re-enable.
- In `Load`: add the title "Tärning 1–6" and set `lblDie.Text = "–"`.
- Then break it: move `new Random()` inside the click handler and click fast. Watch the repeats.

**Lab 2 (Lotto) is due 29 Nov at 23:59** and uses every idea in this chapter: a `for` loop to draw 7 numbers, a `while`/`do-while` to reject duplicates, a `List<int>` or `bool[]` to track them, `Random` as a field, and optionally file persistence for the draw history. Start it after the exercise.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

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
