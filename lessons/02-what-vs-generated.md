# 02 — What Visual Studio generated

**Goal:** point at each file in the project and say what it does, and tell a build apart from a run.

**Before this:** `lessons/01-setup.md`.

**Time:** 20–30 min.

---

## The idea

A WinForms project is small. In **Solution Explorer**, click the arrow next to `Form1.cs` and you find:

- `Form1.cs` — **your** half of the form: the constructor and the code you write.
- `Form1.Designer.cs` — the **generated** half: it creates every control and sets every property you changed in the designer.
- `Program.cs` — the entry point; its `Main` method starts the application.
- `Form1.resx` — resources such as images. Empty for now.
- `HelloForm.csproj` — the project file: target framework, output type, which SDK to use.

`Form1.cs` and `Form1.Designer.cs` both say `partial class Form1`. **`partial`** means "one class, split across files". The compiler glues the halves together, so code in `Form1.cs` can use `lblMessage` even though the label is created in the other file.

**Build** turns source into `bin\Debug\net8.0-windows\HelloForm.exe` (the folder is `net10.0-windows` if you chose .NET 10). **Run** starts that `.exe`. Visual Studio rebuilds on F5, but an `.exe` you start from Explorer is a snapshot: edit code, forget to build, and you run yesterday's program.

The designer is a code generator with a picture on top. Every drag writes C# into `Form1.Designer.cs`. That is why you never edit that file by hand: the next designer change can overwrite you.

## Type it

1. Press **Ctrl+Shift+B**. In **Output** read `Build succeeded` and `0 Error(s)`.
2. Open the project folder in File Explorer and go to `bin\Debug\net8.0-windows\`. Find `HelloForm.exe`.
3. Double-click the `.exe`. The same window opens; close it.
4. In the designer, change `lblMessage.Text` to `Gammal text`.
5. Double-click the `.exe` again. It still says `Hej från C#!` — the file is the old build.
6. Press **F5**. Now it says `Gammal text`, because Visual Studio built first.

`Program.cs` is the whole startup, and it never changes:

```csharp
namespace HelloForm;

static class Program
{
    [STAThread]
    static void Main()
    {
        ApplicationConfiguration.Initialize();   // modern themes and text settings
        Application.Run(new Form1());            // create the form and start the program
    }
}
```

The generated half is ordinary C# — trimmed here to the label you added:

```csharp
partial class Form1
{
    private System.Windows.Forms.Label lblMessage;

    private void InitializeComponent()
    {
        this.lblMessage = new System.Windows.Forms.Label();
        this.lblMessage.Text = "Gammal text";     // written by the Properties window
        this.Controls.Add(this.lblMessage);       // the label belongs to this form
    }
}
```

## Exercise — build it yourself

1. Open `Form1.Designer.cs` and find the line that sets `lblMessage.Text`. Note the file name.
2. Open `Program.cs` and find `Main`. Which object does `Application.Run` receive?
3. In `Form1.cs`, delete the semicolon after `InitializeComponent();`. Build. Read the error, then put the semicolon back.
4. Change the form's title in the designer and watch the matching line change in `Form1.Designer.cs` — without typing any code there.

## Solution — compare after you finish

| File | Who writes it | What it holds |
|---|---|---|
| `Program.cs` | template | `Main`, the entry point |
| `Form1.cs` | you | constructor and the code you write |
| `Form1.Designer.cs` | designer | control creation, positions, properties |
| `Form1.resx` | template + designer | images and other resources |
| `HelloForm.csproj` | template | framework and build settings |

Step 1: the line lives in `Form1.Designer.cs`. Step 2: `Application.Run(new Form1())` receives a new `Form1` object. Step 3: the exact error is `CS1002: ; expected` — the file is normal C#, and punctuation still counts. Step 4: the title line changes to whatever you typed in the Properties window.

**Why it works**

- **`partial` makes two files one class.** The compiler merges them, so each half can use the other half's members.
- **The designer owns `Form1.Designer.cs`.** If you hand-edit it, the next drag can silently undo your change.
- **A build is a snapshot.** The `.exe` does not follow your source files; it is replaced only by the next build.
- **`Main` only starts the program.** After that, the program reacts to what the user does.
- **`bin` and `obj` are disposable.** Delete them when Visual Studio behaves strangely; the next build recreates them.
- **Build errors are cheaper than runtime errors.** They stop the program before a user can see anything.

## Check yourself

1. Which file contains `Main`, and what does it pass to `Application.Run`?
2. You edit `Form1.cs`, then double-click yesterday's `.exe` in `bin`. Do you see the change?

**Key:** 1. `Program.cs`; it passes `new Form1()`. 2. No — the `.exe` is the old build; press F5 or rebuild first.

**Next:** `lessons/03-form-label-button.md` — build a small window from three controls and their properties.
