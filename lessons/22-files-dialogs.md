# 22 — Files and dialogs

**Goal:** Save the text in a `TextBox` to a `.txt` file and read it back with `StreamWriter`, `StreamReader`, and the Open and Save dialogs.

**Before this:** `lessons/21-lists.md`

**Time:** 20–30 min.

---

## The idea

A file is a named block of bytes on disk, and its **path** says where it lives: `C:\Users\Anna\Documents\anteckningar.txt` is the file `anteckningar.txt` in the folder `C:\Users\Anna\Documents`. The **extension** (`.txt`) is only a naming convention — it tells Windows which program to open the file with, not what the bytes mean. In a text file the bytes are characters, normally UTF-8, with a line break between rows.

A program started with F5 has its current folder in `bin\Debug\net8.0-windows` inside the project, so a relative path like `"anteckningar.txt"` ends up there where nobody will look. Let the user choose instead: `SaveFileDialog` asks where to write, `OpenFileDialog` asks what to read. Both have `ShowDialog()` — `DialogResult.OK` when the user accepts, `DialogResult.Cancel` otherwise — and `FileName`, the full path.

`StreamWriter` writes text. `Write` adds exactly the characters you pass; `WriteLine` adds them plus a line break. The writer holds an open file handle, so it must be closed: the `using (...)` **statement** calls `Dispose()` at the end of its block, even if an exception is thrown, which flushes the last bytes and releases the file. (It is not the `using` that imports a namespace.)

`StreamReader` reads the other way. `ReadLine()` returns the next line **without** its line break, and `null` when there are no more lines — that `null` is the normal stop signal, not an error. Both streams use `Encoding.UTF8` so that `å`, `ä`, `ö` survive the round trip.

A file operation can fail: the file may be locked, the folder may be missing, or the user may not have permission. `try/catch` keeps the program alive. Put the risky lines in `try`, and show a message in `catch (IOException ex)`; `ex.Message` explains what Windows reported.

For a small file, the shortcut is `File.ReadAllText(path, Encoding.UTF8)` (one string) and `File.WriteAllText(path, text, Encoding.UTF8)`. They open, read or write, and close for you, but they can still throw `IOException`, so the `try/catch` is still required.

## Type it

Create a form with these controls. Put the two `using` lines at the top of `Form1.cs`, then double-click each button and replace the generated body with the method shown.

| Control | Property | Value |
|---|---|---|
| `txtEditor` | `Multiline` | `True` |
| `txtEditor` | `ScrollBars` | `Vertical` |
| `txtEditor` | `Anchor` | `Top, Bottom, Left, Right` |
| `btnOpen` | `Text` | `Öppna` |
| `btnSave` | `Text` | `Spara` |

```csharp
using System.IO;      // StreamWriter, StreamReader
using System.Text;    // Encoding

private void btnSave_Click(object sender, EventArgs e)
{
    SaveFileDialog dialog = new SaveFileDialog();
    dialog.Filter = "Textfiler (*.txt)|*.txt|Alla filer (*.*)|*.*";
    dialog.DefaultExt = "txt";           // add .txt if the user forgets
    dialog.AddExtension = true;
    if (dialog.ShowDialog() != DialogResult.OK)
    {
        return;                          // Cancel: write nothing
    }
    // false = overwrite; UTF-8 keeps å ä ö intact
    using (StreamWriter writer = new StreamWriter(dialog.FileName, false, Encoding.UTF8))
    {
        writer.Write(txtEditor.Text);
    }
}

private void btnOpen_Click(object sender, EventArgs e)
{
    OpenFileDialog dialog = new OpenFileDialog();
    dialog.Filter = "Textfiler (*.txt)|*.txt|Alla filer (*.*)|*.*";
    if (dialog.ShowDialog() != DialogResult.OK)
    {
        return;
    }
    txtEditor.Clear();
    using (StreamReader reader = new StreamReader(dialog.FileName, Encoding.UTF8))
    {
        string line = reader.ReadLine();           // null at end of file
        while (line != null)
        {
            txtEditor.AppendText(line + "\r\n");   // ReadLine removed the break
            line = reader.ReadLine();
        }
    }
}
```

Type `Hej å ä ö` on two lines, save as `test.txt`, clear the box, open the file again.

## Exercise — build it yourself

1. Add a field: `private string currentPath = "";` — empty means "no file chosen yet".
2. In `btnSave_Click`: if `currentPath` is empty, show the `SaveFileDialog` and store `dialog.FileName`; otherwise skip the dialog and save to the remembered path.
3. After a successful save, set `this.Text = "Anteckningar — " + currentPath;`.
4. At the end of `btnOpen_Click`, set `currentPath` to the opened file and update the title the same way.
5. Test: save a file, change the text, press **Spara** again (no dialog), close, and open the file.

## Solution — compare after you finish

Only the changed parts are shown; everything else is as in **Type it**. Add these two lines at the end of `btnOpen_Click`: `currentPath = dialog.FileName;` and `this.Text = "Anteckningar — " + currentPath;`.

```csharp
// Form1.cs — field and handler inside the Form1 class
private string currentPath = "";      // survives between button clicks

private void btnSave_Click(object sender, EventArgs e)
{
    if (currentPath == "")            // first save: ask once
    {
        SaveFileDialog dialog = new SaveFileDialog();
        dialog.Filter = "Textfiler (*.txt)|*.txt|Alla filer (*.*)|*.*";
        dialog.DefaultExt = "txt";
        dialog.AddExtension = true;
        if (dialog.ShowDialog() != DialogResult.OK)
        {
            return;                   // Cancel: currentPath stays empty
        }
        currentPath = dialog.FileName;
    }
    using (StreamWriter writer = new StreamWriter(currentPath, false, Encoding.UTF8))
    {
        writer.Write(txtEditor.Text);
    }
    this.Text = "Anteckningar — " + currentPath;
}
```

**Why**

- `using (...)` closes the file even when something throws; without it, the last bytes can stay in the buffer and the file stays locked.
- `ReadLine()` returning `null` is a normal end-of-file signal, so the loop needs no line count.
- `ReadLine()` strips the line break, which is why the code puts `"\r\n"` back when filling the text box.
- Remembering `currentPath` makes **Spara** overwrite the same file; a **Spara som** button would always ask and then replace `currentPath`.
- UTF-8 on both sides is what keeps `å`, `ä`, `ö` readable in Notepad and in the program.

## Check yourself

1. What does `using (StreamWriter writer = ...) { ... }` guarantee when the block ends?
2. Why is `line != null` the right loop condition after `reader.ReadLine()`?

**Key:** 1. It calls `Dispose()`, which flushes buffered text and releases the file handle, even if an exception is thrown. 2. `ReadLine()` returns `null` when no lines remain, so the loop stops exactly at the end.

**Next:** `lessons/23-string-basics.md` — measure, cut, search, and replace inside a string.
