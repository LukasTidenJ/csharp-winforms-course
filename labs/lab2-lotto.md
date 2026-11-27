# Lab 2 — Lotto

> **Do after:** `docs/05`–`docs/08`. **No deadline.** Pass/fail.
> **Optional book practice:** Ch 5 *Random Number Guessing Game* (p. 337), *Dice Simulator* (p. 337); Ch 7 *Charge Account Validation* (p. 469), *Slot Machine* (p. 471). Extra reps only — the lab spec is self-contained.
> **Docs:** `docs/05`–`docs/08`. Uses arrays, loops, validation, `Random`, methods, and one file. Do Lab 1 first if you have not wired a form yet.

---

## What you build

A Lotto simulator: the user enters **7 unique numbers between 1 and 35**, the program draws **7 unique numbers**, sorts both rows, and shows how many matched. Every played row is appended to a file so the history survives a restart.

```
┌─ Lotto ────────────────────────────────────────┐
│  Dina 7 tal (1–35):                            │
│  [ 3 ] [ 7 ] [ 12 ] [ 19 ] [ 24 ] [ 28 ] [ 35 ]│
│                                                │
│  [ Spela ]   [ Ny dragning ]   [ Rensa ]       │
│                                                │
│  Din rad:     3  7 12 19 24 28 35              │
│  Dragning:    7  9 12 20 24 31 35              │
│  Träffar: 4   (7, 12, 24, 35)                  │
│                                                │
│  Historik                                       │
│  ┌──────────────────────────────────────────┐  │
│  │ 3 träff  Din: 3 7 12 ...                │  │
│  └──────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

## Requirements

1. **Seven input fields.** Either seven `TextBox`es or one TextBox where the user types `3 7 12 19 24 28 35` (space/comma separated). Seven fields are easier to validate; one field is fewer controls. Pick one and say why in `README.txt`.
2. **Validation, all cases, Swedish messages:**
   - not a number → "Ange bara heltal."
   - outside 1–35 → "Talet måste vara mellan 1 och 35."
   - duplicate → "Du har redan valt 12."
   - fewer/more than 7 → cannot happen with seven fields; with one field, "Ange exakt 7 tal."
3. **Draw:** 7 **unique** numbers 1–35, in random order, then **sorted ascending** for display. Use a `Random` field created once (not inside the loop — see `docs/06`).
4. **Compare:** count matches; display the matched numbers. The count must be correct even with duplicates in the draw (there should be none) and with the user's row sorted differently.
5. **History file:** append one line per played row to `lottohistorik.txt` next to the `.exe` (`Application.StartupPath`). Load the file into the `ListBox` on `Form_Load`. Format: `din rad;dragning;antal träffar` (semicolon-separated; the numbers space-separated inside the fields). No timestamp — that would need `DateTime`, which is `docs/10`; this lab stays within `docs/05`–`docs/08`.
6. **New draw / play again** resets the result but keeps the history; **Rensa** clears inputs and result.
7. **Methods** (this is assessed — do not put everything in the button handler):
   ```csharp
   private bool ValidateRow(int[] row, out string error)
   private int[] DrawNumbers()
   private int CountMatches(int[] a, int[] b)
   private void AppendHistory(int[] user, int[] draw, int matches)
   private void LoadHistory()
   ```
8. **No crash** on empty, letters, `0`, `36`, duplicates, huge numbers, or a missing/corrupt history file (catch `IOException` and show a friendly message; the game must still run).
9. `AcceptButton` = Spela, sensible Tab order, `MaxLength = 2` on number fields.

## Build plan (2–3 h)

1. **Seven fields + parse into `int[7]`** (30 min): a helper `bool TryReadRow(out int[] row, out string error)`; test with letters, 0, 36, duplicates.
2. **Draw + sort** (30 min): `int[] draw = new int[7]`, loop with `do { n = _rng.Next(1, 36); } while (Array.IndexOf(draw, n, 0, i) != -1);` — or a `List<int>` with `Contains`. Sort with `Array.Sort`.
3. **Compare + display** (30 min): nested loops or `Array.IndexOf`; display both rows with `string.Join(" ", row)`.
4. **File append/load** (45 min): `StreamWriter(path, true)`, `File.ReadAllLines`, `Split(';')`; `try/catch` around both.
5. **Polish + monkey test** (30 min): messages, buttons disabled during a draw if you animate, reset, tab order.

### The one algorithm to get right

```csharp
private int[] DrawNumbers()
{
    int[] draw = new int[7];
    for (int i = 0; i < draw.Length; i++)
    {
        int n;
        do
        {
            n = _rng.Next(1, 36);              // 1..35, max exclusive
        } while (Array.IndexOf(draw, n, 0, i) != -1);   // search only filled slots
        draw[i] = n;
    }
    Array.Sort(draw);
    return draw;
}
```

`Array.IndexOf(draw, n, 0, i)` searches indices `0..i-1` — the filled part — so the not-yet-filled zeros do not count as duplicates. Searching the whole array also works **by accident** here: the unfilled slots are `0`, and `0` is never drawn. That is fragile reasoning; passing `i` as the count states the intent.

`Random.Next(1, 36)` returns 1–35. `Next(1, 35)` returns 1–34 — the classic off-by-one.

---

## Acceptance checklist

- [ ] Seven valid unique numbers → a draw with 7 unique numbers, both sorted
- [ ] Duplicate input rejected with a message naming the duplicate
- [ ] `0`, `36`, `-1`, `abc`, empty → specific Swedish messages, no crash
- [ ] Match count correct for 0, 1, and 7 matches (test by forcing the draw in debugger or a temporary "fusk" button you remove before hand-in)
- [ ] History line appended and reloaded after restart
- [ ] Corrupt/missing history file → message, program continues
- [ ] Spela twice in a row works (no stale state)
- [ ] File is created in `bin\Debug`, not in `Documents` (check the path in the message if unsure)

## Common failures

| Failure | Cause | Fix |
|---|---|---|
| Duplicates in the draw | `new Random()` inside the loop (same seed) or no duplicate check | one `Random` field; `do-while` + `IndexOf` |
| Always `0` matches | comparing strings (`"7" != "7 "`) or comparing unsorted arrays by index | compare values with `IndexOf`/nested loops |
| Numbers 1–34 only | `Next(1, 35)` | `Next(1, 36)` |
| History lost on restart | wrote with `CreateText` (overwrites) or wrong path | `new StreamWriter(path, true)`; `Application.StartupPath` |
| Crash on missing file | `ReadAllLines` without `try/catch` | catch `FileNotFoundException`/`IOException` |
| History shows `System.Int32[]` | `listBox.Items.Add(row)` | `string.Join(" ", row)` |
| User can type 3 digits | no `MaxLength` | `MaxLength = 2` (and still validate) |

## Stretch

- **Statistics:** after 20 plays, show how often each number 1–35 has been drawn (int array of size 36, Ch 7).
- **Simulated weeks:** a "Spela 10 veckor" button that draws 10 rows and reports the best match — uses loops + file append.
- **Colour the matches** in the history with `DrawItem` — optional, owner-draw is beyond the exam.

## Hand-in

`Lab2Lotto/` + `README.txt` (name, how to run, one field vs seven, known limitations). No report required.

Next: `labs/lab3-text-editor.md`.
