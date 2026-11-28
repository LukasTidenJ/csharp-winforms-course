# 11 — if and else

**Goal:** Make the program take one path or another with `if`, `else if` and `else`.

**Before this:** `lessons/10-fields-debugging.md`.

**Time:** 20–30 min.

---

## The idea

A comparison like `age < 18` produces a `bool`: `true` or `false`. An `if` statement runs the block after it only when the condition is `true`. The block is the code between `{` and `}`. When the condition is `false`, the block is skipped.

`else` gives the program a second path; exactly one of the two blocks runs. `else if` adds more paths. The computer tests from top to bottom and runs the **first** block whose condition is true; later conditions are skipped even if they would also be true. The order of the chain is therefore part of the logic.

Use `==` to compare, not `=`. One `=` assigns a value; two `==` ask a question. Write the braces even for a single line — you will add a line later, and without braces it would silently fall outside the `if`.

## Type it

Create a **Windows Forms App** named `TicketCheck` (.NET 8 or newer). Add these controls:

| Control | Name | Properties |
|---|---|---|
| Form | `Form1` | `Text` = `Biljett` |
| Label | `lblAge` | `Text` = `Ålder:` |
| TextBox | `txtAge` | (default) |
| Button | `btnCheck` | `Text` = `Kontrollera` |
| Label | `lblResult` | `Text` = empty, `BorderStyle` = `Fixed3D` |

Double-click `btnCheck` and add this method below the constructor in `Form1.cs`:

```csharp
private void btnCheck_Click(object sender, EventArgs e)
{
    int age;
    string message;
    if (!int.TryParse(txtAge.Text, out age))   // "abc" must not crash us
    {
        message = "Skriv åldern med siffror.";
    }
    else if (age < 0)
    {
        message = "Åldern kan inte vara negativ.";
    }
    else if (age < 18)
    {
        message = "Ungdomsbiljett: 80 kr";
    }
    else if (age < 65)
    {
        message = "Vuxenbiljett: 120 kr";
    }
    else
    {
        message = "Pensionärsbiljett: 90 kr";
    }
    lblResult.Text = message;   // one place, after the chain
}
```

**Why:**
- The chain is read top to bottom; the first true branch wins, so `age < 65` is reached only after `age < 18` failed.
- `TryParse` returns `false` for `abc`, so the first branch produces the message and no price branch runs.
- `message` is assigned in every branch, so the single assignment after the chain always has a value.
- `else` is the catch-all: every age of 65 or more gets the pensioner price.
- Braces make the block visible, so a later extra line cannot escape the `if`.

## Exercise — build it yourself

1. Create a project named `GradeCheck` with `txtPoints`, `btnGrade` and `lblResult`.
2. Read the points with `int.TryParse`. If parsing fails, show `Skriv poäng med siffror.` and stop.
3. Show `Betyg: A` for 90 or more, `B` for 80 or more, `C` for 70, `D` for 60, otherwise `F`.
4. Test 95, 90, 89, 60, 59 and `abc`. Then test 80 first and explain what happens to 95.

## Solution — compare after you finish

| Control | Name | Properties |
|---|---|---|
| TextBox | `txtPoints` | (default) |
| Button | `btnGrade` | `Text` = `Visa betyg` |
| Label | `lblResult` | `BorderStyle` = `Fixed3D` |

```csharp
private void btnGrade_Click(object sender, EventArgs e)
{
    int points;
    string message;
    if (!int.TryParse(txtPoints.Text, out points))   // never trust raw text
    {
        message = "Skriv poäng med siffror.";
    }
    else if (points >= 90)
    {
        message = "Betyg: A";
    }
    else if (points >= 80)
    {
        message = "Betyg: B";
    }
    else if (points >= 70)
    {
        message = "Betyg: C";
    }
    else if (points >= 60)
    {
        message = "Betyg: D";
    }
    else
    {
        message = "Betyg: F";
    }
    lblResult.Text = message;
}
```

**Why:**
- The highest limit is tested first, so 95 never falls through to a lower grade.
- 90 matches the first branch; 89 fails it and is tested against 80.
- `else` catches 0 and negatives, so every number gets exactly one grade.
- One `lblResult.Text` assignment keeps the output rule in one place.

## Check yourself

1. With `int age = 18`, which branch runs: `if (age < 18)`, `else if (age < 65)`, or `else`?
2. Why write braces around a block that contains only one line?

**Key:** 1. The `else if (age < 65)` branch — 18 is not less than 18. 2. So a line added later stays inside the block, and the code's shape matches its meaning.

**Next:** `lessons/12-bool-logic.md` — combine two conditions into one decision.
