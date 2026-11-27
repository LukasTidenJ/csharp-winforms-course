# Lab 6 — StudyTracker (capstone, optional)

> **Do after:** `docs/10`–`docs/15`. **No deadline. Optional, but the best exam practice in the course.** This lab adds no new C# concepts: it makes you combine classes, a collection, files, LINQ, and a second form in one program.
> **Optional book practice:** Ch 10 *Employee Class* / *RetailItem Class*, Ch 11 *Playlist Application*, Ch 15 *Unique Words* / *Text File Analysis*. Extra reps only; the spec below is self-contained.

---

## What you build

A small study tracker:

- Add a course (name, credits, grade).
- See all courses in a `ListBox` or `DataGridView`.
- See summary statistics: number of courses, total credits, credit-weighted average grade.
- Filter by grade or by passing/failing.
- Save/load the list to `kurser.csv` next to the `.exe`.
- Open an **About/Statistics** form that shows the summary — a second form, opened with `ShowDialog()`.

This is the same shape as Lab 4, but smaller and focused on **LINQ over objects**. If you can build this without looking back at the book, you are ready for the exam's programming questions.

---

## Requirements

| # | Requirement |
|---|---|
| 1 | A `Course` class with private fields and validating properties: `Name` (non-empty), `Credits` (1–30), `Grade` (`A`–`F`). |
| 2 | A parameterized constructor `Course(string name, int credits, string grade)` and a parameterless constructor for the file loader. |
| 3 | `override string ToString()` returns e.g. `"Programmering 1, 30 p, B"`. |
| 4 | A `List<Course>` field in the form. The UI never edits the list directly; it calls `AddCourse`, `RemoveSelected`, `LoadFromFile`, `SaveToFile`. |
| 5 | Add validates input with `TryParse`; invalid input shows a Swedish `MessageBox` and does **not** throw. |
| 6 | The list displays in a `ListBox` (or a `DataGridView` if you prefer); selecting an item and pressing **Ta bort** removes it after a Yes/No confirmation. |
| 7 | **Statistik** shows: `Antal kurser`, `Totala poäng`, `Viktat medelbetyg` (A=5, B=4, C=3, D=2, E=1, F=0; weight by credits). Use LINQ `Count`, `Sum`, `Average`, or a single `Aggregate`-free loop — your choice, but the result must be correct for an empty list (show `0`, never divide by zero). |
| 8 | **Filtrera** has at least two modes: `Alla`, `Godkända` (not F), and `Toppbetyg` (A/B). Use `Where` and refresh the list; do not mutate the master list. |
| 9 | **Spara** writes `kurser.csv` with `Name;Credits;Grade`, UTF-8, `;` separator, `InvariantCulture` for numbers. **Öppna** reads it, skips malformed lines, and shows a count of loaded/skipped rows. |
| 10 | **Om** opens `AboutForm` with `ShowDialog()`; it shows the same statistics and a Close button with `DialogResult.OK`. |
| 11 | The form's `FormClosing` asks to save if there are unsaved changes (a `_dirty` flag). |
| 12 | No unhandled exception for: empty list, empty file, malformed line, cancel in Open dialog, duplicate course names, grade `F`, credits `0`/negative. |

---

## Build it in this order

1. **Model first.** `Course.cs`: fields, properties, constructor, `ToString`. Test it with three hard-coded objects in `Form1_Load` before building any UI.
2. **List and display.** `List<Course>` + `RefreshList()` that clears and re-adds `ToString()` values. Add a course from textboxes.
3. **Validation.** Move parsing into `TryAddCourse(...)`; every failure returns a Swedish message instead of throwing. Check the credits range **before** constructing:
   ```csharp
   if (credits < 1 || credits > 30)
       return "Poäng måste vara 1–30.";
   ```
   Validate the name (non-empty), the credits range, and the grade (`A`–`F`) **before** constructing. The model's `throw` is the last line of defence; the UI should not let invalid data reach it.
4. **Remove.** `RemoveSelected()` with `SelectedIndex == -1` guard and `MessageBox.Show(..., MessageBoxButtons.YesNo)`.
5. **Statistics.** Compute in one method `StudySummary BuildSummary()`; return a small `struct` or a tuple `(int count, int points, decimal average)`. Use `(count, points, average)` deconstruction. No division by zero.
6. **Filter.** Keep `_allCourses`; display `_visibleCourses` from a LINQ query. Never remove items from `_allCourses` when filtering.
7. **Files.** `SaveToFile`/`LoadFromFile` with `File.ReadAllLines`/`WriteAllLines`, `Split(';')`, `int.TryParse`, and a `_dirty` flag.
8. **Second form.** `AboutForm` with a constructor that accepts the summary values (or the list). `ShowDialog()` from the button.
9. **Close guard.** `FormClosing`: if `_dirty`, Yes → save, No → close, Cancel → `e.Cancel = true`.
10. **Test the acceptance list** below, then refactor names.

### Shape hints (not copy-paste)

```csharp
public class Course
{
    private string _name;
    private int _credits;
    private string _grade;

    public string Name
    {
        get { return _name; }
        set
        {
            if (value == null || value.Trim() == "")
                throw new ArgumentException("Namn krävs.");
            _name = value.Trim();
        }
    }

    public int Credits
    {
        get { return _credits; }
        set
        {
            if (value < 1 || value > 30)
                throw new ArgumentException("Poäng 1–30.");
            _credits = value;
        }
    }

    public string Grade
    {
        get { return _grade; }
        set
        {
            string g = (value ?? "").Trim().ToUpper();
            if (g != "A" && g != "B" && g != "C" && g != "D" && g != "E" && g != "F")
                throw new ArgumentException("Betyg A–F.");
            _grade = g;
        }
    }

    public Course(string name, int credits, string grade)
    {
        Name = name;
        Credits = credits;
        Grade = grade;
    }

    public Course() : this("Namnlös", 1, "F") { }

    public override string ToString()
    {
        return $"{Name}, {Credits} p, {Grade}";
    }
}
```

```csharp
// summary without LINQ (good first version)
int count = _allCourses.Count;
int points = 0;
int gradePoints = 0;
foreach (Course c in _allCourses)
{
    points += c.Credits;
    gradePoints += c.Credits * GradeValue(c.Grade);
}
decimal average = points == 0 ? 0 : (decimal)gradePoints / points;

// the same with LINQ (second version — compare readability)
int points2 = _allCourses.Sum(c => c.Credits);
decimal average2 = points2 == 0 ? 0 : _allCourses.Sum(c => c.Credits * GradeValue(c.Grade)) / (decimal)points2;
```

`GradeValue` is a `switch` on `string` returning `int`; unknown → 0. Do not use a `Dictionary` unless you want the extra practice.

---

## Acceptance test

- [ ] Add `Programmering 1`, 30 p, `B` → appears in the list, stats show 1 course / 30 p / 4.0.
- [ ] Add with empty name, credits `0`, credits `abc`, grade `Z` → each shows a Swedish message; list unchanged.
- [ ] Add two courses, select one, **Ta bort** → Yes removes only that one; No keeps it.
- [ ] **Ta bort** with nothing selected → friendly message, no exception.
- [ ] **Filtrera Godkända** hides an `F` course; **Alla** brings it back; the master list still has every course.
- [ ] **Statistik** with an empty list shows 0, not a crash.
- [ ] Save, close, reopen the app, **Öppna** → same courses; malformed line is skipped and reported.
- [ ] Cancel the Open dialog → no change, no exception.
- [ ] `Om` opens the second form modally; closing it returns to the main form.
- [ ] Edit, then close → Yes/No/Cancel behaves correctly; Cancel keeps the window open.
- [ ] å/ä/ö in a course name survives save → close → open.

---

## Report (half a page)

Answer in your own words:

1. Why is `Course` responsible for validating its own name/credits/grade, instead of the form?
2. Where did you use `Where`, `Sum`, and `Count`? What would the equivalent `foreach` look like?
3. Why does filtering use a second list instead of removing items from `_allCourses`?
4. What happens if the CSV has a line with two fields instead of three? Show the guard.
5. Which part would you change first if the app had to store 10,000 courses? (One paragraph; “database/index” is enough.)

---

## Stretch (only after acceptance)

- Store the data in LocalDB (`docs/14`) instead of CSV; keep the same UI and repository methods.
- Add an interface `ISaveable { string ToCsv(); }` implemented by `Course`; make the repository save any `List<ISaveable>`.
- Add a second filter that combines two conditions with `&&`, and one that uses `||`; test the difference.
- Write three unit-style checks as buttons: `TestEmptySummary`, `TestMalformedLine`, `TestFilterKeepsMaster`.

---

**Next:** `exam/mock-1.md`. The capstone is optional; the three mocks are not.
