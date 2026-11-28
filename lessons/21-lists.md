# 21 — Lists and algorithms

**Goal:** you can keep a growing collection of values in a `List<T>`, add and remove items, sort it, and write the loops that compute sum, average, highest, lowest and a search.

**Before this:** `lessons/20-arrays.md`.

**Time:** 20–30 min.

---
## The idea
A `List<int>` is an array that grows and shrinks on its own. Create it empty with `new List<int>()` (add `using System.Collections.Generic;` at the top), then `Add` values and read `Count` — never a fixed size to choose and no unused slots to guard against.

Indexing works like an array: `scores[0]` is the first item, `scores.Count - 1` the last. `RemoveAt(i)` deletes by position, `Remove(20)` deletes the first 20, `Clear()` empties the list, and `Sort()` orders it smallest first, in place.

A ListBox does not watch the list. After every change, redraw it: `Items.Clear()`, then add each item again. Do not `Add` or `Remove` while a `foreach` is walking the list — the loop loses its place. The list has no built-in sum, average or maximum, so you write those loops; `Contains(20)` and `IndexOf(20)` answer search questions.
## Type it
Add a ListBox (`lstScores`), a Label (`lblResult`) and a Button (`btnShow`, `Text = "Visa"`). The button fills a list, sorts it and shows the count.
```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
namespace ListDemo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }
        private void btnShow_Click(object sender, EventArgs e)
        {
            List<int> scores = new List<int>();     // empty, grows on Add
            scores.Add(12);
            scores.Add(45);
            scores.Add(7);
            scores.Sort();                          // now 7, 12, 45
            foreach (int score in scores)
            {
                lstScores.Items.Add(score);
            }
            lblResult.Text = "Antal: " + scores.Count + "   45: " + scores.Contains(45);
        }
    }
}
```
## Exercise — build it yourself
1. New Windows Forms project `ScoreList`. Add `txtScore`, `btnAdd` (`Text = "Lägg till"`), `btnSort` (`Text = "Sortera"`), `btnStats` (`Text = "Statistik"`), `lstScores` and `lblResult`, plus the field `private List<int> scores = new List<int>();`.
2. Write `private void ShowScores()`: clear the list box, add every score with `foreach`, and show `"Antal: " + scores.Count` in the label.
3. In `btnAdd_Click`: parse 0–100 and refuse anything else, then `scores.Add(score)`, call `ShowScores()`, clear the text box. In `btnSort_Click`: call `scores.Sort()`, then `ShowScores()`.
4. In `btnStats_Click`: if the list is empty, say so and return; otherwise loop over `scores.Count`, compute sum, highest and lowest, then show sum, average (`F1`), max and min. Run: add 10, 20, 30 → Antal 3; Sortera keeps the order; Statistik → 60, 20,0, 30, 10. Add 5 → Antal 4, Statistik max 30, min 5.
## Solution — compare after you finish
| Control | Name | Properties |
|---|---|---|
| TextBox | `txtScore` | |
| Button | `btnAdd` | `Text = "Lägg till"` |
| Button | `btnSort` | `Text = "Sortera"` |
| Button | `btnStats` | `Text = "Statistik"` |
| ListBox | `lstScores` | |
| Label | `lblResult` | `Text = ""` |
```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
namespace ScoreList
{
    public partial class Form1 : Form
    {
        private List<int> scores = new List<int>();
        public Form1()
        {
            InitializeComponent();
        }
        // The ListBox does not watch the list: redraw after every change.
        private void ShowScores()
        {
            lstScores.Items.Clear();
            foreach (int score in scores)
            {
                lstScores.Items.Add(score);
            }
            lblResult.Text = "Antal: " + scores.Count;
        }
        private void btnAdd_Click(object sender, EventArgs e)
        {
            int score;
            if (!int.TryParse(txtScore.Text, out score) || score < 0 || score > 100)
            {
                lblResult.Text = "Ange ett heltal 0–100.";
                return;
            }
            scores.Add(score);              // no size check, no index to track
            ShowScores();
        }
        private void btnSort_Click(object sender, EventArgs e)
        {
            scores.Sort();                  // smallest first, in place
            ShowScores();
        }
        private void btnStats_Click(object sender, EventArgs e)
        {
            if (scores.Count == 0)
            {
                lblResult.Text = "Inga poäng ännu.";
                return;
            }
            int sum = 0, highest = scores[0], lowest = scores[0];
            for (int i = 0; i < scores.Count; i++)
            {
                sum += scores[i];
                if (scores[i] > highest) highest = scores[i];
                if (scores[i] < lowest) lowest = scores[i];
            }
            double average = (double)sum / scores.Count;
            lblResult.Text = "Summa: " + sum + "   Medel: " + average.ToString("F1") + "   Max: " + highest + "   Min: " + lowest;
        }
    }
}
```
**Why it is written this way**
- `Count` replaces the array's capacity-plus-used-slots pair; adding can never overflow.
- A ListBox keeps its own copy of the strings, so `ShowScores()` redraws it after each change.
- `scores.Sort()` rearranges the same list rather than returning a new one; the display is refreshed afterwards.
- `highest` and `lowest` start at `scores[0]`, which exists because of the empty check.
## Check yourself
1. Which method adds a value to a list, and which property tells you how many there are?
2. Why is the empty check needed before reading `scores[0]`?

**Key:** 1. `Add` and `Count`. 2. On an empty list `scores[0]` throws `ArgumentOutOfRangeException`.

**Next:** `lessons/22-files-dialogs.md` — keep scores after the program closes.
