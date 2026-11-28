# 06 — Variables and types

**Goal:** Store a value in a named variable of the right type: `int`, `double`, `decimal`, `string`, or `bool`.

**Before this:** `lessons/05-events.md` — you can write a `Click` handler that runs when a button is pressed.

**Time:** 20–30 min.

---

## The idea

A **variable** is a named box in memory. You put a value in the box, and later you read it back by name. The **type** says what kind of value the box can hold — a whole number, a decimal number, text, or true/false. C# refuses to put a value of the wrong kind in the box, which is why you must choose the type when you create it.

You **declare** a variable once and **assign** to it as often as you like: `int age;` creates the box, `age = 34;` fills it, and `int score = 10;` does both at once. The `=` sign is **assignment**, not “is equal to” — “put the right side into the left side”. A variable that has never been assigned cannot be read; the compiler stops you with `CS0165: Use of unassigned local variable`.

| Type | Holds | Example |
|---|---|---|
| `int` | whole numbers | `int count = 5;` |
| `double` | measurements, science | `double length = 1.85;` |
| `decimal` | money — exact decimals | `decimal price = 19.95m;` |
| `string` | text | `string name = "Anna";` |
| `bool` | `true` or `false` | `bool isStudent = true;` |

Use `decimal` for money and prices. `double` is fine for lengths and weights, but it cannot store `0.1` exactly, so a cash register built on `double` drifts by tiny amounts. The `m` suffix marks a `decimal` literal; without it, `19.95` would be a `double`. `TextBox.Text` is always a `string`, and `Label.Text` only accepts a `string`, so every value can describe itself as text with `ToString()`.

## Type it

Designer: one `Form` with four labels (`lblName`, `lblAge`, `lblPrice`, `lblStudent`) and one button (`btnShow`, `Text = "Visa"`).

```csharp
using System;
using System.Windows.Forms;

namespace TypeDemo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnShow_Click(object sender, EventArgs e)
        {
            // Five boxes, five types. The literal on the right must fit the type.
            string name = "Anna";
            int age = 34;
            decimal price = 19.95m;   // m = decimal literal
            double height = 1.68;     // no suffix = double
            bool isStudent = true;
            // Label.Text wants a string, so numbers and bools describe themselves.
            lblName.Text = name;
            lblAge.Text = age.ToString();
            lblPrice.Text = price.ToString();
            lblStudent.Text = isStudent.ToString();
        }
    }
}
```

## Exercise — build it yourself

Build a small profile card. Work in a new WinForms project called `ProfileCard`.

1. Add these controls: `txtName`, `txtCity`, five output labels (`lblNameOut`, `lblCityOut`, `lblAgeOut`, `lblFeeOut`, `lblMemberOut`), and a button `btnShow` with `Text = "Visa profil"`. Double-click `btnShow` to create the `Click` handler.
2. Declare a `string` variable and copy `txtName.Text` into it. Do the same for the city with a second `string`.
3. Declare an `int` for age, a `decimal` for a monthly fee, and a `bool` for membership — with literals you choose.
4. Show each value in its own label. The two text values go straight in; the other three need `ToString()`.
5. Run it, type a name and a city, press the button. Then change the age literal to your own age and run again.

## Solution — compare after you finish

| Control | Type | Property to set |
|---|---|---|
| `txtName` | TextBox | — |
| `txtCity` | TextBox | — |
| `lblNameOut`, `lblCityOut`, `lblAgeOut`, `lblFeeOut`, `lblMemberOut` | Label | `Text = ""` |
| `btnShow` | Button | `Text = "Visa profil"` |

```csharp
using System;
using System.Windows.Forms;

namespace ProfileCard
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnShow_Click(object sender, EventArgs e)
        {
            // A TextBox always hands you a string, so these two are simply copies.
            string name = txtName.Text;
            string city = txtCity.Text;
            // These three are fixed for now; later lessons read them from input.
            int age = 34;
            decimal monthlyFee = 249.00m;
            bool isMember = true;
            // Label.Text is a string, so each non-string value converts itself.
            lblNameOut.Text = name;
            lblCityOut.Text = city;
            lblAgeOut.Text = age.ToString();
            lblFeeOut.Text = monthlyFee.ToString();
            lblMemberOut.Text = isMember.ToString();
        }
    }
}
```

**Why**

- The type comes first (`string name`), because C# needs to know the box's shape before it can store anything.
- `txtName.Text` needs no conversion: a TextBox already produces text.
- `age.ToString()` is required — C# will not silently squeeze an `int` into a `string` property.
- `19.95m` carries the `m` so the compiler treats it as `decimal`; a bare `19.95` would be a `double` and the assignment would fail.

## Check yourself

1. Which type would you choose for the price of a coffee, and why not `double`?
2. What happens if you write `int age;` and then `lblAgeOut.Text = age.ToString();` before assigning it?

**Key:** 1. `decimal`, because money must be exact; `double` is binary and cannot represent `0.1` exactly. 2. The code does not compile — `CS0165`, use of an unassigned local variable.

**Next:** `lessons/07-arithmetic.md` — add, subtract, multiply, divide, and find remainders with `+ - * / %`.
