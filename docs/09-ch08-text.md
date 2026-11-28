# 09 — Ch 8: Text and strings

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Build Textverktyg; replace the `+=` report loop with a `StringBuilder`.
> **Optional book:** Ch 8 §8.1–8.7 (pp. 473–524). Skim §8.8–8.9 (pp. 525–528).
> **Time:** 2.5 h.
> **You are done when:** you can extract a substring by position, explain why `s.ToUpper()` alone changes nothing, and know when `StringBuilder` is the right tool.

---

## Chapter summary — read this first

This chapter works with text properly. If you remember one thing: **strings are immutable — every string method returns a new string and leaves the original alone.**

- **Create:** literals, `+` concatenation, `$"..."` interpolation, `@"..."` verbatim.
- **Inspect:** `Length`, `IndexOf`, `Contains`, `StartsWith`/`EndsWith`.
- **Cut:** `Substring(start, length)` — the second number is a length, not an end index.
- **Split/join:** `Split` turns text into an array; `Join` puts it back together.
- **Clean:** `Trim`, `ToUpper`, `ToLower`, `Replace`.
- **Chars:** `char.IsDigit`, `char.IsLetter`, `char.ToUpper`.
- **`StringBuilder`** is the mutable tool for many appends; use it instead of `+=` in a loop.
- **Chaining** works because each method returns a string: `text.Trim().ToUpper()`.

Read the sections, then build the Textverktyg exercise at the end.

---

## Creating strings

```csharp
string a = "Hej";                                   // literal
string b = "Rad 1\nRad 2";                          // \n newline, \t tab, \" quote, \\ backslash
string path = @"C:\Users\Anna\data.txt";            // verbatim: no escapes
string multi = @"Rad 1
Rad 2";                                             // verbatim can span lines

string name = "Anna";
int age = 25;
string msg = $"Hej {name}, du är {age} år.";         // interpolation (preferred)
string msg2 = string.Format("Hej {0}, du är {1} år.", name, age);
string msg3 = "Hej " + name + ", du är " + age + " år.";   // works, noisy
```

Interpolation formats inline: `$"{price:C}"`, `$"{ratio:P1}"`, `$"{total,10:N2}"` (width 10, right-aligned). It compiles to `string.Format`, so it is not slower in any way you can measure.

**Escapes you need:** `\n` newline, `\t` tab, `\"` quote inside a string, `\\` backslash, `\'` quote in a char. `Environment.NewLine` is `\r\n` on Windows; `"\n"` is enough for TextBox and most files.

---

## The methods that matter

```csharp
string s = "  Hello World  ";

s.Length                 // 15  (property, no parentheses)
s.Trim()                 // "Hello World"   both ends
s.TrimStart()            // "Hello World  "
s.ToUpper()              // "  HELLO WORLD  "
s.ToLower()              // "  hello world  "
s.Contains("World")      // true
s.StartsWith("  He")     // true
s.EndsWith("  ")         // true
s.IndexOf("o")           // 6   first 'o'; -1 if absent
s.LastIndexOf("o")       // 9   last 'o'
s.Substring(2, 5)        // "Hello"   start index 2, LENGTH 5
s.Substring(8)           // "World  " from index 8 to the end
s.Replace("World", "C#") // "  Hello C#  "   returns a NEW string
s.Remove(2)              // "  "  (from index 2 to end)
s.Insert(0, ">> ")       // ">>   Hello World  "
s.PadLeft(20)            // right-aligned in width 20
s.PadRight(20, '.')      // "  Hello World  ....."
s.Split(' ')             // { "", "", "Hello", "World", "", "" }
```

- **`Substring(start, length)`** — the second argument is a **length**, not an end index. `"abcdef".Substring(1, 3)` = `"bcd"`. Out-of-range → `ArgumentOutOfRangeException`.
- **`IndexOf` returns `−1`** when not found, never an exception. Always test `>= 0` before `Substring(index)`.
- **`Split` keeps empty entries by default** — that is why the example above has empty strings at the start and end. `string.Join(";", parts)` is the inverse.
- **`Replace` replaces all occurrences**, is case-sensitive, and returns a new string.
- **`Trim`** removes all whitespace (space, tab, newline) from both ends — the first thing to do to TextBox input.

**`char` helpers** (work on a single character):

```csharp
char c = '7';
char.IsDigit(c)        // true
char.IsLetter('ä')     // true
char.IsWhiteSpace(' ') // true
char.IsUpper('A')      // true
char.ToUpper('a')      // 'A'   returns char
```

Loop over characters with `foreach (char c in text)` or `text[i]`. `text[i]` returns a `char`; comparing it to `'a'` uses single quotes.

---

## Immutability — the rule behind half the traps

```csharp
string s = "hej";
s.ToUpper();                    // returns "HEJ", which is thrown away
Console.WriteLine(s);           // "hej"

s = s.ToUpper();                // correct: assign the result
```

A `string` never changes. Every method (`ToUpper`, `Replace`, `Trim`, `Substring`, `+`) **returns a new string**. Consequences:

- `s.Replace("a", "b");` as a statement does nothing.
- Building a string in a loop with `+=` creates a new string per iteration — O(n²) copying. Fine for 100 lines, bad for 100 000.
- Passing a string to a method and "changing" it inside does not affect the caller's variable (though the method can return the new one).
- `string` behaves like a value in assignment (`string b = a;` then `b = "x"` leaves `a` alone) even though it is a reference type. That is the "immutable reference type" exam answer.

---

## `StringBuilder` — mutable text

```csharp
using System.Text;                       // add at the top

StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++)
{
    sb.Append(i);
    sb.Append(", ");
}
sb.AppendLine("klar");
string result = sb.ToString();           // convert once, at the end

sb.Length        // current character count
sb.Clear();      // reuse
sb.Insert(0, ">");
sb.Replace("1", "ett");
```

Use `StringBuilder` when you append in a loop or build a large report. Use `string` for everything else. `+=` in a loop of 10 items is fine; in a loop of 10 000 it is the slowest line in the program.

---

## Method chaining

Because every string method returns a string, calls chain left to right:

```csharp
string clean = txtInput.Text.Trim().ToLower().Replace("  ", " ");
```

Read it as: trim, then lowercase, then collapse double spaces. If any step can fail (`Substring` on a short string), split the chain and guard with `if`.

---

## Tokenizing (the file-lab pattern)

```csharp
string line = "Anna;25;Göteborg";
string[] fields = line.Split(';');

if (fields.Length == 3)
{
    string name = fields[0].Trim();
    int age = int.Parse(fields[1]);
    string city = fields[2].Trim();
}
```

CSV with quotes and embedded separators needs a real parser — out of scope. For this course, `;` or `,` with no quoting is enough, and `fields.Length` must be checked before indexing (otherwise `IndexOutOfRangeException` on a malformed line).

---

## Lab 3 controls: Timer, MenuStrip, and the TextBox members you need

Lab 3 is a text editor. The string chapter gives you the text handling; this section gives you the three WinForms pieces the lab assumes but earlier chapters did not need.

### `Timer` — run code every 500 ms

A WinForms `Timer` is a **component**, not a visual control. It sits in the component tray below the form.

1. Toolbox → **Timer** → drag it onto the form. It appears below the form as `timer1`.
2. Properties: `(Name)` → `tmrStats`; `Interval` → `500` (milliseconds); `Enabled` → `False`.
3. Properties → ⚡ → double-click `Tick` to create the handler.

```csharp
private void tmrStats_Tick(object sender, EventArgs e)
{
    int chars = txtContent.Text.Length;
    int lines = txtContent.Lines.Length;
    lblStats.Text = $"{chars} tecken, {lines} rader";
}

private void btnStart_Click(object sender, EventArgs e)
{
    tmrStats.Start();          // same as Enabled = true
}

private void btnStop_Click(object sender, EventArgs e)
{
    tmrStats.Stop();           // same as Enabled = false
}
```

- `Interval` is in **milliseconds**; `500` = twice per second.
- `Start()`/`Stop()` are clearer than toggling `Enabled` in code. Both work.
- A `Tick` handler must be **fast**. Counting characters is fine; reading a 10 MB file every 500 ms is not. Do file I/O in the Open/Save handlers, not in `Tick`.
- Stop the timer in `FormClosing` if it is running (`tmrStats.Stop()`), otherwise it can keep firing while the form closes.
- This is **`System.Windows.Forms.Timer`**, not `System.Threading.Timer`. Use the Toolbox one for UI work; the threading timer runs on a background thread and cannot touch controls safely.

### `MenuStrip` — the menu bar

1. Toolbox → **MenuStrip** → drag onto the form. A menu bar appears at the top and `menuStrip1` appears in the tray.
2. Click “Type Here”, type `&Arkiv`, press Enter. The `&` marks the **mnemonic**: Alt+A opens Arkiv.
3. Under Arkiv, add `&Ny`, `&Öppna`, `Spara`, `Spara som`, `Avsluta`.
4. Double-click a menu item to create its `Click` handler — exactly like a button.

```csharp
private void mnuNew_Click(object sender, EventArgs e)
{
    txtContent.Clear();
    _currentPath = null;
    Text = "Textverktyg — ny fil";
}
```

- Menu items are `ToolStripMenuItem` objects; their `Text` is what the user sees, including `&`.
- `&A` is not shown as `&`; it underlines `A` and makes Alt+A work. To show a literal ampersand, write `&&`.
- Use `ShortcutKeys` in Properties for Ctrl+S/Ctrl+O; the designer writes the shortcut wiring.
- The same `Click` pattern as buttons: the designer subscribes, you write the body.

### TextBox members for a real editor

```csharp
txtContent.Multiline = true;          // set in Properties: Multiline = True
txtContent.ScrollBars = ScrollBars.Both;
txtContent.AcceptsReturn = true;      // Enter inserts a newline instead of clicking a button
txtContent.WordWrap = true;

string[] lines = txtContent.Lines;    // one string per line, no newline characters
int lineCount = lines.Length;
string firstLine = lines[0];

int totalChars = txtContent.TextLength; // number of characters (not bytes)

txtContent.Select(10, 5);             // select 5 characters starting at index 10
txtContent.ScrollToCaret();           // scroll so the caret/selection is visible
txtContent.SelectionStart = 0;
txtContent.SelectionLength = 0;       // move the caret without selecting
```

- `TextLength` is the character count; `Text.Length` gives the same number. Elsewhere `Length` is a property, so write `txtContent.TextLength` (no parentheses).
- `Lines` is a `string[]`; it is the easiest way to count/replace whole lines. `Text` includes the newline characters, `Lines` does not.
- `Select(start, length)` selects text; `ScrollToCaret()` makes that selection visible. `SelectionStart`/`SelectionLength` are the properties behind it.
- `Modified` becomes `true` when the user edits; Lab 3 uses a `_dirty` field instead so it can reset after saving.

### File APIs the editor should use

`File.ReadAllText` and `File.WriteAllText` are simpler than `StreamReader`/`StreamWriter` when you want the whole file at once:

```csharp
using System.IO;
using System.Text;

string text = File.ReadAllText(path, Encoding.UTF8);
File.WriteAllText(path, txtContent.Text, Encoding.UTF8);

// UTF-8 without a byte-order mark (what most editors expect):
Encoding utf8NoBom = new UTF8Encoding(false);
File.WriteAllText(path, txtContent.Text, utf8NoBom);
```

- `Encoding.UTF8` writes a BOM by default in some APIs; `new UTF8Encoding(false)` writes none. Either is readable by Notepad/VS Code; be consistent.
- `File.ReadAllText` throws `FileNotFoundException`, `IOException`, `UnauthorizedAccessException`; wrap Open/Save in `try`/`catch` and show a Swedish message.
- For line-by-line processing use `File.ReadAllLines` (`docs/08`) or `StreamReader` (`docs/06`). For a text editor, “whole file” is the right choice.

### Splitting on several separators

```csharp
char[] separators = new char[] { ' ', '\t', '\r', '\n' };
string[] words = txtContent.Text.Split(separators, StringSplitOptions.RemoveEmptyEntries);
int wordCount = words.Length;

string joined = string.Join(" ", words);       // inverse of Split
```

- `StringSplitOptions.RemoveEmptyEntries` drops empty pieces, so consecutive spaces/tabs/newlines do not create phantom words.
- `string.Join(separator, array)` puts the pieces back together with `separator` between them. Lab 2 and Lab 3 both use it.
- `Split` with no options keeps empty entries (see the table above).

---

## Traps

1. **`Substring(2, 5)` is start+length, not start+end.** `"abcdef".Substring(1, 3)` = `"bcd"`, not `"bcdef"`.
2. **`IndexOf` returns `−1`,** and `Substring(-1)` throws. Check first.
3. **Discarding the return value.** `s.Trim();` alone changes nothing.
4. **`==` on strings compares content** — true in C#, unlike Java. Case-sensitive.
5. **`ToUpper()` is culture-aware;** in Turkish `"i".ToUpper()` is `"İ"`. Irrelevant for the exam, relevant if you compare `"I"` in a Swedish app — use `StringComparison.OrdinalIgnoreCase`.
6. **`Split` keeps empties.** `"a;;b".Split(';')` has 3 elements, one empty.
7. **`Replace` is case-sensitive.** `"Hej".Replace("hej", "x")` does nothing.
8. **`char` vs `string`.** `'a'` is a char, `"a"` is a string; `char + char` is an `int` (code points added!), `string + char` concatenates.
9. **`Length` is a property.** `s.Length()` is `CS1061`.
10. **Modifying a string in a `foreach` over its characters** — no such thing; build a `StringBuilder` or a `char[]`.
11. **`StringBuilder` not imported.** `using System.Text;`.
12. **`null` strings.** `null.Length` → `NullReferenceException`; `string.IsNullOrEmpty(s)` checks safely.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| teckensträng | string | |
| tecken | character | `char` |
| delsträng | substring | |
| sammanfoga | concatenate | `+`, `Join` |
| interpolation | interpolation | `$"..."` |
| formatera | format | |
| trimma | trim | whitespace |
| ersätta | replace | |
| dela upp | split | |
| söka, hitta | search, find | `IndexOf` |
| förekomst | occurrence | |
| skiftlägeskänslig | case-sensitive | |
| skiftlägesokänslig | case-insensitive | |
| oföränderlig | immutable | |
| föränderlig | mutable | `StringBuilder` |
| bygga upp | build up | `Append` |
| radbrytning | line break | |
| citattecken | quotation mark | |


---

## Exercise — build it yourself

**Now build it.** Build "Textverktyg" — `txtInput` (multiline), `lblStats`, `btnAnalyse`.

- Count characters, words (`Split` with `RemoveEmptyEntries`), lines (`Split('\n')`).
- Longest word; most common first letter (use an `int[26]` array — one slot per letter).
- "Rensa" button: `Trim`, collapse spaces, capitalise the first letter of each sentence.
- Then replace `+=` with a `StringBuilder` in the report loop and note the difference in code clarity.

**Lab 3 (text editor)** comes after this chapter: open/save via dialogs, word count, find/replace, sentence capitalisation. Do the exercise, then start the lab's open/save skeleton. No deadline.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| TextBox | `txtInput` | `Multiline = true`, `ScrollBars = Vertical`, `AcceptsReturn = true` |
| Button | `btnAnalyse` | `Text = "Analysera"` |
| Button | `btnClean` | `Text = "Rensa"` |
| Label | `lblStats` | empty, tall |

### `Form1.cs`

```csharp
using System;
using System.Text;
using System.Windows.Forms;

namespace Textverktyg
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnAnalyse_Click(object sender, EventArgs e)
        {
            string text = txtInput.Text;

            if (text.Trim() == "")
            {
                lblStats.Text = "Skriv något först.";
                return;
            }

            // Split on all whitespace characters. RemoveEmptyEntries prevents
            // double spaces from producing empty "words".
            string[] words = text.Split(
                new char[] { ' ', '\t', '\r', '\n' },
                StringSplitOptions.RemoveEmptyEntries);

            // Normalise line endings before counting lines, so \r\n counts once.
            int lineCount = text.Replace("\r\n", "\n").Split('\n').Length;

            string longest = FindLongestWord(words);
            string common = MostCommonFirstLetter(words);

            // StringBuilder is used instead of += because the report has
            // several lines. It appends without creating a new string each time.
            StringBuilder report = new StringBuilder();
            report.AppendLine($"Tecken: {text.Length}");
            report.AppendLine($"Rader: {lineCount}");
            report.AppendLine($"Ord: {words.Length}");
            report.AppendLine($"Längsta ord: {longest}");
            report.AppendLine($"Vanligaste första bokstav: {common}");

            lblStats.Text = report.ToString();
        }

        private string FindLongestWord(string[] words)
        {
            string longest = "";

            foreach (string word in words)
            {
                // ">" keeps the first word on a tie. ">=" would keep the last.
                if (word.Length > longest.Length)
                    longest = word;
            }

            return longest;
        }

        private string MostCommonFirstLetter(string[] words)
        {
            // One slot per letter a–z. Index 0 = 'a', index 25 = 'z'.
            int[] counts = new int[26];

            foreach (string word in words)
            {
                if (word.Length == 0 || !char.IsLetter(word[0]))
                    continue;

                char first = char.ToLowerInvariant(word[0]);

                // 'a' has code 97. Subtract it to get an index 0–25.
                if (first >= 'a' && first <= 'z')
                    counts[first - 'a']++;
            }

            int bestIndex = 0;
            for (int i = 1; i < counts.Length; i++)
            {
                if (counts[i] > counts[bestIndex])
                    bestIndex = i;
            }

            char bestLetter = (char)('a' + bestIndex);
            return $"{bestLetter} ({counts[bestIndex]} ord)";
        }

        private void btnClean_Click(object sender, EventArgs e)
        {
            string[] words = txtInput.Text.Split(
                new char[] { ' ', '\t', '\r', '\n' },
                StringSplitOptions.RemoveEmptyEntries);

            // Join puts exactly one space between words, so runs of spaces
            // and stray newlines collapse to a single space.
            string joined = string.Join(" ", words);
            string cleaned = CapitalizeSentences(joined);

            txtInput.Text = cleaned;
            txtInput.Focus();
            txtInput.Select(cleaned.Length, 0);   // cursor at the end
        }

        private string CapitalizeSentences(string text)
        {
            StringBuilder result = new StringBuilder();
            bool startOfSentence = true;

            foreach (char c in text)
            {
                if (char.IsLetter(c))
                {
                    // Only the first letter of a sentence is uppercased.
                    result.Append(startOfSentence ? char.ToUpper(c) : c);
                    startOfSentence = false;
                }
                else
                {
                    result.Append(c);

                    // ".", "!" and "?" end a sentence, so the next letter
                    // starts a new one. A newline also starts fresh text.
                    if (c == '.' || c == '!' || c == '?' || c == '\n')
                        startOfSentence = true;
                }
            }

            return result.ToString();
        }
    }
}
```

### Why it is written this way

- `Split` needs a `char[]` when you pass several separators. `new char[] { ... }` is the explicit form; `StringSplitOptions.RemoveEmptyEntries` is what makes `"a  b"` two words, not three.
- `Replace("\r\n", "\n")` first means a Windows line ending counts as one line, not two.
- `FindLongestWord` returns `""` for an empty array, so the caller never indexes `words[0]` without checking.
- The `int[26]` counter uses the fact that `char` is a number underneath. `first - 'a'` maps `a`→0, `b`→1, and so on. The `if` guard skips punctuation and non-Latin letters instead of writing outside the array.
- `StringBuilder` is the right tool for a multi-line report. `report.AppendLine` appends text plus a newline without building a new string for every line.
- `CapitalizeSentences` tracks a **bool state** rather than looking backward at the previous character. That makes the rule explicit and handles the first letter naturally.
- `Select(cleaned.Length, 0)` puts the caret at the end. `Select(start, length)` with length 0 is a cursor move, not a selection.

---

## Exam check

1. Vad är resultatet av `"Programming".Substring(3, 4)`?
   a) `"gram"`  b) `"gra"`  c) `"gramm"`  d) `"rogram"`

2. Vad skrivs ut?

```csharp
string s = "abc";
s.ToUpper();
Console.WriteLine(s);
```

3. Vad returnerar `"banan".IndexOf("an")`? Och `"banan".IndexOf("xy")`?

4. Vad skrivs ut?

```csharp
string s = "a,b,,c";
string[] p = s.Split(',');
Console.WriteLine(p.Length);
```

5. Vilket är bäst att använda för att bygga en lång text i en loop, och varför?
   a) `string` med `+=`  b) `StringBuilder` med `Append`  c) `char[]`  d) `List<char>`

6. Vad gör `Trim()` och varför anropas den ofta på `TextBox.Text`?

7. Sant/falskt: `string` är en referenstyp, så `string b = a; b = "x";` ändrar även `a`.

---

### Key

1. **a.** Start index 3 (`g`), length 4 → `"gram"`.
2. `abc` — `ToUpper()` returned a new string that was discarded.
3. `1` (first `"an"` starts at index 1) and `−1`.
4. `4` — `{ "a", "b", "", "c" }`, empty entries kept.
5. **b.** `StringBuilder` mutates its buffer; `+=` allocates a new string per iteration.
6. Removes whitespace from both ends. Users type stray spaces; comparing or parsing `" 42 "` fails without trimming.
7. **False.** `string` is immutable: `b = "x"` reassigns only `b`. `a` is unchanged.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 8.1 Introduction | 473 | **Skim.** One page. |
| 8.2 String interpolation | 474–477 | **Read.** `$"{value:N2}"` replaces most concatenation. |
| 8.3 Working with characters | 478–487 | **Read.** `char.IsDigit`, `IsLetter`, `IsWhiteSpace`, `ToUpper`/`ToLower` on a char. |
| 8.4 Working with substrings | 488–494 | **Read twice.** `Substring(start, length)`, `IndexOf`, `LastIndexOf`, `−1`. |
| 8.5 Manipulating strings | 495–505 | **Read and type.** `Length`, `Trim`, `Replace`, `PadLeft`/`PadRight`, `Split`. |
| 8.6 The `StringBuilder` class | 506–513 | **Read.** Mutable text for loops. |
| 8.7 Tokenizing strings | 518–520 | **Read.** `Split` + `foreach`. |
| 8.8 Method chaining | 525–526 | **Skim.** Chaining is used everywhere. |
| 8.9 `String.Format` | 527–528 | **Skim.** Older formatting style; recognise it in exam code. |

Next: `docs/10` — Ch 9. `struct`, `enum`, `DateTime`, `Dictionary`, tuples: small types that make lab models readable.
