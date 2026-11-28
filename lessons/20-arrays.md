# 20 — Arrays

**Goal:** you can store many values of one type in an array, walk it with `for` and `foreach`, and stay inside its bounds.

**Before this:** `lessons/19-ref-out-scope.md`.

**Time:** 20–30 min.

---
## The idea
An array is one variable holding a fixed row of boxes, all of the same type. `int[] scores = new int[10];` creates ten `int` boxes, all 0. `int[] primes = { 2, 3, 5, 7 };` lets the size follow the values.
Indexes start at 0, so ten boxes are `scores[0]` … `scores[9]`. `Length` gives the size (no parentheses), and the last element is `scores[scores.Length - 1]`.

Use `for` when you need the position; use `foreach` to read every element once. The `foreach` variable is a copy, so assigning to it does not write back into the array.
The size is fixed: decide the capacity when you create it. An index outside 0…`Length - 1` throws `IndexOutOfRangeException` at runtime — `i <= Length` is the classic mistake. An array variable is a reference, so a method you pass it to can change its elements.
## Type it
Add a Button (`btnShow`, `Text = "Visa"`) and a Label (`lblResult`). The button sums six hard-coded numbers with `foreach`.

```csharp
using System;
using System.Windows.Forms;
namespace ArrayDemo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }
        private void btnShow_Click(object sender, EventArgs e)
        {
            int[] numbers = { 4, 8, 15, 16, 23, 42 };
            int sum = 0;
            foreach (int number in numbers)             // read every element
            {
                sum += number;
            }
            lblResult.Text = "Antal: " + numbers.Length + "   Summa: " + sum;
        }
    }
}
```
## Exercise — build it yourself
1. New Windows Forms project `ScoreBoard`. Add `txtScore`, `btnAdd` (`Text = "Lägg till"`), `btnShow` (`Text = "Visa"`), `lstScores` and `lblResult`.
2. Add the fields `private int[] scores = new int[10];` and `private int count = 0;` — `count` says how many slots are used.
3. In `btnAdd_Click`: if `count == scores.Length`, show "Listan är full." and return; otherwise parse 0–100, store at `scores[count]`, then `count++`.
4. In `btnShow_Click`: clear the list box; if empty, say so; else loop `for (int i = 0; i < count; i++)`, add `(i + 1) + ". " + scores[i]`, and compute sum and highest. Show sum, average (`F1`) and highest.
5. Run: 10, 20, 30 → sum 60, average 20,0, highest 30; add eight more and the eleventh is refused. Then change `i < count` to `i <= scores.Length` with ten scores, press Visa, read the exception, and change back.

## Solution — compare after you finish

| Control | Name | Properties |
|---|---|---|
| TextBox | `txtScore` | |
| Button | `btnAdd` | `Text = "Lägg till"` |
| Button | `btnShow` | `Text = "Visa"` |
| ListBox | `lstScores` | |
| Label | `lblResult` | `Text = ""` |

```csharp
using System;
using System.Windows.Forms;
namespace ScoreBoard
{
    public partial class Form1 : Form
    {
        // Room for ten scores; count is how many slots are in use.
        private int[] scores = new int[10];
        private int count = 0;
        public Form1()
        {
            InitializeComponent();
        }
        private void btnAdd_Click(object sender, EventArgs e)
        {
            if (count == scores.Length)             // no free slot left
            {
                lblResult.Text = "Listan är full.";
                return;
            }
            int score;
            if (!int.TryParse(txtScore.Text, out score) || score < 0 || score > 100)
            {
                lblResult.Text = "Ange ett heltal 0–100.";
                return;
            }
            scores[count] = score;                  // next free slot
            count++;
            lblResult.Text = "Tillagd: " + score;
            txtScore.Clear();
        }
        private void btnShow_Click(object sender, EventArgs e)
        {
            lstScores.Items.Clear();
            if (count == 0)
            {
                lblResult.Text = "Inga poäng ännu.";
                return;
            }
            int sum = 0;
            int highest = scores[0];
            for (int i = 0; i < count; i++)         // only the used slots
            {
                lstScores.Items.Add((i + 1) + ". " + scores[i]);
                sum += scores[i];
                if (scores[i] > highest)
                {
                    highest = scores[i];
                }
            }
            double average = (double)sum / count;
            lblResult.Text = "Summa: " + sum + "   Medel: " + average.ToString("F1") +
                "   Högsta: " + highest;
        }
    }
}
```
**Why it is written this way**
- `Length` is the capacity; `count` is what the user actually entered, so the show loop stops at `count`.
- Unused slots are still 0; looping to `Length` would invent zero scores and drag the average down.
- The capacity check comes before `scores[count] = score`; writing past the end throws `IndexOutOfRangeException`.
- A loop must stop before the limit, never at `<=` it: indexes start at 0, so the last valid one is one less.

## Check yourself
1. What are the valid indexes of `new int[5]`?
2. Why does the show loop stop at `count` instead of `scores.Length`?

**Key:** 1. 0–4. 2. Only the first `count` slots hold entered scores; the rest are still 0.

**Next:** `lessons/21-lists.md` — let the score list grow, shrink and sort itself.
