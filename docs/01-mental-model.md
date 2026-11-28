# 01 — Mental model: what is actually on your screen

**Goal:** you can point at every file Visual Studio generated and say what it does, and you understand the chain from your typed text to a running window. Everything later hangs on this chapter.

> **Read first:** §1–8. They explain what you are looking at and why the files exist.
> **Then do:** the 20-minute mini-project near the end — it proves the model on your own screen.

---

## Chapter summary — read this first

This file gives you the mental model for everything that follows. If you remember one thing: **the form you draw and the code that runs are the same object, seen at two different times.**

- **Three layers:** C# is the language, .NET is the platform/runtime, Visual Studio is the editor.
- **F5** builds your code and runs it; build errors stop it before the window appears.
- **`Program.Main`** is the entry point; `Application.Run(new Form1())` creates and shows the form.
- **Design time** is what the designer shows; **runtime** is what the user sees.
- **Generated code** (`Form1.Designer.cs`) is real C# written by the designer; **your code** (`Form1.cs`) is the part you edit.
- A **field** stores data; a **property** exposes data; a **method** does work.
- **Solution → project → files** is the nesting; the `.csproj` tells the build what kind of app this is.
- The designer runs `InitializeComponent()` first, so code in the constructor can overwrite designer values.

Read §1–8, then do the mini-project. §9 is the gate.

---

## 1. Three separate things people call "C#"

Beginners blur these together and then every error message is confusing. Keep them apart.

```
 ┌─────────────────────────────────────────────────────────────┐
 │  1. C#  — the LANGUAGE                                      │
 │     Syntax: if, for, class, int, try/catch.                 │
 │     It is just text. It does nothing on its own.            │
 └─────────────────────────────────────────────────────────────┘
                              │ compiled by csc (Roslyn)
                              ▼
 ┌─────────────────────────────────────────────────────────────┐
 │  2. .NET — the PLATFORM (runtime + library)                 │
 │     • CLR    : the engine that executes your program        │
 │     • BCL    : thousands of ready-made classes              │
 │               (Console, List<T>, File, HttpClient, ...)     │
 │     • WinForms : a BCL part that draws windows and controls │
 └─────────────────────────────────────────────────────────────┘
                              │
                              ▼
 ┌─────────────────────────────────────────────────────────────┐
 │  3. Visual Studio — the TOOL                                │
 │     Editor + designer + debugger. Optional.                 │
 │     It does not make your program work; it makes you faster.│
 └─────────────────────────────────────────────────────────────┘
```

So "C#.NET med Windows Forms" means: *write C# source, run it on the .NET runtime, and use WinForms classes from that runtime to draw the UI.*

---

## 2. What happens when you press F5

This is worth knowing precisely, because it explains why your program sometimes keeps running after the window closes, and why edits sometimes "don't take".

```
  Program.cs, Form1.cs, Form1.Designer.cs
              │
              │  (1) BUILD  — csc compiles .cs → .exe
              ▼
      HelloForm.exe        ← a file in bin\Debug
      contains IL (Intermediate Language), a half-compiled form
              │
              │  (2) START — the CLR loads the .exe
              ▼
      CLR reads IL and JIT-compiles each method to real
      machine code the first time it is called
              │
              │  (3) RUN — Main() executes
              ▼
      Application.Run(new Form1())  → the message loop:
      Windows sends messages ("mouse moved", "paint yourself",
      "key pressed"); WinForms translates each into a C# EVENT
      and calls your event handler, if you attached one.
```

Three consequences you will actually feel:

- **You must rebuild after editing.** The `.exe` is a snapshot. Editing `.cs` and not rebuilding means you run the old program. Visual Studio rebuilds automatically on F5, so this bites mainly when you launch the `.exe` from Explorer.
- **Your program is idle 99,99 % of the time.** It sits in the message loop waiting. All real work in a WinForms app happens *inside an event handler*, in response to a message. That is why there is no `Main` full of logic — `Main` only starts the loop.
- **Nothing "draws the form" by itself.** `InitializeComponent()` sets properties; Windows then sends a paint message; WinForms draws. This is why setting a property at runtime (e.g. `label1.Text = "hej"`) instantly changes what you see — the setter tells Windows "invalidate, repaint".

> **Vocab:** *IL* / *MSIL* = Intermediate Language, the compiler's output. *JIT* = Just-In-Time compilation, turning IL into machine code at runtime. You are not examined on JIT internals, but "C# compiles to IL which the CLR executes" is a fair exam statement, and "C# is interpreted line by line" is not.

---

## 3. .NET Framework vs modern .NET — the question you will be asked

| | **.NET Framework** | **Modern .NET** (6 / 8 / 10) |
|---|---|---|
| Versions | 1.0 → 4.8.1. **Frozen; no new features.** | 6, 8, 10... LTS releases every two years |
| Ships with Windows | Yes, 4.8 is built into Win10/11 | No, install the SDK/runtime (VS does it) |
| WinForms | Yes (since 1.0) | Yes, Windows-only, since .NET Core 3.0 |
| Cross-platform | **No.** Windows only | Yes for console/web; WinForms still Windows-only |
| Your course requires | ❌ not accepted | **.NET 6 or newer** — this course uses **.NET 8+** |

Your professor requires **.NET 6+**, so this course uses **.NET 8+ (`net8.0-windows`; `net10.0-windows` is fine)** and the plain **Windows Forms App** template. The book's Chapters 1–12 use the same template (`net6.0-windows`), so its `Program.cs` — including `ApplicationConfiguration.Initialize()` — is exactly what you get. The C# is the same; only the target version in the `.csproj` differs.

**Where the book diverges:** Chapter 13's **DataSet designer** and Chapter 15's **LINQ to SQL** are .NET Framework-only. On .NET 8+ you use **ADO.NET (`Microsoft.Data.SqlClient`) + a `DataTable`** instead; `docs/14` gives the replacement. The exam's database concepts (tables, keys, SQL, `DataGridView`) do not change.

**The other trap:** older tutorials often show the .NET Framework `Program.cs` (`Application.EnableVisualStyles(); Application.SetCompatibleTextRenderingDefault(false); ...`) or `<TargetFrameworkVersion>v4.8</TargetFrameworkVersion>`. Those belong to the old runtime. Your project uses `ApplicationConfiguration.Initialize()` and `<TargetFramework>net8.0-windows</TargetFramework>` (or `net10.0-windows`). When a snippet "should work" and doesn't, check which .NET it was written for.

---

## 4. Solution, project, file — three nesting levels

```
HelloForm.sln                  ← SOLUTION: a container for 1..n projects.
 │  (plain text; double-click opens VS. You rarely edit it.)
 │
 └── HelloForm\                ← PROJECT: one compile unit → one .exe
     │  (folder)
     ├── HelloForm.csproj      ← the project file: which files, which
     │                               framework, which output type, which
     │                               references. The real configuration.
     ├── Program.cs                ← entry point: static void Main()
     ├── Form1.cs                  ← YOUR code for the window
     ├── Form1.Designer.cs         ← MACHINE code for the window
     ├── Form1.resx                ← resources (images, icons) for the form
     ├── App.config                ← .NET Framework only — NOT in your .NET 8 project
     ├── Properties\
     │   └── AssemblyInfo.cs       ← .NET Framework only — NOT in your .NET 8 project
     ├── bin\Debug\                ← build output. Generated. Ignore.
     └── obj\                      ← intermediate build junk. Generated. Ignore.
```

**Rule:** `bin` and `obj` are disposable. Delete them whenever VS behaves strangely; they are regenerated. Never commit them to git.

> **Vocab:** *Solution* = `sln`, a group of projects. *Project* = `csproj`, one program. A lab with a store and a separate test app would be one solution, two projects. For your labs, one project each is enough.

---

## 5. The generated code, line by line

### 5.1 `Program.cs`

This is the file your .NET 8 project actually creates. The book's Ch 1 shows the older .NET Framework version with two `Application.*` lines instead of `ApplicationConfiguration.Initialize()`; the effect is the same. If your file looks like the shorter version below, nothing is missing.

```csharp
namespace HelloForm;

static class Program
{
    [STAThread]
    static void Main()
    {
        ApplicationConfiguration.Initialize();
        Application.Run(new Form1());
    }
}
```

| Piece | Meaning |
|---|---|
| `namespace HelloForm;` | a name box around everything in this file. The semicolon form is **file-scoped**: it applies to the rest of the file. Two files in the same namespace can see each other's types by short name. Your project name becomes the namespace. |
| implicit usings | .NET 8 projects import `System`, `System.Windows.Forms`, etc. automatically; you do not see the long `using` list in every file. You can still add your own `using System.IO;` when a chapter asks. |
| `static class Program` | a class that cannot be instantiated; it exists only to host `Main`. |
| `[STAThread]` | an **attribute**: "run this thread in Single-Threaded Apartment mode". Required for clipboard, drag-drop, and common dialogs to work correctly. WinForms apps need it; deleting it causes weird COM errors later. It is boilerplate — keep it. |
| `static void Main()` | **the entry point.** The CLR looks for exactly this signature (`Main`, `static`, returns `void` or `int`, takes no args or `string[]`) and starts there. |
| `ApplicationConfiguration.Initialize()` | one generated call that does the work of the old `EnableVisualStyles()` + `SetCompatibleTextRenderingDefault(false)` pair: modern themed controls and the current text engine. Must run before any window exists. Keep it. |
| `Application.Run(new Form1())` | creates one `Form1` object and starts the **message loop**. This call does not return until the form closes. |

That last line is the whole architecture in miniature: **`new Form1()`** is the object; `Application.Run` is the engine that keeps it alive and feeds it events.

### 5.2 `Form1.cs` — the file you own

```csharp
namespace HelloForm;

public partial class Form1 : Form
{
    public Form1()
    {
        InitializeComponent();
    }
}
```

The book prints the same class with a block-scoped `namespace HelloForm { ... }` and a long list of `using` lines. Both are valid C#; your template uses the shorter modern style. The part that matters — `public partial class Form1 : Form`, the constructor, and `InitializeComponent()` — is identical.

| Piece | Meaning |
|---|---|
| `public partial class Form1 : Form` | A **class** named `Form1`. `: Form` means **inheritance**: `Form1` *is a* `Form`, so it gets everything a window has (title bar, size, controls collection, `Close()`, ...) and adds its own. `public` = visible outside this assembly. |
| `partial` | "this class's source is split across several files; the compiler glues them together". That is the single most important keyword in this chapter — see §5.4. |
| `public Form1()` | the **constructor**: runs once when you do `new Form1()`. Same name as the class, no return type. |
| `InitializeComponent();` | the call that builds the window: creates the labels and buttons, sets their positions, sizes, colours, event wiring. Its body lives in `Form1.Designer.cs`. |

**Where do you add code?** Inside the class, below the constructor. That is where fields, properties, methods and event handlers go. Never between `using` lines, never outside the namespace.

### 5.3 `Form1.Designer.cs` — the file you do not own

Trimmed:

```csharp
namespace HelloForm
{
    partial class Form1
    {
        private System.ComponentModel.IContainer components = null;

        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        private void InitializeComponent()
        {
            this.SuspendLayout();
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(800, 450);
            this.Name = "Form1";
            this.Text = "Form1";
            this.ResumeLayout(false);
        }
    }
}
```

| Piece | Meaning |
|---|---|
| `partial class Form1` (again) | the same class as in `Form1.cs`, different half. |
| `components` | a bag holding non-visual components (timers, dialogs) so they get disposed. You do not need to understand this field yet — it is generated boilerplate. |
| `Dispose` | cleanup when the form closes. `base.Dispose` matters — it chains to `Form.Dispose`. **You are not expected to understand this method yet**; it is here so the file holds no surprises. Don't touch. |
| `SuspendLayout()` / `ResumeLayout()` | "stop recalculating layout while I move 40 controls around, then do it once". Performance. |
| `AutoScaleMode.Font` | scales the layout with the system font size — why your form looks right on a 125 % DPI screen. |
| `ClientSize` | inner size in pixels, *excluding* title bar and borders. |
| `this.Text = "Form1"` | the title bar text. |

**When you drag a button in the designer, Visual Studio writes code into this file.** That is the entire trick of the WinForms designer: it is a code generator with a picture on top. Which means:

> **Never hand-edit `Form1.Designer.cs`.** The designer parses this file to draw the surface. One malformed line and the designer shows an error page instead of your form, often with a useless message. If you must change something at design time, change it in the Properties panel. If you must change it at runtime, write it in `Form1.cs`.

If you *do* break it: Ctrl+Z immediately, or delete the form pair and recreate. That is faster than debugging a designer file.

### 5.4 `partial` — why two files, one class

C# requires a class to be declared in one place... *unless* you split it with `partial`. Then the compiler merges all the pieces. So at compile time `Form1` is a single class with:

- the constructor and `InitializeComponent` (from `Designer.cs`),
- `Dispose` (from `Designer.cs`),
- anything you add (from `Form1.cs`),
- all the members inherited from `Form`.

Why bother? Because a real form's generated code is hundreds or thousands of lines of `button1.Location = new Point(...)`. You would go insane scrolling past it to find your three lines of logic. Splitting keeps *generated* and *hand-written* code apart. Human edits and machine edits never fight over the same file.

Exam-relevant: `partial` classes can be spread across files; all parts must have the same name, namespace and accessibility; they are combined at compile time.

### 5.5 `Form1.resx`

An XML resource file: images, icons, localised strings attached to the form. Empty until you add a background image or an icon. Safe to ignore for these labs.

---

## 6. Fields, properties, methods — the three words you need today

You will see these constantly. Don't need full OOP yet (`docs/11` does that), just recognition.

- **Field** (sv. *fält*) — a variable that lives in an object, not in a method. Declared directly in the class body. `private int count;`
- **Property** (sv. *egenskap*) — a field with a getter/setter, so you can control access. `public int Count { get; set; }`. In the Properties window, every row you see is a property.
- **Method** (sv. *metod*) — a named block of code you can call. `void StartLottery() { ... }`
- **Event** (sv. *händelse*) — a method the *framework* calls, not you. `private void button1_Click(object sender, EventArgs e)`. You attach it; Windows invokes it.

The distinction that matters for labs: **you call methods, Windows calls events.** A `Click` handler is never called by your code — it is called by the message loop when a message arrives.

---

## 7. Design time vs runtime

The single biggest source of "why is my button gone" confusion.

| | **Design time** | **Runtime** |
|---|---|---|
| When | while you drag in the designer | while the `.exe` runs |
| Properties panel | edits the value, writes it into `Designer.cs` | not visible |
| `new Button()` in a method | ❌ you cannot add controls by writing code in the designer | ✅ `this.Controls.Add(b);` |
| `Text` of the form | static text | whatever you set in code |
| Code in constructor | runs | runs, before the form is shown |

Concrete: `Form1.Designer.cs` says `this.Text = "Form1";` (design time value). If in your code you write `this.Text = "Lotto";` in the constructor, it overwrites that when the object is created. If you write it *after* `Application.Run` (you can't) it's too late. **Constructor and `Load` run before the window is visible; that is your window to set initial state.**

Two exceptions worth knowing now, both used in labs:

- **`Form.Load` event** — fires just before the form is first shown, after the constructor. Used to populate lists from files, set focus, etc.
- **`Form.FormClosing`** — fires when the user tries to close, and it can **cancel** the close (`e.Cancel = true`). This is exactly how Lab 3 asks "save before quitting?".

---

## 8. The build system, in one paragraph

`HelloForm.csproj` is a short **SDK-style** project file: `<OutputType>WinExe</OutputType>`, `<TargetFramework>net8.0-windows</TargetFramework>`, `<UseWindowsForms>true</UseWindowsForms>`, and `<Nullable>enable</Nullable>`. Unlike old .NET Framework projects, it does **not** list every `.cs` file — the SDK includes all `.cs` files under the project folder automatically. Adding a class via **Project → Add → Class** is still the habit to keep; if you drop a file into the folder, it is included on the next build. If a type is still “not found”, check the namespace and the file's location (`CS0246`).


---

## Mini-project — do this after reading

Still no event handlers. Just prove you understand design time vs runtime and generated vs hand-written.

1. In the designer: drag a `Label` onto the form. In Properties set `Text` to `Design time`. Run. You see "Design time".
2. Open `Form1.Designer.cs` (Solution Explorer → the little arrow next to `Form1.cs`). Find the line `label1.Text = "Design time";`. Confirm that the designer wrote it for you. **Do not edit it.**
3. Back in `Form1.cs`, inside the constructor after `InitializeComponent();`, add:

   ```csharp
   label1.Text = "Runtime";
   ```

   Run. Now it says "Runtime". You have just proved: the constructor runs *after* the designer code, so it wins.

4. Add a **field** to the class, above the constructor:

   ```csharp
   private int clicks = 0;
   ```

   Compile. Nothing visible happens — that is correct. A field is data, not UI. In `docs/04` a button click will increment a field like this; here it only proves that the field exists.

5. **Break the designer on purpose** (then fix it): in `Form1.Designer.cs`, change `this.Text = "Form1";` to `this.Text = "Form1"` (remove the semicolon). Build → a compile error, which is the *good* outcome. Now instead change `this.ClientSize = new System.Drawing.Size(800, 450);` to `this.ClientSize = new System.Drawing.Size(800, "x");` and build. Read the error. Fix both. **Lesson:** the designer file is real code, subject to the same rules. The only thing special about it is that a GUI parser also reads it.

---

## Solution — compare after you finish

This mini-project has no calculator logic; the “solution” is the exact state you should end up with.

**Step 1–3 — design time vs runtime.** The designer writes `label1.Text = "Design time";` into `Form1.Designer.cs`. Your constructor runs **after** `InitializeComponent()`, so setting `label1.Text = "Runtime";` there overwrites the designer value. At runtime you see `Runtime`. If you put the assignment before `InitializeComponent()`, it would be overwritten by the designer line and you would see `Design time` again.

**Step 4 — the field.** The class now contains:

```csharp
private int clicks = 0;
```

It compiles but shows nothing because a field is data, not a control. It exists on each `Form1` object and will be used by a click handler in `docs/04`.

**Step 5 — the two deliberate errors.**

- Removing the semicolon gives **CS1002: ; expected**. The designer file is ordinary C#; punctuation rules still apply.
- `new System.Drawing.Size(800, "x")` gives a type error (roughly **CS1503**: cannot convert `string` to `int`). `Size` expects two integers. The fix is `"x"` → a number, not a cast.

The lesson: `Form1.Designer.cs` is generated, but it is still source code. The designer and the compiler both read it. Edit it only through the designer unless you are deliberately demonstrating what breaks.

---

## 9. Gate: 5 questions

Answer without scrolling up. Write your answers down, then compare with the key below.

1. What is the difference between a *solution* and a *project*, and which file is which?
2. Why does `Form1` exist as two files, and what does `partial` do?
3. `Application.Run(new Form1())` — what does this line do, and why does deleting it leave you with no window?
4. You add `label1.Text = "x";` in the constructor. The designer also set `label1.Text = "y";`. Which one do you see at runtime, and why?
5. Name one thing that makes code compile in .NET 8+ but not in .NET Framework.

### Key

1. A **solution** (`.sln`) groups projects; a **project** (`.csproj`) builds one program. You open the `.sln`; the `.csproj` names the target framework and files.
2. `Form1.cs` holds your code; `Form1.Designer.cs` holds generated control creation/layout. `partial` tells the compiler the two halves are one class.
3. It starts the message loop and shows the first form. Without it, `Main` returns immediately and the process exits with no window.
4. `"x"` — your constructor runs **after** `InitializeComponent()`, so your assignment wins. If you set it before the call, the designer's value would win.
5. Anything using an API added after .NET Framework 4.8 — e.g. `DateOnly` or `Random.Shared` (both .NET 6). The target framework decides which APIs exist; the C# version alone does not.

**Next:** `docs/02` (Ch 1 — what the machine actually is), then `docs/03` (Ch 2 — your first real form). Types, conversion and the `Parse`/`TryParse` trap arrive in `docs/04`.
