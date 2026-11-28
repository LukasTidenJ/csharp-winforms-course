# 24 — Split and join

**Goal:** Cut a line of text into fields with `Split` and put fields back together with `Join`.

**Before this:** `lessons/23-string-basics.md`

**Time:** 20–30 min.

---

## The idea

`Split` cuts a string at a **separator** and returns a `string[]` with one element per piece. `"Anna;25;Lund".Split(';')` gives three elements: `"Anna"`, `"25"`, and `"Lund"`. The array's `Length` is the number of fields, and `parts[0]`, `parts[1]`, `parts[2]` are the fields themselves, in order.

By default nothing is thrown away. Two spaces in a row give an empty element, because `Split` reports every gap between separators. That is correct for data where an empty field means something, and wrong for counting words. `StringSplitOptions.RemoveEmptyEntries` removes the empty pieces, and a `char[]` of separators lets one call accept spaces, tabs, and line breaks at the same time.

`string.Join(separator, parts)` is the **inverse**: it puts the pieces back together with the separator between them, and only between them. You can reorder the array first, which is how a data row is rebuilt in a new shape.

`Split` and `Join` both return new strings; the original is unchanged. If you split on `;` and join on `;`, you get the original line back (apart from trimmed spaces).

## Type it

Create a form with a multiline box, a button, and a label; double-click the button.

| Control | Property | Value |
|---|---|---|
| `txtInput` | `Multiline` | `True` |
| `btnCount` | `Text` | `Räkna ord` |
| `lblResult` | `BorderStyle` | `Fixed3D` |

```csharp
private void btnCount_Click(object sender, EventArgs e)
{
    // Several separators can be given at once as a char array
    char[] separators = new char[] { ' ', '\t', '\r', '\n' };
    string[] words = txtInput.Text.Split(separators, StringSplitOptions.RemoveEmptyEntries);

    lblResult.Text = "Ord: " + words.Length + "\r\n";
    lblResult.Text += string.Join(" | ", words);   // Join is the reverse of Split
}
```

Type a few sentences with double spaces and blank lines, then press the button.

## Exercise — build it yourself

1. Add `btnParse` (`Text` = `Dela upp`) and `btnBuild` (`Text` = `Sätt ihop`) to the same form.
2. `btnParse` splits `txtInput.Text` on `';'` and shows the three fields on separate lines as `Namn: …`, `Ålder: …`, `Stad: …`. Use `Trim()` on each field.
3. If the array does not have exactly three elements, show `Skriv: namn;ålder;stad` and stop.
4. `btnBuild` splits the same text again and joins the fields in the order city, name, age with `" | "` between them.
5. Test with `Anna;25;Lund`, with spaces around the semicolons, and with a broken line such as `Anna;25`.
6. Test `Anna;;Lund` — the empty middle field is kept, and that is the point of the default behaviour.

## Solution — compare after you finish

The two new buttons, then the handlers.

| Control | Property | Value |
|---|---|---|
| `btnParse` | `Text` | `Dela upp` |
| `btnBuild` | `Text` | `Sätt ihop` |

```csharp
private void btnParse_Click(object sender, EventArgs e)
{
    string[] parts = txtInput.Text.Split(';');
    if (parts.Length != 3)
    {
        lblResult.Text = "Skriv: namn;ålder;stad";
        return;
    }
    lblResult.Text = "Namn: " + parts[0].Trim() + "\r\n";
    lblResult.Text += "Ålder: " + parts[1].Trim() + "\r\n";
    lblResult.Text += "Stad: " + parts[2].Trim();
}

private void btnBuild_Click(object sender, EventArgs e)
{
    string[] parts = txtInput.Text.Split(';');
    if (parts.Length != 3)
    {
        lblResult.Text = "Skriv: namn;ålder;stad";
        return;
    }
    // A new array in a new order, then Join puts the separator between items
    string[] reordered = new string[] { parts[2].Trim(), parts[0].Trim(), parts[1].Trim() };
    lblResult.Text = string.Join(" | ", reordered);
}
```

**Why**

- `Split` always returns an array, so `Length` is the field count and the same `for` and `foreach` you know work on it.
- The default keeps empty entries: `Anna;;Lund` has three fields with an empty middle, which matters when position means something.
- `RemoveEmptyEntries` is for words, not for records — using it on `Anna;;Lund` would silently shift the fields.
- A `char[]` separator lets one `Split` treat space, tab, and line break alike, so a whole paragraph becomes words.
- `Join` puts the separator only **between** items, never at the ends, which is why the result has no trailing `" | "`.
- `Trim()` on each field removes the spaces users type around separators, without touching spaces inside a field.
- The `parts.Length != 3` check runs before `parts[2]`; without it a short line throws `IndexOutOfRangeException`.

## Check yourself

1. What does `"a  b".Split(' ')` return, and how do you get only two elements?
2. What is `string.Join(";", parts)` the inverse of, and where does it place the separator?

**Key:** 1. Three elements — `"a"`, `""`, `"b"` — because the default keeps empties; add `StringSplitOptions.RemoveEmptyEntries` to get two. 2. It is the inverse of `Split(';')`; the separator goes between the elements only.

**Next:** `lessons/25-stringbuilder.md` — build long text efficiently and capitalise sentences.
