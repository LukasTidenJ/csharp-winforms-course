# 08 — Parse and TryParse

**Goal:** Convert the text a user typed into an `int` or `decimal`, and choose between `Parse` (crashes on bad input) and `TryParse` (reports failure instead).

**Before this:** `lessons/07-arithmetic.md` — you can calculate with numbers and join text.

**Time:** 20–30 min.

---

## The idea

`TextBox.Text` is always a `string`, even when the user types `42`. Arithmetic needs a number, so the text must be **converted**. `int.Parse` reads a whole number out of text; `decimal.Parse` reads a decimal number, which is what money needs.

```csharp
int number = int.Parse("42");        // 42
int bad = int.Parse("abc");          // throws FormatException at runtime
decimal price = decimal.Parse("19.95");
```

If the text is not a valid number, `Parse` **throws** a `FormatException`. That is a runtime error: the click handler stops, and unless something handles the exception, the program shows the “unhandled exception” dialog. An empty TextBox does the same — `""` is not a number.

`int.TryParse` does the same job without throwing. It returns `true` when the text was a number and `false` when it was not, and it writes the result into a variable you hand it with the `out` keyword:

```csharp
int number;                                    // declared here, empty
bool ok = int.TryParse(txtNumber.Text, out number);

// C# also lets you declare it in the call (the same thing, shorter):
bool ok2 = int.TryParse(txtNumber.Text, out int other);
```

When `TryParse` fails it still fills the variable — with `0` — and returns `false`. So the number alone cannot tell you whether the input was good; the `bool` can. Store that `bool` and show it while you are learning. `decimal.TryParse` works the same way and is the right choice for prices.

## Type it

Designer: one `Form` with `txtNumber`, `lblParsed`, and two buttons: `btnParse` (`Text = "Parse"`) and `btnTryParse` (`Text = "TryParse"`).

```csharp
using System;
using System.Windows.Forms;

namespace ParseDemo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnParse_Click(object sender, EventArgs e)
        {
            // If the box does not contain a whole number, this line throws.
            int number = int.Parse(txtNumber.Text);
            lblParsed.Text = number.ToString();
        }

        private void btnTryParse_Click(object sender, EventArgs e)
        {
            // Declare first, then let TryParse fill it in through "out".
            int number;
            bool ok = int.TryParse(txtNumber.Text, out number);

            // On failure number is 0, but ok is false — show both.
            lblParsed.Text = number.ToString() + " (ok: " + ok + ")";
        }
    }
}
```

Type `abc` and press **Parse**: the app stops with `FormatException`. Run again, type `abc`, press **TryParse**: the form keeps working and shows `0 (ok: False)`.

## Exercise — build it yourself

Build `SafeAdder`, a two-number adder that never crashes.

1. Create the project with `txtA`, `txtB`, `lblSum`, `lblOk`, and a button `btnAdd` (`Text = "Addera"`).
2. In the handler, declare `int a;` and `bool okA = int.TryParse(txtA.Text, out a);`.
3. Do the same for `b` with `okB`.
4. Add the two numbers and show the sum in `lblSum`.
5. Show both flags in `lblOk`, for example `"ok: True / False"`.
6. Run it: try `4` and `5`, then `4` and `abc`, then leave one box empty. Nothing should crash.

## Solution — compare after you finish

| Control | Type | Property to set |
|---|---|---|
| `txtA` | TextBox | — |
| `txtB` | TextBox | — |
| `lblSum` | Label | `Text = ""` |
| `lblOk` | Label | `Text = ""` |
| `btnAdd` | Button | `Text = "Addera"` |

```csharp
using System;
using System.Windows.Forms;

namespace SafeAdder
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnAdd_Click(object sender, EventArgs e)
        {
            // TryParse never throws: it returns true/false and fills the out variable.
            int a;
            bool okA = int.TryParse(txtA.Text, out a);

            int b;
            bool okB = int.TryParse(txtB.Text, out b);

            // A failed parse leaves 0, so the sum is still a number you can show.
            int sum = a + b;
            lblSum.Text = sum.ToString();

            // The flags are the honest answer about the input.
            lblOk.Text = "ok: " + okA + " / " + okB;
        }
    }
}
```

**Why**

- `TryParse` asks a yes/no question — “was this a number?” — and answers with a `bool` instead of an exception.
- The `out` variable must exist before the call (or be declared inside it), because the method writes into it rather than returning it.
- Both numbers are parsed before adding, so a failure in one box does not stop the other from being read.
- A failed `TryParse` gives `0`, which is why the sum looks plausible even when the input was nonsense — the flags are what tell the truth.
- Showing the flags is temporary scaffolding, but it makes a failed conversion visible while you learn.

## Check yourself

1. What does `int.Parse("12,5")` do, and why?
2. After `int.TryParse("abc", out int n)`, what are `n` and the return value?

**Key:** 1. It throws `FormatException`, because `12,5` with a comma is not an integer in the program's number format. 2. `n` is `0` and the return value is `false`.

**Next:** `lessons/09-formatting.md` — make numbers and money look right in labels.
