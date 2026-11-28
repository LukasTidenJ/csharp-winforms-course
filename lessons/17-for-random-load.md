# 17 — for, Random and Form_Load

**Goal:** Repeat code a known number of times with `for`, roll random numbers, and prepare the form once when it loads.

**Before this:** `lessons/16-while-do.md`

**Time:** 20–30 min.

---

## The idea

A `for` loop packs the three loop parts into one line: `for (int i = 1; i <= 5; i++)`. The first part runs once, the condition is tested before every round, and the update runs after every round. Use `for` when you know the count — five dice, ten rows, three tries.

`Random` produces **pseudo-random** numbers. You create one object and ask it for numbers: `dice.Next(1, 7)` gives 1 to 6, because the upper bound is **exclusive**. Keep the object in a **field** and create it once. Two `Random` objects made in the same instant start from the same seed and return identical sequences — the classic "every roll is the same" bug.

`Form_Load` is an event that runs once, after the form is created and before it is shown. It is the right place to fill a ComboBox or set a starting value, so the user never sees an empty form.

There is no loop here that waits for the user: a `for` count is fixed, so the UI thread is busy only for a moment.

## Type it

Add `cboFaces`, `btnRoll`, `lstItems`, `lblResult`, and a field for the dice.

```csharp
// Form1.cs — the designer already adds using System;

private Random dice = new Random();   // one object, created once

private void Form1_Load(object sender, EventArgs e)
{
    // Runs once, before the form is visible.
    for (int faces = 4; faces <= 20; faces = faces + 2)
    {
        cboFaces.Items.Add(faces);    // 4, 6, 8, …, 20
    }
    cboFaces.SelectedIndex = 1;       // 6 faces
}

private void btnRoll_Click(object sender, EventArgs e)
{
    int faces = int.Parse(cboFaces.Text);
    int total = 0;

    lstItems.Items.Clear();

    for (int i = 1; i <= 10; i++)     // ten rolls, i = 1 … 10
    {
        int roll = dice.Next(1, faces + 1);   // 1 … faces
        total = total + roll;
        lstItems.Items.Add($"Kast {i}: {roll}");
    }

    lblResult.Text = $"Summa {total}, medel {total / 10.0:F2}";
}
```

## Exercise — build it yourself

1. New WinForms project. Add `txtDice`, `btnRoll`, `lstItems`, `lblResult` and a `Random` field.
2. In `Form_Load`, write a short welcome text in `lblResult` and set `txtDice.Text` to `"5"`.
3. In the click handler, read the count with `int.TryParse`. Accept only 1–20, otherwise show a message and `return`.
4. Roll that many six-sided dice in a `for` loop. Add every roll to `lstItems`.
5. Count how many rolls were sixes, and keep a running total.
6. Show total, number of sixes and the mean with `F2` in `lblResult`.

## Solution — compare after you finish

| Control | Property | Value |
|---|---|---|
| `txtDice` | `Text` | `5` |
| `btnRoll` | `Text` | `Kasta` |
| `lstItems` | `Height` | tall enough for 20 rows |

```csharp
private Random dice = new Random();

private void Form1_Load(object sender, EventArgs e)
{
    lblResult.Text = "Välj antal tärningar och kasta.";
    txtDice.Text = "5";
}

private void btnRoll_Click(object sender, EventArgs e)
{
    int count;
    if (!int.TryParse(txtDice.Text, out count) || count < 1 || count > 20)
    {
        lblResult.Text = "Ange 1–20 tärningar.";
        return;
    }

    int total = 0;
    int sixes = 0;

    lstItems.Items.Clear();

    for (int i = 1; i <= count; i++)     // counted loop: exactly `count` rolls
    {
        int roll = dice.Next(1, 7);      // 1–6; 7 is not included
        total = total + roll;
        lstItems.Items.Add($"Tärning {i}: {roll}");

        if (roll == 6)
        {
            sixes++;                     // counter pattern inside the loop
        }
    }

    lblResult.Text = $"Summa {total}, sexor {sixes}, medel {total * 1.0 / count:F2}";
}
```

**Why**

- `for` shows the count in one place: start, stop and step are impossible to forget.
- `i <= count` gives exactly `count` rolls; `i < count` would silently roll one too few.
- `Next(1, 7)` is 1–6 because the upper bound is exclusive — the most common `Random` mistake.
- The `Random` object is a field, created once, so every click continues the same sequence instead of restarting it.
- The input check stops a huge or negative count before the loop starts; the loop itself can then stay simple.
- `Form_Load` runs before the first paint, so the user sees a prepared form, not an empty one.

## Check yourself

1. How many times does `for (int i = 1; i <= 5; i++)` run its body, and what is `i` on the last round?
2. Why must `new Random()` be a field instead of a local variable inside the click handler?

**Key:** 1. Five times; `i` is 5 on the last round. 2. Two objects created in the same instant get the same seed and return the same numbers; one long-lived object gives a fresh sequence each call.

**Next:** `lessons/18-methods.md` — give each job a name.
