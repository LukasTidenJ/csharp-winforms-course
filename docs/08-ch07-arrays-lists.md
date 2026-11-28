# 08 — Ch 7: Arrays and lists

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 60 min. Build Statistik; prove that `List<int> copy = _numbers;` aliases the same list.
> **Optional book:** Ch 7 §7.1–7.9 (pp. 391–459). Skim §7.6; skip §7.10.
> **Time:** 3–4 h.
> **You are done when:** you can draw what `int[] b = a;` does to memory, find the largest value in an array of negatives, and choose `T[]` vs `List<T>` with a reason.

---

## Chapter summary — read this first

This chapter stores many values under one name. If you remember one thing: **an array has a fixed length; a `List<T>` can grow.**

- **Value vs reference:** `int` copies its value; an array/list variable holds a reference to the data.
- **Arrays** start at index `0`; the last index is `Length - 1`; a bad index throws `IndexOutOfRangeException`.
- **`foreach`** reads every element; it cannot replace elements in the collection.
- **Algorithms:** sum, average, max/min (start from `a[0]`), linear search, sorted check.
- **`Array.Sort`** sorts in place; **`BinarySearch`** only works on a sorted array.
- **2-D arrays** use `[row, col]`; `GetLength(0)` is rows, `GetLength(1)` is columns.
- **Jagged arrays** are arrays of arrays and can have different row lengths.
- **`List<T>`** has `Add`, `Remove`, `Count`, `IndexOf`; never remove while using `foreach`.

Read the sections, then build the Statistik exercise at the end.

---

## Value vs reference — the diagram you must be able to draw

```
VALUE TYPE                          REFERENCE TYPE
int x = 42;                         int[] a = {1, 2, 3};
┌───────────┐                       ┌───────────┐        ┌───┬───┬───┐
│  x │  42  │                       │  a │  ●──┼───────►│ 1 │ 2 │ 3 │
└───────────┘                       └───────────┘        └───┴───┴───┘
the variable IS the data            the variable holds an ARROW to the data
```

```csharp
int x = 42;
int y = x;          // copy of the value
y = 99;             // x is still 42

int[] a = { 1, 2, 3 };
int[] b = a;        // copy of the REFERENCE — a and b point to the SAME array
b[0] = 99;          // a[0] is now 99 too
```

This one behaviour explains: why a method can change your array's contents, why two forms accidentally share a list, and why `List<T> b = a` is not a backup. To copy an array: `int[] b = (int[])a.Clone();` or `new List<int>(a)`.

### Arrays and lists in methods

Because an array is a reference type, a method receives a copy of the **reference**, not a copy of the whole array. It can change the elements, and the caller sees those changes:

```csharp
private void Fill(int[] data)
{
    data[0] = 99;               // visible to caller: same array object
    data = new int[10];         // NOT visible: only the local reference changed
}

int[] nums = { 1, 2, 3 };
Fill(nums);
// nums[0] == 99, nums.Length == 3
```

Read that twice. The method can do `data[0] = 99` because `data` points at the caller's array. But `data = new int[10]` only repoints the local variable; the caller's `nums` still points at the original three-element array. The same rule applies to `List<T>` and to class objects.

The exam loves this distinction: **the object is shared; the variable is not.**

`string` is a reference type but **immutable** — every "modification" returns a new string, so it *behaves* like a value in assignments. That special case is Ch 8.

---

## Arrays

```csharp
// three equivalent ways
int[] numbers = new int[5];                 // 5 elements, all 0
int[] primes  = { 2, 3, 5, 7, 11 };         // size inferred
int[] scores  = new int[] { 90, 80, 70 };   // explicit

numbers[0] = 10;                            // 0-based: valid indexes 0..4
int last = numbers[numbers.Length - 1];     // last element

for (int i = 0; i < numbers.Length; i++)    // < Length, never <=
    numbers[i] = i * 2;

foreach (int n in numbers)                  // read-only iteration
    lst.Items.Add(n);
```

- **Fixed size.** `new int[5]` is five forever. You cannot append.
- **Default values:** numeric arrays `0`, `bool` `false`, `char` `'\0'`, reference arrays `null`.
- `Length` is a **property** (no parentheses) — `numbers.Length`, not `Length()`.
- An **uninitialised array variable** (`int[] a;` then `a[0] = 1;`) is `null` → `NullReferenceException`.
- Out-of-bounds read/write → **`IndexOutOfRangeException`** at runtime. `a[a.Length]` is the classic off-by-one.
- `foreach` gives you a copy of each element; assigning to the loop variable does not write back (`CS1656`).

**Array literals + `Split`** (used in every file lab):

```csharp
string line = "Anna;25;Göteborg";
string[] parts = line.Split(';');     // { "Anna", "25", "Göteborg" }
int age = int.Parse(parts[1]);
```

**Files ↔ arrays:**

> `File.ReadAllLines` and `File.WriteAllLines` live in `System.IO`. Add `using System.IO;` at the top of `Form1.cs` (same rule as `docs/06`), otherwise you get `CS0246`.

```csharp
string[] lines = File.ReadAllLines("data.txt");      // whole file, one call
File.WriteAllLines("out.txt", lines);                // array → file
```

Both throw `FileNotFoundException` / `IOException` — guard or catch.

---

## The algorithms you must be able to write

Every snippet below assumes a real array named `a` and, for the search, a value named `target`:

```csharp
int[] a = { 3, 7, 1, 9, 4 };
int target = 7;
```

```csharp
// sum and average
int sum = 0;
for (int i = 0; i < a.Length; i++) sum += a[i];
double avg = (double)sum / a.Length;          // cast, or integer division bites

// max — initialise with the FIRST element, not 0
int max = a[0];
for (int i = 1; i < a.Length; i++)
    if (a[i] > max) max = a[i];

// min — same with <
int min = a[0];

// linear search
int found = -1;
for (int i = 0; i < a.Length; i++)
    if (a[i] == target) { found = i; break; }

// is the array sorted?
bool sorted = true;
for (int i = 1; i < a.Length; i++)
    if (a[i] < a[i - 1]) { sorted = false; break; }
```

**Why `max = a[0]` and not `0`?** With `{-5, -2, -9}` the answer is `−2`; starting at `0` returns `0`, which is not even in the array. If the array can be empty, check `Length == 0` first and define a result.

**Sorting and searching built in:**

```csharp
Array.Sort(a);                       // ascending, in place
Array.Reverse(a);                    // descending after Sort
int idx = Array.BinarySearch(a, 7);  // requires SORTED; negative if absent
int first = Array.IndexOf(a, 7);     // -1 if absent; works on UNSORTED arrays
bool has = first != -1;

// Search only the already-filled part: start at 0, check i elements
int inFilledPart = Array.IndexOf(a, 7, 0, i);
```

- `Array.IndexOf(array, value)` is the linear search built in. It returns `−1` when absent.
- The 4-argument overload is `Array.IndexOf(array, value, startIndex, count)`. Lab 2 uses it to search only `draw[0..i-1]` while the rest of the array is still zero.
- `Array.BinarySearch` needs a sorted array; `IndexOf` does not. When in doubt, use `IndexOf`.
- `string.Join(" ", words)` is the inverse of `Split`; it also works on an `int[]` (`string.Join(" ", draw)`), which is how Lab 2 displays a row.

Selection sort and binary search are in the book to teach the *idea*; in real code use `Array.Sort` / `List.Sort`. Exam may ask: "vilket krav har binär sökning?" → array must be sorted. "Vad är komplexiteten?" is beyond this course — don't chase it.

---

## Two-dimensional and jagged arrays

```csharp
int[,] grid = new int[3, 4];              // 3 rows, 4 columns, all 0
grid[1, 2] = 5;                           // row 1, column 2

for (int r = 0; r < grid.GetLength(0); r++)        // rows
    for (int c = 0; c < grid.GetLength(1); c++)    // columns
        sum += grid[r, c];

int[][] jagged = new int[3][];            // rows of different lengths
jagged[0] = new int[] { 1, 2 };
jagged[1] = new int[] { 3, 4, 5, 6 };
jagged[2] = new int[] { 7 };
```

- `grid.Length` = **total** elements (12), not rows. Use `GetLength(0)` / `GetLength(1)`.
- `grid[1, 2]` is `[row, column]`. Nested `for` with `r` outer, `c` inner matches memory order and printing order.
- Declare the loop variables and accumulator before the nested loop:
  ```csharp
  int[,] grid = new int[3, 4];
  int sum = 0;
  for (int r = 0; r < grid.GetLength(0); r++)
      for (int c = 0; c < grid.GetLength(1); c++)
          sum += grid[r, c];
  ```
  `grid.Length` is **12** (total cells); `grid.GetLength(0)` is **3** rows and `grid.GetLength(1)` is **4** columns. Mixing these up is an exam favourite.
- Jagged `[][]`: each row is its own array; `jagged[1].Length` may differ from `jagged[0].Length`.

---

## `List<T>`

`List<T>` is a **generic** class: the `<T>` is a placeholder for the type of item you want to store. `List<int>` stores `int`s, `List<string>` stores strings, `List<Product>` stores `Product` objects once you write that class in `docs/11`. You choose the type when you create the list; the list then gives you type-safe `Add`, indexing, and `Count`.

```csharp
List<int> numbers = new List<int>();      // empty, grows as needed
numbers.Add(10);
numbers.Add(20);
numbers.Insert(0, 5);                     // {5, 10, 20}
numbers.Remove(10);                       // by value, first match
numbers.RemoveAt(0);                      // by index
bool has = numbers.Contains(20);
int idx = numbers.IndexOf(20);            // -1 if absent
numbers.Sort();
numbers.Clear();

for (int i = 0; i < numbers.Count; i++)   // Count, not Length
    lst.Items.Add(numbers[i]);

foreach (int n in numbers)
    lst.Items.Add(n);
```

| | `T[]` array | `List<T>` |
|---|---|---|
| Size | fixed at creation | grows/shrinks |
| Size property | `Length` | `Count` |
| Add/remove | ❌ | ✅ `Add`, `Remove`, `Insert`, `RemoveAt` |
| Indexing | `a[i]` | `list[i]` |
| Default | `null` until `new` | `null` until `new` |
| Best for | fixed-size data, 2-D grids, performance | almost everything in labs |

**Both are reference types.** `List<int> b = a;` aliases. `new List<int>(a)` copies.

`List<T>` lives in `System.Collections.Generic` — add `using System.Collections.Generic;` at the top (the WinForms template already includes it).

**Refresh a ListBox after changing a list:** WinForms does not watch your `List<T>`. `Items.Clear()` and re-add the current contents:

```csharp
lstNumbers.Items.Clear();
for (int i = 0; i < numbers.Count; i++)
    lstNumbers.Items.Add(numbers[i]);
```

Do this after `Add`, `Remove`, `Sort`, or any change the user must see.

**Never modify a collection inside `foreach`** (`InvalidOperationException: Collection was modified`). Iterate backwards with a `for` if you must remove:

```csharp
for (int i = list.Count - 1; i >= 0; i--)
    if (list[i] < 0) list.RemoveAt(i);
```

---

## Traps

1. **`<=` in an array loop.** `for (i = 0; i <= a.Length; i++)` → `IndexOutOfRangeException` on the last iteration.
2. **`a.Length()`** — it is a property, no parentheses (`CS1061`).
3. **Aliasing.** `int[] b = a;` then `b[0] = …` changes `a`. Not a copy.
4. **`new int[5]` is not "empty"** — five zeroes. `Length == 5` immediately.
5. **Uninitialised array variable.** `int[] a; a[0] = 1;` → `NullReferenceException`, not index error.
6. **`max = 0`** fails on all-negative arrays. Start from `a[0]`.
7. **Integer average.** `sum / a.Length` is integer division; cast one side to `double`.
8. **Binary search on unsorted data** returns garbage (may be negative). Sort first.
9. **`grid.Length` for rows** — it is rows × columns. `GetLength(0)`.
10. **`List<T>` not created.** `List<int> l; l.Add(1);` → `NullReferenceException`. `new List<int>()`.
11. **`RemoveAt` vs `Remove`.** Index vs value. `Remove(2)` removes the *value* 2, not the element at index 2.
12. **Modifying inside `foreach`** → `InvalidOperationException`.
13. **`foreach` variable assignment** → compile error; it is read-only.
14. **`List<string>` holds references to strings; sorting is alphabetical by default**, but culture affects `å ä ö` ordering. `StringComparer.Ordinal` for code-point order.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| fält, array | array | the book says "array"; Swedish exams often "fält" |
| element | element | |
| index, plats | index, position | 0-based |
| storlek, längd | size, length | `Length` |
| värdetyp | value type | |
| referenstyp | reference type | |
| referens | reference | the arrow |
| kopiera | copy | deep vs reference |
| tilldela | assign | |
| tvådimensionell | two-dimensional | `[,]` |
| taggig array | jagged array | `[][]` |
| rad, kolumn | row, column | |
| samling | collection | `List<T>` |
| lista | list | |
| lägga till | add | |
| ta bort | remove | |
| sortera | sort | |
| söka | search | |
| binär sökning | binary search | requires sorted |
| linjär sökning | linear search | |
| utanför gränserna | out of bounds | |


---

## Exercise — build it yourself

**Now build it.** Build "Statistik" — `txtInput`, `btnAdd`, `lstNumbers`, `lblStats`, `btnClear`.

- `List<int> _numbers` as a **field**.
- Add: `TryParse`, reject duplicates if you like, add and refresh the list.
- Stats: count, sum, average (`double`), min, max, sorted copy (`new List<int>(_numbers)` then `Sort()`).
- Clear: `_numbers.Clear()` **and** `lstNumbers.Items.Clear()` — two different collections.
- Then prove aliasing: add `List<int> copy = _numbers; copy.Add(999);` and refresh only `_numbers`. Explain why 999 appears.

**Lab 2 (Lotto)** comes after this chapter: 7 unique numbers from 1–35, sorted display, a `List<int>` of draws, and duplicate rejection. This chapter is the whole lab — do the lab instead of more exercises. No deadline.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| TextBox | `txtInput` | one whole number |
| Button | `btnAdd` | `Text = "Lägg till"` |
| ListBox | `lstNumbers` | empty |
| Label | `lblStats` | empty, tall |
| Button | `btnClear` | `Text = "Rensa"` |
| Button | `btnAlias` | optional, `Text = "Alias-demo"` |

### `Form1.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace Statistik
{
    public partial class Form1 : Form
    {
        // The list is a field because it must survive between button clicks.
        // A local List inside the handler would be empty on the next click.
        private readonly List<int> _numbers = new List<int>();

        public Form1()
        {
            InitializeComponent();
        }

        private void btnAdd_Click(object sender, EventArgs e)
        {
            // TryParse is the safe way to read a number from a TextBox.
            if (!int.TryParse(txtInput.Text, out int number))
            {
                MessageBox.Show("Ange ett heltal.");
                txtInput.Focus();
                txtInput.SelectAll();
                return;
            }

            _numbers.Add(number);
            RefreshList();
            UpdateStats();

            txtInput.Clear();
            txtInput.Focus();
        }

        private void RefreshList()
        {
            // The ListBox and the List are two different collections.
            // Clearing the List does not clear the ListBox by itself.
            lstNumbers.Items.Clear();

            // foreach reads the List in order. The display does not sort.
            foreach (int number in _numbers)
                lstNumbers.Items.Add(number);
        }

        private void UpdateStats()
        {
            if (_numbers.Count == 0)
            {
                lblStats.Text = "Inga tal ännu.";
                return;
            }

            int sum = 0;
            foreach (int number in _numbers)
                sum += number;

            // Average is a double because an average can have decimals.
            double average = (double)sum / _numbers.Count;

            // Start min and max from the first value, not from 0.
            // If all numbers are negative, starting at 0 would give a wrong max.
            int min = _numbers[0];
            int max = _numbers[0];

            foreach (int number in _numbers)
            {
                if (number < min) min = number;
                if (number > max) max = number;
            }

            // Sort a COPY. Sorting the field would change the user's order.
            List<int> sorted = new List<int>(_numbers);
            sorted.Sort();
            string sortedText = string.Join(", ", sorted);

            lblStats.Text =
                $"Antal: {_numbers.Count}\n" +
                $"Summa: {sum}\n" +
                $"Medel: {average:F2}\n" +
                $"Min: {min}\n" +
                $"Max: {max}\n" +
                $"Sorterat: {sortedText}";
        }

        private void btnClear_Click(object sender, EventArgs e)
        {
            // Two collections, two clears. This is the most common mistake.
            _numbers.Clear();
            lstNumbers.Items.Clear();
            lblStats.Text = "Inga tal ännu.";
            txtInput.Clear();
            txtInput.Focus();
        }

        private void btnAlias_Click(object sender, EventArgs e)
        {
            // This is NOT a copy. Both variables point to the same List object.
            List<int> copy = _numbers;
            copy.Add(999);

            // Refresh reads _numbers, but 999 appears because copy and _numbers
            // are the same object in memory.
            RefreshList();
            UpdateStats();

            MessageBox.Show(
                "999 syns i listan eftersom copy och _numbers är samma List<int>.\n" +
                "En riktig kopia skulle vara new List<int>(_numbers).");
        }
    }
}
```

### Why it is written this way

- `_numbers` is `readonly`: the field always points to the same `List<int>` object. `readonly` does **not** make the list immutable; `Add` and `Clear` still change its contents. It only prevents `_numbers = new List<int>()` later.
- `RefreshList` redraws the UI from the model. This “model → view” habit avoids trying to keep two collections in sync by hand.
- `UpdateStats` recomputes from scratch after every add. With five or ten numbers that is instant, and it removes a whole class of stale-total bugs.
- The average cast `(double)sum` happens **before** division. `sum / _numbers.Count` would be integer division and would throw away the decimals.
- `min`/`max` start at `_numbers[0]` because the list is known non-empty at that point. Starting at `0` is the classic all-negative bug.
- `new List<int>(_numbers)` invokes the **copy constructor**. It creates a new list with the same values. `List<int> copy = _numbers` only copies the reference.
- `string.Join(", ", sorted)` calls `ToString` on each int and puts the separator between them. It is shorter than a loop that builds a string with `+=`.

---

## Exam check

1. Vad skrivs ut?

```csharp
int[] a = { 1, 2, 3 };
int[] b = a;
b[1] = 99;
Console.WriteLine(a[1]);
```

2. Vilket undantag kastas av `int[] a = new int[3]; a[3] = 5;`?
   a) `NullReferenceException`  b) `IndexOutOfRangeException`  c) `ArgumentOutOfRangeException`  d) `FormatException`

3. Vad returnerar följande för `{ -5, -2, -9 }`?

```csharp
int max = 0;
foreach (int n in arr) if (n > max) max = n;
```

Vad borde det vara, och hur skriver man det rätt?

4. Hur många element har `int[,] g = new int[3, 4];` totalt, och vad är `g.Length`? Hur får man antalet rader?

5. Vilken egenskap används för antal element i en `List<int>` respektive en `int[]`?

6. Vad är skillnaden mellan `list.Remove(2)` och `list.RemoveAt(2)`?

7. Varför får man `InvalidOperationException` av att ta bort element i en `foreach`?

---

### Key

1. `99` — `b` and `a` reference the same array.
2. **b.** Index 3 is outside 0–2.
3. `0` — wrong, because all values are negative and `max` started at 0. Correct: `int max = arr[0];` then loop from index 1.
4. 12 total; `g.Length` is 12; rows = `g.GetLength(0)` = 3.
5. `Count` for `List<T>`, `Length` for arrays.
6. `Remove(2)` removes the first element whose **value** is 2; `RemoveAt(2)` removes the element at **index** 2 (the third).
7. `foreach` enumerates a live view; changing the collection invalidates the enumerator. Use a reverse `for` loop.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 7.1 Value types and reference types | 391–393 | **Read twice.** Two boxes, one arrow — the whole chapter in 3 pages. |
| 7.2 Array basics | 394–405 | **Read.** Declaration, initialisation, `Length`, loops, bounds. |
| 7.3 Files and arrays | 406–408 | **Read.** Load a file into an array; write an array to a file. |
| 7.4 Passing arrays to methods | 409–415 | **Read.** Reference semantics in practice. |
| 7.5 Useful array algorithms (sum, average, max/min, search) | 416–430 | **Read and type.** Max/min initialisation is exam bait. |
| 7.6 Selection sort, binary search, `Array.Sort` | 431–437 | **Skim.** Know what they do and their preconditions; you may call `Array.Sort`. |
| 7.7 Two-dimensional arrays | 438–447 | **Read.** `[,]`, `GetLength`, nested loops. |
| 7.8 Jagged arrays | 448 | **Skim.** `[][]`, rows of different lengths. |
| 7.9 `List<T>` | 449–459 | **Read.** The collection you will actually use in labs. |
| 7.10 `ImageList` | 460–472 | **Skip.** |

Next: `docs/09` — Ch 8, strings. The chapter that makes the text editor possible.
