# Lab 3 — Text editor

> **Do after:** `docs/06` and `docs/09`. **No deadline.** Pass/fail.
> **Optional book practice:** Ch 5 *Random Number File Writer/Reader* (p. 338); Ch 8 *Word Counter* (p. 534), *Sentence Capitalizer* (p. 534), *Vowels and Consonants* (p. 535). Extra reps only; the lab below is self-contained.
> **Docs:** `docs/06` (files, dialogs) and `docs/09` (strings, `StringBuilder`, tokenizing). The Lab 3 controls section in `docs/09` teaches every control this lab uses.

---

## What you build

A small Notepad: open, edit, save, and analyse text, with a dirty-state guard so nothing is lost silently.

```
┌─ Enkel textredigerare ──────────────────────────┐
│ Arkiv  Redigera  Verktyg  Hjälp                 │
│ ┌─────────────────────────────────────────────┐ │
│ │ Hej! Detta är en text.                      │ │
│ │ Den har två rader och några ord.            │ │
│ │                                             │ │
│ └─────────────────────────────────────────────┘ │
│ Rader: 2  Tecken: 58  Ord: 9  Vokaler: 16       │
│                                   [Ny] [Öppna]  │
│                                   [Spara] [Spara som] │
└─────────────────────────────────────────────────┘
```

## Requirements

1. **Editing surface:** a `TextBox` with `Multiline = true`, `ScrollBars = Vertical`, `AcceptsReturn = true`, `AcceptsTab = true`, docked/filled in the form.
2. **Menu** (`MenuStrip`): Arkiv → Ny, Öppna, Spara, Spara som, Avsluta; Redigera → Ångra, Klipp ut, Kopiera, Klistra in; Verktyg → Räkna om, Byt ut; Hjälp → Om. Mnemonics (`&Arkiv` etc.).
3. **Open:** `OpenFileDialog` with `Filter = "Textfiler (*.txt)|*.txt|Alla filer (*.*)|*.*"`; read with `File.ReadAllText(path)`; put it in the TextBox; remember the path; update the title.
4. **Save:** if a path is known, save silently; otherwise behave like **Spara som**. `SaveFileDialog`, `File.WriteAllText(path, txt.Text)`, `DefaultExt = "txt"`, `AddExtension = true`.
5. **Dirty state:**
   - Any change in the TextBox sets `_isDirty = true`; the title shows `*` (`"*Enkel textredigerare – fil.txt"`).
   - **Ny** and **Öppna** while dirty → `MessageBox` "Spara ändringar?" with `YesNoCancel`; `Yes` saves first, `Cancel` aborts the operation.
   - **Avsluta** and the form's `FormClosing` do the same. `e.Cancel = true` when the user cancels.
   - After a successful save, `_isDirty = false` and the `*` disappears.
6. **Statistics** (recomputed on a timer, on a button, or on `TextChanged` — a 500 ms `Timer` is the sane choice):
   - lines (`txt.Lines.Length`, but an empty box is 1 line — decide and document),
   - characters (`txt.TextLength`),
   - words: split on whitespace, remove empty entries (Ch 8 tokenizing),
   - vowels (a, e, i, o, u, å, ä, ö — case-insensitive, Swedish letters included).
7. **Find & replace:** a small inline panel in the same form with "Sök" and "Ersätt med", buttons **Sök nästa** and **Ersätt alla**; case-insensitive; report "Hittade 0 förekomster." when nothing matches; `Ersätt alla` must not loop forever when the replacement contains the search term. (A second form is the natural design once you have read `docs/11`; this lab stays within `docs/05`–`docs/09`, so an inline panel is the safer choice.)
8. **Encoding:** write and read **UTF-8** explicitly (`new UTF8Encoding(false)` or `File.ReadAllText(path, Encoding.UTF8)`), so å/ä/ö survive a round trip on a Swedish machine.
9. **Error handling:** unreadable file, read-only file, path that disappears → `try/catch (IOException)` + `MessageBox` with the file name; the editor keeps its current content.
10. **About:** `MessageBox.Show` with course, version, and your name.

## Build plan (3–4 h)

1. **Shell + menu + TextBox** (30 min): names `txtEditor`, `menuStrip1`, menu items with `&` mnemonics. Disable Ångra/Klipp ut/Kopiera/Klistra in if you do not implement them (a disabled menu item is better than a lying one).
2. **Open/Save/Save As** (60 min): three handlers + `_currentPath`; start with `File.ReadAllText`/`WriteAllText` and no dialogs, test with a file on disk, then add the dialogs.
3. **Dirty flag + FormClosing** (45 min): `_isDirty`, `TextChanged`, title update, `ConfirmDiscard()` helper returning `bool`:
   ```csharp
   private bool ConfirmDiscard()
   {
       if (!_isDirty) return true;
       DialogResult r = MessageBox.Show("Spara ändringar?", "Enkel textredigerare",
           MessageBoxButtons.YesNoCancel, MessageBoxIcon.Warning);
       if (r == DialogResult.Cancel) return false;
       if (r == DialogResult.Yes) return Save();     // Save returns false if the dialog was cancelled
       return true;
   }
   ```
   Use it in Ny, Öppna, Avsluta, `FormClosing` (`e.Cancel = !ConfirmDiscard();`).
4. **Statistics** (45 min): a `CountWords(string)` helper (split on `' ', '\t', '\r', '\n'` with `StringSplitOptions.RemoveEmptyEntries`), a `CountVowels` helper; a `Timer` at 500 ms updating four labels.
5. **Find & replace** (45 min): inline panel, `IndexOf(..., StringComparison.OrdinalIgnoreCase)`, `Select(start, length)` + `ScrollToCaret()`; `Replace` for all; count before/after to report.
6. **Monkey test + polish** (30 min): open a binary file (`.exe`) — should show a message, not garbage or a crash; cancel every dialog; close with unsaved changes three ways.

## Acceptance checklist

- [ ] Type, open, save, reopen → identical text, å/ä/ö intact
- [ ] Title shows the file name and `*` only when dirty
- [ ] Ny/Öppna/Avsluta with unsaved changes → Yes/No/Cancel all behave correctly (Yes saves, No discards, Cancel aborts)
- [ ] Cancel in Spara som → the operation that triggered it is aborted, text remains
- [ ] Stats correct on: empty document, one word, trailing spaces, blank lines, Swedish vowels
- [ ] Find next wraps or reports "Hittade 0"; replace all is finite and correct
- [ ] Opening a missing/locked/binary file → Swedish message, editor unchanged
- [ ] Closing the window with unsaved changes prompts exactly once
- [ ] No `File.ReadAllText` outside `try/catch`; no hardcoded path

## Common failures

| Failure | Cause | Fix |
|---|---|---|
| `*` never disappears | set `_isDirty = false` before `TextChanged` fires on programmatic load | set a `_loading` flag around `txt.Text = ...`, or clear the flag after assigning |
| Prompt appears twice on close | both Avsluta and `FormClosing` prompt | Avsluta calls `Close()`; only `FormClosing` prompts |
| å/ä/ö become `Ã¥` | wrote with default encoding, read as UTF-8 (or vice versa) | explicit UTF-8 both ways |
| `Ersätt alla` hangs | replacing `"a"` with `"aa"` in a `while` loop over the same text | use `string.Replace` once, or advance past the replacement |
| Word count includes empty strings | `Split(' ')` without `RemoveEmptyEntries` | `StringSplitOptions.RemoveEmptyEntries` |
| Stats update on every keystroke and flicker | `TextChanged` doing file I/O | Timer, and only string operations |
| Crash opening `.exe` | `ReadAllText` on binary, or no `try/catch` | catch `IOException`/`DecoderFallbackException`, message, keep content |
| `NullReferenceException` on `_currentPath` | comparing with `== ""` instead of `== null` | `string.IsNullOrEmpty(_currentPath)` |

## Stretch

- **Undo/redo** via `txtEditor.Undo()`/`Undo` menu (TextBox has one level) — cheap, do it.
- **Word frequency:** top 10 words with counts (`Dictionary<string,int>`, Ch 9) in a second form.
- **Sentence capitalizer:** a Verktyg item that uppercases the first letter after `. `, `! `, `? ` and lowercases the rest — the book's exercise, and a good string drill.
- **Recent files** (5 entries, persisted in a text file).

Do not implement syntax highlighting or a tabbed editor. Not worth the time before the exam.

## Hand-in

`Lab3TextEditor/` + `README.txt` (name, how to run, what is implemented, what is not, encoding choice). No report required.

Next: `labs/lab4-store.md` — the graded one.
