# 19 — ref, out, scope

**Goal:** you can let a method change the caller's variable with `ref`, hand a value back through `out`, and say where a local variable exists.

**Before this:** `lessons/18-methods.md`.

**Time:** 20–30 min.

---
## The idea
A method normally receives a **copy** of each argument, so `AddOne(x)` cannot change `x`. That is **passing by value**, the right default for `int`, `double`, `decimal`, `bool` and `char`.

Some jobs need the original: `Swap` cannot swap two numbers if it only gets copies. The `ref` keyword means "do not copy — work on the caller's variable". It goes in the method definition and at every call; leaving it out in either place is a compile error.

`out` is a one-way `ref`: the method **must** assign the parameter before returning, and the caller may pass a variable with no value yet. `int.TryParse(text, out score)` works this way — the `bool` says whether it worked, and `out` carries the number.

**Scope** is where a name exists. A parameter is a local that lives for one call. A local declared inside an `if` or `for` block disappears at its closing brace. A field lives as long as the form. Two methods may each declare `total` without conflict.

## Type it
Add a Button (`btnSwap`, `Text = "Byt plats"`) and a Label (`lblResult`). The button swaps two literals: 3 and 8 become 8 and 3.

```csharp
using System;
using System.Windows.Forms;
namespace SwapDemo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }
        // ref: a and b are the caller's variables, not copies.
        private void Swap(ref int a, ref int b)
        {
            int temp = a;
            a = b;
            b = temp;
        }
        private void btnSwap_Click(object sender, EventArgs e)
        {
            int first = 3;
            int second = 8;
            Swap(ref first, ref second);    // ref at the call as well
            lblResult.Text = first + " och " + second;
        }
    }
}
```

## Exercise — build it yourself
1. New Windows Forms project `ScoreStats` — it keeps a running total and a count. Add `txtScore`, `btnAdd` (`Text = "Lägg till"`) and `lblResult`.
2. Write `bool TryReadScore(string text, out int score)` — true only for a whole number 0–100; it must assign `score` on every path.
3. Write `void AddScore(ref int total, ref int count, int score)` that adds the score to the total and increases the count.
4. Add the fields `totalPoints` and `scoreCount`; in `btnAdd_Click` read with `out`, call `AddScore` with `ref`, and show sum, count and average. Do not divide by zero.
5. Run: 10, 20, 30 → sum 60, count 3, average 20,0; `abc` and `120` are refused. Then remove `ref` from both places, run, and watch the values stay at 0 — put it back.

## Solution — compare after you finish

| Control | Name | Properties |
|---|---|---|
| TextBox | `txtScore` | |
| Button | `btnAdd` | `Text = "Lägg till"` |
| Label | `lblResult` | `Text = ""` |

```csharp
using System;
using System.Windows.Forms;
namespace ScoreStats
{
    public partial class Form1 : Form
    {
        // Fields keep the state alive between clicks.
        private int totalPoints = 0;
        private int scoreCount = 0;
        public Form1()
        {
            InitializeComponent();
        }
        // out: true only for a whole number 0-100.
        private bool TryReadScore(string text, out int score)
        {
            if (!int.TryParse(text, out score) || score < 0 || score > 100)
            {
                score = 0;
                return false;
            }
            return true;
        }
        // ref: both counters are the caller's variables.
        private void AddScore(ref int total, ref int count, int score)
        {
            total += score;
            count++;
        }
        private void btnAdd_Click(object sender, EventArgs e)
        {
            int score;
            if (!TryReadScore(txtScore.Text, out score))
            {
                lblResult.Text = "Ange ett heltal 0–100.";
                return;
            }
            AddScore(ref totalPoints, ref scoreCount, score);
            double average = 0;
            if (scoreCount > 0)                 // no average for zero scores
            {
                average = (double)totalPoints / scoreCount;
            }
            lblResult.Text = "Summa: " + totalPoints + "\nAntal: " + scoreCount +
                "\nMedel: " + average.ToString("F1");
            txtScore.Clear();
            txtScore.Focus();
        }
    }
}
```
**Why it is written this way**
- Without `ref` in both places the method edits copies: the code compiles and the numbers never move.
- `TryReadScore` assigns `score` on every path; an `out` that might be unassigned is CS0177.
- `score` is a local and `totalPoints` is a field, so nothing is shadowed and no `this.` is needed.
- The average is guarded by `scoreCount > 0`, so the first click never divides by zero.

## Check yourself
1. Why must `TryReadScore` assign `score` before `return false`?
2. What happens if `Swap(ref first, ref second)` is written as `Swap(first, second)`?

**Key:** 1. An `out` parameter must have a value on every path, or the code does not compile (CS0177). 2. Compile error CS1620 — the keyword is required at the call too.

**Next:** `lessons/20-arrays.md` — store many scores in one fixed-size array.
