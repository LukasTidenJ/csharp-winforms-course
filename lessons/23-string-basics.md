# 23 — String basics

**Goal:** Measure, cut, search, and replace text with `Length`, `Substring`, `IndexOf`, and `Replace`.

**Before this:** `lessons/22-files-dialogs.md`

**Time:** 20–30 min.

---

## The idea

A string is a row of characters with **positions** (also called indexes), and the first one is 0. In `"Hej"`, `H` is at 0, `e` at 1, and `j` at 2; the `Length` is 3, so the last position is always `Length - 1`. A space is a character like any other, and an empty string `""` has `Length` 0.

`Substring(start, length)` cuts out a piece: `start` is where to begin and `length` is **how many characters to take**, not where to stop. `"abcdef".Substring(1, 3)` is `"bcd"`. With only a start, `Substring(start)`, you get everything from that position to the end. If you ask for characters that do not exist, the method throws an exception, so check `Length` first.

`IndexOf(text)` returns the position of the first match, or **-1** when the text is not there. It never throws for a missing word, so `>= 0` (or `!= -1`) is the test before you cut. A second argument sets where the search starts, which is how you find the next occurrence.

`Replace(old, new)` returns a **new** string where every occurrence of `old` has become `new`. It is case-sensitive, and the original string is untouched — strings are immutable, so you must store or show the result.

## Type it

Create a form `Textverktyg` with a multiline `TextBox`, a button, and a label. Double-click the button and type the method.

| Control | Property | Value |
|---|---|---|
| `txtInput` | `Multiline` | `True` |
| `btnTest` | `Text` | `Testa` |
| `lblResult` | `BorderStyle` | `Fixed3D` |

```csharp
private void btnTest_Click(object sender, EventArgs e)
{
    string text = txtInput.Text;

    // Length counts characters; spaces count too
    string report = "Längd: " + text.Length + "\r\n";

    // Substring(start, length): ten characters, not "up to position 10"
    if (text.Length >= 10)
    {
        report += "Första 10: " + text.Substring(0, 10) + "\r\n";
    }

    // IndexOf: first position, or -1 when the word is missing
    int index = text.IndexOf("och");
    report += "Första 'och': " + index;

    lblResult.Text = report;
}
```

Type a sentence containing `och`, run, and press **Testa**. Then delete `och` and press again.

## Exercise — build it yourself

1. Keep `txtInput` and `lblResult`, remove `btnTest`, and add a `TextBox` `txtFind` and four buttons: `btnFirst`, `btnLast`, `btnCount`, `btnReplace`.
2. `btnFirst` shows the first ten characters; if the text is shorter, show all of it.
3. `btnLast` shows the last ten characters, using `Substring(text.Length - 10)`.
4. `btnCount` counts how many times the word in `txtFind` occurs: `IndexOf` once, then `IndexOf(word, index + word.Length)` in a `while` loop until you get -1.
5. `btnReplace` shows the text with every occurrence of the search word in capitals; the text box itself must stay unchanged. Test all buttons with an empty search box too.

## Solution — compare after you finish

The designer part, then the four handlers. Add a `TextBox` named `txtFind` too.

| Control | Text |
|---|---|
| `btnFirst` | `Första 10` |
| `btnLast` | `Sista 10` |
| `btnCount` | `Räkna` |
| `btnReplace` | `Versaler` |

```csharp
private void btnFirst_Click(object sender, EventArgs e)
{
    string text = txtInput.Text;
    if (text.Length <= 10) { lblResult.Text = text; return; }
    lblResult.Text = text.Substring(0, 10);
}

private void btnLast_Click(object sender, EventArgs e)
{
    string text = txtInput.Text;
    if (text.Length <= 10) { lblResult.Text = text; return; }
    lblResult.Text = text.Substring(text.Length - 10);   // start only: to the end
}

private void btnCount_Click(object sender, EventArgs e)
{
    string word = txtFind.Text;
    if (word == "") { lblResult.Text = "Skriv ett ord först."; return; }
    int count = 0;
    int index = txtInput.Text.IndexOf(word);
    while (index != -1)
    {
        count++;                                        // one more occurrence
        index = txtInput.Text.IndexOf(word, index + word.Length);
    }
    lblResult.Text = "Antal: " + count;
}

private void btnReplace_Click(object sender, EventArgs e)
{
    string word = txtFind.Text;
    if (word == "") { lblResult.Text = "Skriv ett ord först."; return; }
    lblResult.Text = txtInput.Text.Replace(word, word.ToUpper());
}
```

**Why**

- Positions are zero-based, so the last character sits at `Length - 1`; `Substring(text.Length - 10)` is therefore exactly the last ten.
- The second argument of `Substring` is a count, not an end position — the most common beginner mistake with this method.
- `text.Length <= 10` guards the cut; without it, a short string throws `ArgumentOutOfRangeException`.
- Starting the next search at `index + word.Length` moves past the word you just found, so the loop always ends.
- `Replace` returns a new string; showing it leaves `txtInput.Text` alone, which is why the box does not change.
- The empty-word guard matters: `IndexOf("")` returns 0, and the loop would search the same position forever.

## Check yourself

1. What does `"abcdef".Substring(1, 3)` return, and why?
2. What does `IndexOf` return when the text is missing, and why is that easier to handle than an exception?

**Key:** 1. `"bcd"` — start at position 1 and take 3 characters. 2. -1; you can test it with `!= -1` and choose another path without any error handling.

**Next:** `lessons/24-split-join.md` — cut a line into fields and put it back together.
