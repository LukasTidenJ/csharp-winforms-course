# 18 — Methods

**Goal:** Split a long handler into small named methods with parameters, arguments and return values.

**Before this:** `lessons/17-for-random-load.md`

**Time:** 20–30 min.

---

## The idea

A **method** is a named block of code you can call as often as you like. A method that only does something is `void`. A method that produces a value names a **return type** (`int`, `decimal`, `bool`) and ends with `return value;`.

The values a method needs are **parameters**, written in its parentheses with a type and a name. The values you hand over when you call it are **arguments**. A parameter behaves like a local variable: it starts with the argument's value, and changing it does not change the caller's variable.

The point of methods is not saving typing — it is naming. `YearsToGoal(start, goal, 0.04m)` says what happens; the handler no longer hides that meaning in twenty lines of arithmetic. Aim for **one job per method**: a method that reads input, calculates and updates three controls is three methods wearing one coat.

## Type it

Rebuild the dice program from lesson 17, now with methods. `cboFaces`, `btnRoll`, `lstItems` and `lblResult` are already on the form.

```csharp
// Form1.cs — the designer already adds using System;

private Random dice = new Random();

private int RollDie(int faces)          // parameter: how many sides
{
    return dice.Next(1, faces + 1);     // return type int
}

private void ShowRoll(string label, int value)   // void: no value comes back
{
    lstItems.Items.Add($"{label}: {value}");
}

private void btnRoll_Click(object sender, EventArgs e)
{
    int faces = int.Parse(cboFaces.Text);
    int total = 0;

    lstItems.Items.Clear();

    for (int i = 1; i <= 5; i++)
    {
        int roll = RollDie(faces);      // argument: faces
        total = total + roll;
        ShowRoll("Kast", roll);
    }

    lblResult.Text = $"Summa {total}, medel {total / 5.0:F2}";
}
```

The handler is short and reads like a list of jobs.

## Exercise — build it yourself

1. Start from your savings program in lesson 16 (`txtStart`, `txtGoal`, `btnSave`, `lstItems`, `lblResult`).
2. Write `private decimal Grow(decimal balance, decimal rate)` that returns the balance after one year.
3. Write `private int YearsToGoal(decimal start, decimal goal, decimal rate)` that loops while the balance is below the goal and returns the number of years, or `-1` after 60 years.
4. Write `private bool Reached(int years)` that returns `true` when the year count is not `-1`.
5. Keep the click handler: read and check the input, call `YearsToGoal`, ask `Reached`, then set `lblResult`.

## Solution — compare after you finish

| Control | Property | Value |
|---|---|---|
| `txtStart` | `Text` | `1000` |
| `txtGoal` | `Text` | `2000` |
| `btnSave` | `Text` | `Spara` |

```csharp
private decimal Grow(decimal balance, decimal rate)
{
    return balance * (1m + rate);    // one job: one year of interest
}

private int YearsToGoal(decimal start, decimal goal, decimal rate)
{
    decimal balance = start;         // local: the caller's start is untouched
    int years = 0;

    while (balance < goal)
    {
        balance = Grow(balance, rate);   // reuse instead of repeat
        years++;

        if (years == 60)
        {
            return -1;               // -1 means "gave up"
        }
    }

    return years;
}

private bool Reached(int years)
{
    return years >= 0;
}

private void btnSave_Click(object sender, EventArgs e)
{
    decimal start;
    decimal goal;
    if (!decimal.TryParse(txtStart.Text, out start) ||
        !decimal.TryParse(txtGoal.Text, out goal))
    {
        lblResult.Text = "Skriv två tal.";
        return;
    }

    int years = YearsToGoal(start, goal, 0.04m);

    if (!Reached(years))
    {
        lblResult.Text = "Inte klart inom 60 år.";
        return;
    }

    lblResult.Text = $"Klart efter {years} år.";
}
```

**Why**

- `Grow` has one job and one `return`, so you can test the interest rule by calling it once.
- `YearsToGoal` returns `int` and hides its loop; the caller never sees the counter or the guard.
- `-1` as "not reached" keeps the return type simple; `Reached` gives that convention a name instead of a bare `>= 0`.
- Parameters are copies: `balance = start` inside the method leaves `start` in the handler unchanged.
- The handler reads input, calls one calculation and shows one result — three steps you can see.
- Changing the rate or the guard means editing one method, not every place that repeated the code.

## Check yourself

1. What is the difference between a parameter and an argument?
2. What does a `void` method return, and how do you use a method that returns `int`?

**Key:** 1. A parameter is the named value in the method's definition; an argument is the value you pass when you call it. 2. Nothing; you use the returned value, for example `int years = YearsToGoal(start, goal, 0.04m);`.

**Next:** `lessons/19-ref-out-scope.md` — when a method must change the caller's variable.
