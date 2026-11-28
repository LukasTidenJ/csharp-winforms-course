# 26 — struct and DateTime

**Goal:** group a few related values in your own `struct`, and read, format and subtract dates with `DateTime` and `TimeSpan`.

**Before this:** `lessons/25-stringbuilder.md`

**Time:** 25–30 min.

---

## The idea

A **struct** is a small type you write yourself that bundles a few values. `WorkSession` below has two `DateTime` fields: when a work pass started and when it ended. A struct is a **value type**: assigning it copies every field, so the copy and the original are two separate boxes of data. You may also give the struct methods, and they read the fields of that particular value.

`DateTime` is itself a struct, and it is **immutable** — it never changes. `AddDays(1)` does not modify a date, it returns a **new** `DateTime`. `DateTime.Now` is the current date and time; `DateTime.MinValue` (0001-01-01) works as a "no value yet" marker. Subtract one `DateTime` from another and you get a **`TimeSpan`**, a duration: `TotalMinutes` is the whole length, `Minutes` only the minute part (0–59). Formats use patterns, so `now.ToString("HH:mm")` gives `"09:14"`.

## Type it

New Windows Forms project, .NET 8. Add `lblResult` (Label), `btnStart`, `btnStop`, `btnCopy` (Buttons with `Text` `"Start"`, `"Stopp"`, `"Kopiera"`). Then `Form1.cs`:

```csharp
using System;
using System.Windows.Forms;

namespace Tidrapport
{
    // A struct bundles related values and is copied as a whole.
    public struct WorkSession
    {
        public DateTime Start;                  // when the pass started
        public DateTime End;                    // MinValue until the pass stops

        public TimeSpan Length()
        {
            return End - Start;                 // DateTime - DateTime = TimeSpan
        }
    }

    public partial class Form1 : Form
    {
        private WorkSession session = new WorkSession();   // every field zeroed
        public Form1()
        {
            InitializeComponent();
        }
        private void btnStart_Click(object sender, EventArgs e)
        {
            session.Start = DateTime.Now;
            session.End = DateTime.MinValue;                // running again
            lblResult.Text = "Startad " + session.Start.ToString("HH:mm");
        }
        private void btnStop_Click(object sender, EventArgs e)
        {
            if (session.Start == DateTime.MinValue)
            {
                lblResult.Text = "Tryck Start först.";
                return;
            }
            session.End = DateTime.Now;
            TimeSpan length = session.Length();
            lblResult.Text = "Pass: " + length.TotalMinutes.ToString("F0") + " min";
        }
        private void btnCopy_Click(object sender, EventArgs e)
        {
            if (session.Start == DateTime.MinValue) { lblResult.Text = "Starta först."; return; }
            WorkSession copy = session;                     // COPIES both fields
            copy.Start = copy.Start.AddDays(-1);            // returns a NEW DateTime
            lblResult.Text = "Kopia " + copy.Start.ToString("HH:mm") +
                             ", original " + session.Start.ToString("HH:mm");
        }
    }
}
```

**Why**

- `WorkSession copy = session;` copies the data, so changing `copy.Start` leaves `session.Start` alone — the two values are independent.
- `copy.Start.AddDays(-1);` alone would do nothing; the result must be stored, because a `DateTime` cannot change.
- `TotalMinutes` is the full length (96.5), while `Minutes` would only be the minute part. Use `Total…` for lengths.
- In `Length()`, `End - Start` produces a new `TimeSpan`; the struct only reads its own fields, so any `WorkSession` can answer.

## Exercise — build it yourself

1. Add `txtStart`, `txtEnd` (TextBox), `btnCalc` (Button, `Text = "Räkna"`) and `lblMeeting` (Label).
2. In `btnCalc_Click`, read both boxes with `DateTime.TryParse`; if either fails, show `"Skriv tider som 09:00"` and return.
3. Subtract the two values and store the `TimeSpan`. If the end is before the start, show `"Sluttid före starttid"`.
4. Show the length as `"1 h 30 min"` using `length.Hours` and `length.Minutes`, and also as `"90 min"` with `TotalMinutes`.

## Solution — compare after you finish

| Name | Type | Properties |
|---|---|---|
| `txtStart` | TextBox | `Text = "09:00"` |
| `txtEnd` | TextBox | `Text = "10:30"` |
| `btnCalc` | Button | `Text = "Räkna"` |
| `lblMeeting` | Label | `Text = ""` |

```csharp
private void btnCalc_Click(object sender, EventArgs e)
{
    DateTime start, end;
    // TryParse accepts a time ("09:00") or a full date; it returns false, never throws.
    if (!DateTime.TryParse(txtStart.Text, out start) ||
        !DateTime.TryParse(txtEnd.Text, out end))
    {
        lblMeeting.Text = "Skriv tider som 09:00";
        return;
    }
    if (end < start) { lblMeeting.Text = "Sluttid före starttid"; return; }
    TimeSpan length = end - start;
    lblMeeting.Text = length.Hours + " h " + length.Minutes + " min  (" +
                      length.TotalMinutes.ToString("F0") + " min)";
}
```

**Why**

- Two `TryParse` calls joined with `||` short-circuit: a bad start time stops the second read from mattering.
- Checking `end < start` before subtracting avoids printing a negative duration.
- `length.Hours` and `length.Minutes` read like a clock; `TotalMinutes` is the plain sum.
- The `out` variables are declared once and filled by the call, so they work after the `if` too.

## Check yourself

1. `DateTime d = DateTime.Now; d.AddDays(1);` — what does `d` hold afterwards?
2. What is the difference between `span.Minutes` and `span.TotalMinutes`?

**Key:** 1. The same moment as before — the new date was thrown away. 2. `Minutes` is the minute component (0–59); `TotalMinutes` is the whole duration in minutes.

**Next:** `lessons/27-enum-dictionary.md` — give a fixed set of values names, and look values up by key.
