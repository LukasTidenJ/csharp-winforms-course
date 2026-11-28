# 14 — switch

**Goal:** Choose one of many fixed options with `switch`, `case`, `break` and `default` instead of a long `else if` chain.

**Before this:** `lessons/13-strings-compare.md`.

**Time:** 20–30 min.

---

## The idea

When one value is compared with many constants, an `else if` chain repeats the same variable again and again. A `switch` states the value once and lists the possible matches as `case` labels. The computer jumps to the matching label; nothing above it runs.

Case labels must be **constants**: `case 1:`, `case 2:`, `case "Kaffe":`. A comparison such as `case age > 10:` is not allowed — use `if`/`else if` for ranges and for conditions that are not simple equality.

Every case ends with `break`, which leaves the `switch`. C# does not allow one case to fall through into the next, so forgetting `break` is a compile error rather than a silent bug. `default` runs when no case matched; it is optional, but it is where invalid input belongs.

Stack several labels when they share behaviour: `case 6:` and `case 7:` may sit above one block, and both jump there.

`switch` works on `int`, `string` and other simple types. A `string` switch is case-sensitive, so clean the text with `Trim().ToUpper()` first.

## Type it

Create a **Windows Forms App** named `CafeMenu`. Add `lblChoice`, `txtChoice`, `btnOrder` and `lblResult`, then write:

```csharp
private void btnOrder_Click(object sender, EventArgs e)
{
    int choice;
    if (!int.TryParse(txtChoice.Text, out choice))
    {
        lblResult.Text = "Skriv en siffra.";
    }
    else
    {
        switch (choice)
        {
            case 1:
                lblResult.Text = "Kaffe – 25 kr";
                break;
            case 2:
                lblResult.Text = "Te – 22 kr";
                break;
            case 3:
                lblResult.Text = "Bulldeg – 30 kr";
                break;
            default:
                lblResult.Text = "Välj 1, 2 eller 3.";
                break;
        }
    }
}
```

**Why:**
- The value `choice` is written once; each `case` only supplies the constant to match.
- `break` ends the `switch`, so only the selected block runs.
- `default` catches 0, 4, 99 and anything else that is not on the menu.
- A case that runs code and then omits `break` does not compile — that rule prevents accidental fall-through.
- A range such as "1 to 3" would need `if`; `switch` only compares for equality.

## Exercise — build it yourself

1. Create `TrafficLight` with `txtColor`, `btnCheck` and `lblResult`.
2. Clean the input into `string color = txtColor.Text.Trim().ToUpper();`.
3. If `color` is empty, show `Skriv en färg.` and stop.
4. `switch` on `color`: `RÖD` or `RÖTT` gives `Stanna.`, `GUL` or `GULT` gives `Förbered dig.`, `GRÖN` or `GRÖNT` gives `Kör.` Anything else gives `Okänd färg.`
5. Test `" rött "`, `Gult`, `grönt` and `blå`.

## Solution — compare after you finish

| Control | Name | Properties |
|---|---|---|
| TextBox | `txtColor` | (default) |
| Button | `btnCheck` | `Text` = `Kontrollera` |
| Label | `lblResult` | `BorderStyle` = `Fixed3D` |

```csharp
private void btnCheck_Click(object sender, EventArgs e)
{
    // Switch on strings is case-sensitive, so clean first.
    string color = txtColor.Text.Trim().ToUpper();
    if (string.IsNullOrEmpty(color))
    {
        lblResult.Text = "Skriv en färg.";
    }
    else
    {
        switch (color)
        {
            // Two labels share one block: both spellings mean red.
            case "RÖD":
            case "RÖTT":
                lblResult.Text = "Stanna.";
                break;
            case "GUL":
            case "GULT":
                lblResult.Text = "Förbered dig.";
                break;
            case "GRÖN":
            case "GRÖNT":
                lblResult.Text = "Kör.";
                break;
            default:
                lblResult.Text = "Okänd färg.";
                break;
        }
    }
}
```

**Why:**
- `Trim().ToUpper()` makes `" rött "` and `RÖTT` reach the same label.
- Stacked `case` labels avoid duplicating the same `lblResult` line three times.
- Each block ends with `break`; there is no way to slide into the next colour.
- `default` handles `blå` and every other word without a crash.
- Empty input is rejected before the `switch`, because no label should match nothing.

## Check yourself

1. What runs when no `case` matches and there is no `default`?
2. Why can you not write `case points >= 90:`?

**Key:** 1. Nothing inside the `switch`; execution continues after its closing brace. 2. Case labels must be constants; `points >= 90` is a comparison, so use `if`/`else if` for ranges.

**Next:** `lessons/15-radio-check-list.md` — let the user pick from fixed options with the mouse.
