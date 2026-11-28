# 25 — StringBuilder and capitalisation

**Goal:** Build long text without copying it on every line, and capitalise the start of every sentence.

**Before this:** `lessons/24-split-join.md`

**Time:** 20–30 min.

---

## The idea

A string never changes, so `text += "Rad " + i` creates a **new** string each time and copies everything added so far. Ten lines are fine; a few thousand lines mean copying millions of characters for a result you throw away. The fix is `StringBuilder`, a growable buffer you can change in place.

`StringBuilder` lives in `System.Text`, so the file needs `using System.Text;`. `Append` adds text or a single character at the end without copying the buffer, `AppendLine` adds text plus a line break, and `ToString()` turns the whole buffer into one ordinary string. Call `ToString()` once, at the end — calling it inside the loop gives back the copying you just avoided. `sb.Length` is the current character count, available without converting.

Capitalisation needs the opposite kind of work: many small changes, one character at a time. First `ToLower()` the whole text, then walk it with `foreach (char c in text)`. A `bool` flag, `startOfSentence`, says whether the next letter begins a sentence. It starts as `true`, and it becomes `true` again after `.`, `!`, or `?`; the first real letter you meet consumes it. `char.ToUpper(c)` uppercases a single character, and `char.IsWhiteSpace(c)` tells you to skip spaces and line breaks so the flag survives until the next word.

Appending character by character is exactly where `StringBuilder` earns its place: with `+=` each appended letter would copy the whole sentence so far.

## Type it

Create a form with a read-only output box and a button; double-click the button.

| Control | Property | Value |
|---|---|---|
| `txtOutput` | `Multiline` | `True` |
| `txtOutput` | `ReadOnly` | `True` |
| `btnBuild` | `Text` | `Bygg` |

```csharp
using System.Text;                    // StringBuilder lives here

private void btnBuild_Click(object sender, EventArgs e)
{
    StringBuilder sb = new StringBuilder();

    for (int i = 1; i <= 5; i++)
    {
        sb.Append("Rad ");
        sb.Append(i);
        sb.AppendLine(": exempel");
    }

    sb.AppendLine();
    sb.Append("Totalt ");
    sb.Append(sb.Length);             // current character count
    sb.Append(" tecken.");

    txtOutput.Text = sb.ToString();   // one string, once
}
```

Run it and compare the five lines with the total, which counts the line breaks too.

## Exercise — build it yourself

1. Rename the button to `btnFix` (`Text` = `Rätta`) and add `txtInput` (multiline) and `lblCount`.
2. Start the handler with `string text = txtInput.Text.ToLower();`, a `StringBuilder`, and `bool startOfSentence = true;`.
3. `foreach (char c in text)`: if `startOfSentence` is true and `c` is not whitespace, append `char.ToUpper(c)` and set the flag to `false`; otherwise append `c` unchanged.
4. After appending, if `c` is `.`, `!`, or `?`, set `startOfSentence = true` again.
5. Show the result in `txtOutput` and `sb.Length` in `lblCount`.
6. Test with `hej! vad heter du? jag heter anna.` and with a sentence split over two lines.

## Solution — compare after you finish

| Control | Property | Value |
|---|---|---|
| `txtInput` | `Multiline` | `True` |
| `btnFix` | `Text` | `Rätta` |
| `lblCount` | `Text` | (empty) |

```csharp
using System.Text;

private void btnFix_Click(object sender, EventArgs e)
{
    string text = txtInput.Text.ToLower();      // all lower first
    StringBuilder sb = new StringBuilder();
    bool startOfSentence = true;                // the very first letter

    foreach (char c in text)
    {
        if (startOfSentence && !char.IsWhiteSpace(c))
        {
            sb.Append(char.ToUpper(c));         // Å, Ä, Ö work too
            startOfSentence = false;            // the start is used up
        }
        else
        {
            sb.Append(c);                       // keep spaces and other letters
        }

        if (c == '.' || c == '!' || c == '?')
        {
            startOfSentence = true;             // next letter starts a sentence
        }
    }

    txtOutput.Text = sb.ToString();
    lblCount.Text = "Tecken: " + sb.Length;
}
```

**Why**

- `+=` copies the whole accumulated string on every iteration; a builder appends into spare capacity and only grows when it must.
- `ToString()` at the end creates one string; inside the loop it would throw the advantage away.
- Lower-casing first means only the sentence starts need fixing, instead of hunting capitals in the middle of words.
- The flag is the whole algorithm: it is true at the start and after `.`, `!`, `?`, and a real letter consumes it.
- Skipping whitespace keeps the flag alive across line breaks, so the first word on the next line is capitalised.
- `sb.Length` counts every appended character, including spaces and line breaks, and is available without converting.
- `char.ToUpper` handles `å`, `ä`, `ö` as well, because they are letters like any other.

## Check yourself

1. Why is `+=` in a long loop slower than `StringBuilder.Append`?
2. In the capitaliser, what sets `startOfSentence` back to `true`?

**Key:** 1. Every `+=` builds a new string and copies all previous characters, so the total work grows with the square of the length; `Append` writes into a buffer. 2. A `.`, `!`, or `?` after the character has been appended.

**Next:** `lessons/26-struct-datetime.md` — store a date and a time in a value type and format them.
