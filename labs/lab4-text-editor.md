# Lab 4 — Text editor

> **Do after:** lessons `22`–`25` (files/dialogs, string basics, Split/Join, StringBuilder). **No deadline.** Pass/fail.
> **Optional book practice:** Ch 8 *Word Counter* (p. 534), *Sentence Capitalizer* (p. 534), *Vowels and Consonants* (p. 535). Extra reps only — this lab is self-contained.
> **Docs:** the four lessons above, plus Lab 1 for form/event practice. No menus, timers, or second form are needed.

---

## What you build

A small Notepad with buttons: open a text file, edit it, save, save as, and show statistics. It must warn before throwing away unsaved text.

```
┌─ Enkel textredigerare ──────────────────────────┐
│ [ Öppna ] [ Spara ] [ Spara som ] [ Statistik ] │
│ ┌─────────────────────────────────────────────┐ │
│ │ Hej! Detta är en text.                      │ │
│ │ Den har två rader och några ord.            │ │
│ └─────────────────────────────────────────────┘ │
│ Rader: 2   Tecken: 45   Ord: 9   Vokaler: 14    │
│ [ Rensa ]                            [ Stäng ]  │
└─────────────────────────────────────────────────┘
```

## Requirements

1. `txtText`: `Multiline = true`, `ScrollBars = Vertical`, `AcceptsReturn = true`, fills the form (`Anchor` all sides), `Font = Consolas 11`.
2. Buttons: `btnOpen`, `btnSave`, `btnSaveAs`, `btnStats`, `btnClear`, `btnClose`.
3. **Öppna** uses `OpenFileDialog` (`Filter = "Text files (*.txt)|*.txt|All files (*.*)|*.*"`). If the user cancels, do nothing. Read with `File.ReadAllText(path, Encoding.UTF8)` inside `try/catch`; show a Swedish error on `IOException`.
4. **Spara** writes to the current path. If there is no current path, it behaves like **Spara som**.
5. **Spara som** uses `SaveFileDialog`, writes UTF-8, and remembers the new path.
6. Track `_currentPath` and `_isDirty` as fields. The form title shows `*` while dirty: `"Textredigerare — " + name + " *"`.
7. **Before opening another file, clearing, or closing**, if `_isDirty`, ask `MessageBox.Show("Du har osparade ändringar. Spara först?", "Osparat", MessageBoxButtons.YesNo)`. Yes saves; No discards; if saving fails, do not discard.
8. **Statistik** shows lines, characters, words, and vowels (including `å`, `ä`, `ö`) in `lblStats`. Words use `Split` with `StringSplitOptions.RemoveEmptyEntries`; vowels are counted with a `foreach` over the text and a `switch`/`if`.
9. **Rensa** clears the text, path, dirty flag, and statistics, after the unsaved check.
10. **Stäng** runs the unsaved check, then `this.Close()`.
11. File errors must never crash the app. Show the path in the error message.
12. Tab order: text → buttons → close; `AcceptButton = btnSave` would be wrong here (Enter must insert a newline) — leave `AcceptButton` unset.

## Build order (2–3 h)

1. **Layout + dirty flag** (20 min): text box, buttons, stats label. Subscribe to `txtText.TextChanged` and set `_isDirty = true`; update the title.
2. **Open** (30 min): dialog, `ReadAllText`, assign `txtText.Text`, reset `_isDirty`, remember path. Test cancel, missing file, wrong encoding.
3. **Save / Save as** (30 min): `WriteAllText`, path handling, title update, error handling.
4. **Unsaved guard** (25 min): one `ConfirmDiscard()` method; call it from open/clear/close. Test Yes, No, and a save failure.
5. **Statistics** (30 min): lines = `txtText.Lines.Length`; chars = `TextLength`; words = split; vowels = loop. Handle empty text without dividing by zero.
6. **Monkey test** (20 min): empty file, huge file, only spaces, Swedish letters, cancel every dialog, open a read-only file, close with unsaved text.

## Starter shape

```csharp
private string _currentPath = "";
private bool _isDirty;

private void btnOpen_Click(object sender, EventArgs e)
{
    if (!ConfirmDiscard()) return;

    using (OpenFileDialog dialog = new OpenFileDialog())
    {
        dialog.Filter = "Text files (*.txt)|*.txt|All files (*.*)|*.*";
        if (dialog.ShowDialog() != DialogResult.OK) return;

        try
        {
            txtText.Text = File.ReadAllText(dialog.FileName, Encoding.UTF8);
            _currentPath = dialog.FileName;
            _isDirty = false;
            UpdateTitle();
        }
        catch (IOException ex)
        {
            MessageBox.Show("Kunde inte öppna filen:\n" + ex.Message);
        }
    }
}
```

## Acceptance

- [ ] Open a `.txt` file; text appears; title shows the file name.
- [ ] Edit; title shows `*`; Save removes `*`.
- [ ] Save As writes a new file; subsequent Save writes to the new path.
- [ ] Open/Clear/Close with unsaved text asks first; No discards, Yes saves.
- [ ] Cancel in Open/Save dialogs changes nothing.
- [ ] Statistics are correct for: empty text, one line, blank lines, `å ä ö`, punctuation.
- [ ] A missing/read-only file shows a Swedish message and the app survives.
- [ ] No crash when clicking every button twice, fast.
- [ ] No menu, timer, or second form in the code.

## Common failures

| Symptom | Cause | Fix |
|---|---|---|
| File content has `Ã¥` instead of `å` | wrong encoding | read/write with `Encoding.UTF8` |
| Save always asks for a path | `_currentPath` is a local variable | make it a field |
| `*` never disappears | `_isDirty` reset before/after wrong operation | reset only after a successful save/open |
| Unsaved prompt appears twice | guard called in both button and `FormClosing` | one `ConfirmDiscard()` used everywhere |
| Statistics count spaces as words | `Split(' ')` keeps empties | `RemoveEmptyEntries` |
| Crash on empty text | `Lines[0]` on an empty array | handle `TextLength == 0` first |
| App closes after a failed save | guard ignores the save result | return `false` if saving failed |

## Stretch

- **Find/replace** inline: `txtFind`, `txtReplace`, `btnReplaceAll`; use `Replace` and count replacements.
- **Recent files** in a `ListBox` (lessons 21–22).
- **Word frequency** with a `Dictionary<string,int>` after lesson 27.

## Hand-in

`Lab4TextEditor/` with `.sln` and project (no `bin/`, `obj/`), plus `README.txt`: name, how to run, what works, known limitations, and which encoding you used.

Next: `labs/lab5-store.md`.
