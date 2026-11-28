# 12 — bool logic: &&, || and !

**Goal:** Combine several conditions into one decision with `&&`, `||` and `!`, and know why the order matters.

**Before this:** `lessons/11-if-else.md`.

**Time:** 20–30 min.

---

## The idea

`&&` means **and**: the whole condition is true only when both sides are true. `||` means **or**: it is true when at least one side is true. `!` means **not**: it flips `true` to `false` and back.

The operators **short-circuit**. In `A && B`, if `A` is false the computer already knows the answer and never evaluates `B`. In `A || B`, if `A` is true, `B` is skipped. This is a safety feature: `age < 0 || age > 120` cannot misbehave on the right side when the left side already decided the result, and `count != 0 && total / count > 10` never divides by zero.

A condition produces a `bool`, so you can store it: `bool inWorkingAge = age >= 18 && age <= 65;`. A well-named `bool` makes the `if` read like a sentence, and `!inWorkingAge` reads as "not in working age".

`&&` binds tighter than `||`. When you mix them, add parentheses so a human sees the grouping you intended: `(a || b) && c` is not the same as `a || (b && c)`.

## Type it

Create a **Windows Forms App** named `AgeCheck`. Add `lblAge`, `txtAge`, `btnCheck` and `lblResult`; then add this handler:

```csharp
private void btnCheck_Click(object sender, EventArgs e)
{
    int age;
    if (!int.TryParse(txtAge.Text, out age))
    {
        lblResult.Text = "Skriv åldern med siffror.";
    }
    else if (age < 0 || age > 120)   // one test for both bad ends
    {
        lblResult.Text = "Ange en ålder mellan 0 och 120.";
    }
    else
    {
        // && demands that both parts are true.
        bool inWorkingAge = age >= 18 && age <= 65;
        if (!inWorkingAge)   // ! reads as "not"
        {
            lblResult.Text = "Utanför arbetsför ålder.";
        }
        else
        {
            lblResult.Text = "I arbetsför ålder.";
        }
    }
}
```

**Why:**
- `||` is true when either limit is broken, so one test covers both invalid ends.
- `&&` is false as soon as one part is false, which is exactly "inside both limits".
- `!inWorkingAge` avoids a second, opposite condition that could drift out of sync.
- The range check is an `else if`, so a parsed age is validated before the working-age test.
- Short-circuit means the right side is not evaluated when the left side already answers.

## Exercise — build it yourself

1. Create `JacketCheck` with `txtTemp`, `txtWind`, `btnCheck` and `lblResult`.
2. Parse both fields with `int.TryParse`; on failure show `Skriv siffror i båda fälten.` and skip the rest.
3. If the temperature is below -50 or above 50, show `Ange en rimlig temperatur.` and skip the rest.
4. Below 10 degrees **and** wind 5 or more: `Ta vindjacka.` Below 10 otherwise: `Ta jacka.` Otherwise: `Tröja räcker.`
5. Test 8/7, 8/2, 15/10 and -60/0. Predict each result before you run.

## Solution — compare after you finish

| Control | Name | Properties |
|---|---|---|
| TextBox | `txtTemp` | `Text` = empty |
| TextBox | `txtWind` | `Text` = empty |
| Button | `btnCheck` | `Text` = `Kontrollera` |
| Label | `lblResult` | `BorderStyle` = `Fixed3D` |

```csharp
private void btnCheck_Click(object sender, EventArgs e)
{
    int temp;
    int wind;
    string message;
    if (!int.TryParse(txtTemp.Text, out temp))
    {
        message = "Skriv siffror i båda fälten.";
    }
    else if (!int.TryParse(txtWind.Text, out wind))
    {
        message = "Skriv siffror i båda fälten.";
    }
    else if (temp < -50 || temp > 50)   // range check before the rules
    {
        message = "Ange en rimlig temperatur.";
    }
    else if (temp < 10 && wind >= 5)
    {
        message = "Ta vindjacka.";
    }
    else if (temp < 10)
    {
        message = "Ta jacka.";
    }
    else
    {
        message = "Tröja räcker.";
    }
    lblResult.Text = message;
}
```

**Why:**
- The parse failures come first, so a failed field never reaches the temperature rules.
- `-60` makes the left side of `||` true, so the right side is skipped and the message is set.
- At 15 degrees `temp < 10` is false, so the wind is irrelevant to the first clothing branch.
- The `&&` branch is tested before the plain `temp < 10` branch, because it is the narrower case.
- Every branch assigns `message`, so the single line after the chain works for all inputs.

## Check yourself

1. Is `age >= 18 && age <= 65` true for 70? For 40?
2. In `count != 0 && total / count > 10`, why must the `count != 0` part come first?

**Key:** 1. False for 70 (second part fails), true for 40. 2. `&&` short-circuits: when `count` is 0 the division would throw, but the right side is never reached because the left side is false.

**Next:** `lessons/13-strings-compare.md` — compare text the way users actually type it.
