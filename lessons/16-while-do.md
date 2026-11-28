# 16 — while and do-while

**Goal:** Repeat work with `while` and `do`-`while`, and stop the loop safely so the form never freezes.

**Before this:** `lessons/15-radio-check-list.md`

**Time:** 20–30 min.

---

## The idea

A **loop** runs the same block of code more than once. A `while` loop tests its condition **before** the body, so the body can run zero times. A `do`-`while` loop tests **after** the body, so the body runs at least once.

Every loop needs three parts: a start value before the loop, a condition that uses that value, and a change inside the body that moves the value toward making the condition false. Forget the change and the condition stays true forever — an **infinite loop**. `break` leaves the loop at once; `continue` skips the rest of the body and jumps to the next test.

WinForms runs your click handler on the **UI thread**. While your loop runs, the form cannot repaint or handle clicks, so an endless loop shows "Not responding" and the window freezes. Three habits keep loops safe: make sure the condition can become false, add a **guard** counter with `break` when the end is not certain, and show results after the loop instead of trying to watch it work. (`Application.DoEvents()` can force a repaint inside a loop, but it is a painkiller, not a cure — fix the loop instead.)

## Type it

Add `txtStart`, `txtGoal`, `btnGrow`, `lstItems` and `lblResult` to the form. No fields are needed — everything lives in the handler.

```csharp
// Form1.cs — the designer already adds using System;

private void btnGrow_Click(object sender, EventArgs e)
{
    decimal balance = 1000m;      // start value, before the loop
    decimal goal = 2000m;

    lstItems.Items.Clear();

    while (balance < goal)        // test BEFORE the body
    {
        balance = balance * 1.05m;    // change: moves toward the goal
        lstItems.Items.Add($"{balance:F2} kr");
    }

    lblResult.Text = $"Klart efter {goal:F0} kr.";
}
```

## Exercise — build it yourself

1. New WinForms project. Add `txtStart`, `txtGoal`, `btnSave`, `btnDouble`, `lstItems`, `lblResult`.
2. Read both text boxes with `decimal.TryParse`. If either fails, write `"Skriv två tal."` in `lblResult` and `return`.
3. Loop while the balance is below the goal. Each year: add 4 % interest, then add a 12 000 kr deposit, and add a row to `lstItems`.
4. Stop with `break` after 60 years, but only report `"Klart efter N år."` if the goal was really reached.
5. Add `btnDouble` using `do`-`while`: count the years until 1000 kr has doubled at 4 %.

## Solution — compare after you finish

| Control | Property | Value |
|---|---|---|
| `txtStart` | `Text` | `1000` |
| `txtGoal` | `Text` | `2000` |
| `btnSave` / `btnDouble` | `Text` | `Spara` / `Fördubbla` |

```csharp
private void btnSave_Click(object sender, EventArgs e)
{
    // Read the input first: a bad value must never end up inside the loop.
    decimal start;
    decimal goal;
    if (!decimal.TryParse(txtStart.Text, out start) ||
        !decimal.TryParse(txtGoal.Text, out goal))
    {
        lblResult.Text = "Skriv två tal.";
        return;
    }

    decimal balance = start;
    int years = 0;
    lstItems.Items.Clear();

    while (balance < goal)
    {
        balance = balance * 1.04m + 12000m;   // 4 % interest, then deposit
        years++;
        lstItems.Items.Add($"År {years}: {balance:F0} kr");

        if (years == 60)        // guard: the goal may be unreachable
        {
            lblResult.Text = "Inte klart inom 60 år.";
            break;
        }
    }

    if (balance >= goal)        // only report success if we really got there
    {
        lblResult.Text = $"Klart efter {years} år.";
    }
}

private void btnDouble_Click(object sender, EventArgs e)
{
    decimal amount = 1000m;
    decimal target = 2000m;
    int years = 0;

    do
    {
        amount = amount * 1.04m;   // interest first, then test
        years++;
    } while (amount < target);     // do-while always runs at least once

    lblResult.Text = $"Fördubblat efter {years} år ({amount:F0} kr).";
}
```

**Why**

- The start value, the condition and the change are separate lines on purpose; you can point at each one.
- The guard with `break` turns a possible infinite loop into a bounded one; even a wrong goal value now ends.
- `do`-`while` guarantees at least one year of interest, which is what "double the money" means.
- The `if` after the loop checks the real result, so a `break` never prints a false success.
- Nothing inside the loop waits for the user, so the form stays responsive: the work finishes in milliseconds.

## Check yourself

1. Which loop runs its body at least once, and where is its condition tested?
2. What three parts must a `while` loop contain, and what happens if one is missing?

**Key:** 1. `do`-`while`; the condition is tested after the body. 2. Start value, condition, change toward false; without the change the loop never ends and the form freezes.

**Next:** `lessons/17-for-random-load.md` — count the repetitions and add chance.
