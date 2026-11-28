# 13 — Comparing and cleaning strings

**Goal:** Compare what the user typed even when it has extra spaces or different capitalisation, using `Trim`, `ToUpper`, `==` and `IsNullOrEmpty`.

**Before this:** `lessons/12-bool-logic.md`.

**Time:** 20–30 min.

---

## The idea

`TextBox.Text` is exactly what the user typed — including spaces at the ends and whatever capitalisation they chose. `"Göteborg"`, `" göteborg "` and `"GÖTEBORG"` are three different strings to the computer, but the same answer to a human.

`Trim()` returns a copy with whitespace removed from **both ends** (not from the middle). `ToUpper()` returns a copy in uppercase. Strings never change in place: `answer.Trim()` produces a new string, and you must store it or use it immediately.

For strings, `==` compares **content**, not memory addresses, so `guess == "GÖTEBORG"` asks whether the text is the same. The comparison is case-sensitive. `guess.Equals("GÖTEBORG")` is the method form of the same content comparison, so `bool same = guess == "GÖTEBORG";` and `bool alsoSame = guess.Equals("GÖTEBORG");` answer the same question; `==` is the usual style in this course.

`string.IsNullOrEmpty(text)` is the standard test for "no text at all". Call it after `Trim()`, so a field containing only spaces is also rejected. Clean first, then validate, then compare.

## Type it

Create a **Windows Forms App** named `CityGuess`. Add `lblQuestion`, `txtAnswer`, `btnCheck` and `lblResult`, then write:

```csharp
private void btnCheck_Click(object sender, EventArgs e)
{
    // Trim first: spaces around the answer are never part of it.
    string answer = txtAnswer.Text.Trim();
    // ToUpper gives a new string; answer itself is unchanged.
    string guess = answer.ToUpper();
    // After Trim, a field with only spaces is empty too.
    if (string.IsNullOrEmpty(answer))
    {
        lblResult.Text = "Skriv ett svar först.";
    }
    else if (guess == "GÖTEBORG" || guess == "GBG")
    {
        lblResult.Text = "Rätt! Göteborg ligger på västkusten.";
    }
    else
    {
        lblResult.Text = "Fel. Tänk på Sveriges västkust.";
    }
}
```

**Why:**
- `Trim` removes the invisible spaces that make a correct answer look wrong.
- `IsNullOrEmpty` catches both an empty field and a field of spaces after `Trim`.
- `ToUpper` makes the comparison ignore capitals, so `göteborg` and `GÖTEBORG` match.
- `==` on strings compares the characters, and `||` accepts two spellings.
- Swedish letters such as `Ö` are uppercased correctly by `ToUpper`.

## Exercise — build it yourself

1. Create `WordGuess` with `txtAnswer`, `btnCheck` and `lblResult`.
2. Store `txtAnswer.Text.Trim().ToUpper()` in a `string` variable.
3. If the result is empty, show `Skriv ett svar.` and stop.
4. Accept `BLÅVAL` and `BLÅVALEN`; show `Rätt!` for those and `Fel – ledtråd: största djuret.` otherwise.
5. Test `" blåval "`, `BLÅVALEN`, `Blåvalen` and `val`. All but the last should be right.

## Solution — compare after you finish

| Control | Name | Properties |
|---|---|---|
| TextBox | `txtAnswer` | (default) |
| Button | `btnCheck` | `Text` = `Svara` |
| Label | `lblResult` | `BorderStyle` = `Fixed3D` |

```csharp
private void btnCheck_Click(object sender, EventArgs e)
{
    // One cleaned value, used for every comparison below.
    string guess = txtAnswer.Text.Trim().ToUpper();
    if (string.IsNullOrEmpty(guess))
    {
        lblResult.Text = "Skriv ett svar.";
    }
    else if (guess == "BLÅVAL" || guess == "BLÅVALEN")
    {
        lblResult.Text = "Rätt!";
    }
    else
    {
        lblResult.Text = "Fel – ledtråd: största djuret.";
    }
}
```

**Why:**
- Cleaning once into `guess` avoids repeating `Trim().ToUpper()` in every test.
- `Trim()` runs before `IsNullOrEmpty`, so spaces count as empty.
- `==` is case-sensitive, but `guess` is already uppercase.
- `||` lets two accepted spellings share one branch.
- Storing the cleaned copy matters: `Trim` and `ToUpper` return new strings and do not edit the original.

## Check yourself

1. What is the value of `"  Hej  ".Trim()`?
2. Why does `"göteborg" == "GÖTEBORG"` evaluate to `false`, and what fixes it?

**Key:** 1. `"Hej"` — only the ends are trimmed. 2. `==` compares characters case-sensitively; call `ToUpper()` on both sides (or store one uppercased copy) before comparing.

**Next:** `lessons/14-switch.md` — pick one of many fixed options without a long `else if` chain.
