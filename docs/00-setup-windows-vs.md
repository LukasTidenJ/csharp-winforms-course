# 00 — Setup: Visual Studio, one project, one run

> **Start here:** install, create `HelloForm`, run it, then break it on purpose. The explanation below is reference.
> **Optional book:** Ch 2 §2.1–2.2 (pp. 51–62) shows the same steps with screenshots. Read it *after* this file if the clicks don't match your VS version.
> **Time:** 45–75 min, mostly downloading.
> **You are done when:** a form with your name on it opens, and you have caused and fixed three compile errors and one runtime exception.

---

## 1. Install

1. Download **Visual Studio 2022 Community or newer** (free): <https://visualstudio.microsoft.com/vs/community/>. The book uses VS 2022 screenshots; VS 2026 works the same — only the installer screens move.
2. In the installer, tick **one** workload: **.NET desktop development**.
3. In the right-hand *Installation details* pane, confirm these are ticked (they normally are):
   - **.NET 8.0 SDK or newer** (the workload normally installs one; .NET 10 is fine)
   - **Windows Forms** / *.NET desktop for Visual C#*
4. Install. Reboot if it asks.

**Swedish Windows note:** install the **English** language pack for VS if you can (Tools → Get Tools and Features → Language packs). Every tutorial, every error message, and the book use English menu names. If you cannot, keep this file open and translate: *Verktyg* = Tools, *Felsökning* = Debug, *Skapa nytt projekt* = Create a new project.

---

## 2. Create the project — exactly once per lab

1. **Create a new project**
2. Search for **Windows Forms App** — the plain one, *not* **Windows Forms App (.NET Framework)**.
3. **Next**, then:
   - Project name: `HelloForm` (no spaces; avoid `å ä ö` in project names — it usually works but some tools still mishandle it)
   - Location: your course folder, e.g. `C:\dev\csharp-course\labs\`
   - Framework: **.NET 8.0 LTS or newer** (if .NET 10 is offered, choose it)
4. **Create**. Wait for the designer to appear.

If the list offers only **.NET 6.0**, that also satisfies your professor's “.NET 6 or newer” rule; the course code is identical. Prefer .NET 8 or newer if available.

> **Do not** choose **Windows Forms App (.NET Framework)**. That is the old, frozen runtime and the book's Ch 13/15 designer path — not what this course uses. One template, .NET 8+, all labs. See `docs/01` §3.

---

## 3. What Visual Studio just generated

This is worth 10 minutes, because **every** "where do I put this?" question is answered here.

```
HelloForm.sln                 ← SOLUTION. Double-click to open. Rarely edited by hand.
HelloForm/
 ├─ Form1.cs                       ← YOUR CODE. Event handlers, fields, methods. 99 % of your edits.
 ├─ Form1.Designer.cs              ← GENERATED from the designer. Never edit by hand.
 ├─ Form1.resx                     ← resources for the form (images, icons). Generated.
 ├─ Program.cs                     ← [STAThread] Main() → Application.Run(new Form1())
 ├─ HelloForm.csproj          ← SDK-style project: target framework, WinForms switch, packages
 ├─ bin\                           ← build output (ignored by Git)
 └─ obj\                           ← intermediate files (ignored by Git)
```

How the three form files cooperate:

```
Form1.Designer.cs  ──defines──►  partial class Form1   ◄──defines──  Form1.cs
 (controls, layout,                (one class, two files)             (your handlers)
  InitializeComponent)
        │
        └── called from Form1's constructor, which the designer wrote in Designer.cs
```

That is why `Form1.cs` can use `lblResult` even though you never declared it: `InitializeComponent()` in the *other* half of the partial class created it.

**Do not rename `Form1` by editing files.** If you must rename it, use the designer (click the form → Properties → (Name)) or Solution Explorer → right-click → Rename, and let VS update all three files.

---

## 4. Book vs you — almost identical

Your `Program.cs` is exactly the book's Ch 1–12 version:

```csharp
namespace HelloForm;

internal static class Program
{
    [STAThread]
    static void Main()
    {
        ApplicationConfiguration.Initialize();   // .NET 6+ WinForms
        Application.Run(new Form1());
    }
}
```

| Book (Ch 1–12) | You (.NET 8+) | Why it matters |
|---|---|---|
| **Windows Forms App**, `net6.0-windows` | **Windows Forms App**, `net8.0-windows` (or `net10.0-windows`) | Same template and code; only the target version differs. |
| `ApplicationConfiguration.Initialize()` | identical | Do not replace it with the old three-line .NET Framework startup. |
| File-scoped `namespace X;` | identical | C# 10+ syntax, available to you (.NET 8 defaults to C# 12; .NET 10 to C# 14). |
| §11.6 `init`-only properties | identical | `init` works on .NET 8+; `private set` still works too. |
| Ch 13 DataSet designer / Ch 15 LINQ to SQL | **ADO.NET + `Microsoft.Data.SqlClient`** | Both designer paths are .NET Framework-only; `docs/14` gives the code-based replacement. |

Everything else — controls, events, `MessageBox.Show`, `int.Parse`, classes, LINQ to Objects — compiles identically. The only chapter where you must follow different steps is Ch 13.

---

## 5. Your first run

1. In **Toolbox** (left), find **Label**, drag it onto the form.
2. Click the label. In **Properties** (bottom right):
   - `(Name)` → `lblMessage`
   - `Text` → `Hej från C#!`
   - `Font` → size 20
3. Drag a **Button**:
   - `(Name)` → `btnClose`
   - `Text` → `Stäng`
4. **Double-click the button** on the form. VS writes this and puts your cursor inside it:

```csharp
private void btnClose_Click(object sender, EventArgs e)
{

}
```

5. Type one line inside the braces:

```csharp
this.Close();
```

6. Press **F5** (or the green ▶). Click the button. The form closes.

**What just happened:** the designer generated a *subscription* (`btnClose.Click += btnClose_Click;`) in `Form1.Designer.cs`, and you wrote the *handler* in `Form1.cs`. That split — layout in the designer, behaviour in code — is the whole architecture of a WinForms app. `docs/03` takes it apart.

> If F5 shows **"There were build errors. Would you like to continue…?"** — click **No**. Always. That dialog means your *old* program is about to run; the errors are in the **Error List** (View → Error List).

---

## 6. Break it on purpose (do this — it is the fastest way to learn to read errors)

Make each error, read the message, then fix it. Write down each error message in your own words.

| # | Type this | Error you should see | What it means |
|---|---|---|---|
| 1 | `lblMessage.Text = "Hej"` (no `;`) | `CS1002: ; expected` | The compiler found the end of the line without the terminator. The caret often points at the *next* line — look one line up. |
| 2 | `lblMesage.Text = "Hej";` | `CS0103: The name 'lblMesage' does not exist in the current context` | Spelling. `lblMessage` ≠ `lblMesage`. The name must match the `(Name)` property **exactly**, including case. |
| 3 | `int number = "5";` | `CS0029: Cannot implicitly convert type 'string' to 'int'` | A TextBox's `Text` is a string. Numbers must be *parsed*. This one error is why Ch 3 exists. |
| 4 | Add a **TextBox** (`txtInput`) and a **Button** (`btnParse`); in the button handler write `int.Parse(txtInput.Text);`. Run, leave the box empty, click the button. | Runtime: `System.FormatException: Input string was not in a correct format.` | Compiles fine, crashes at runtime. `docs/04` teaches `Parse`/`TryParse`; this drill only shows you what a runtime error looks like. |

Rule of thumb: **`CS` errors are compile-time** (the program never starts), **exceptions** are runtime (the program started and died). The exam asks this distinction by name (`kompileringsfel` vs `körtidsfel`).

---

## 7. Habits that save marks

- **Build before you run.** Ctrl+Shift+B. A green build means the only bugs left are logic.
- **Save all** (Ctrl+Shift+S) before you debug, so the running code matches the files.
- **One change, one run.** If you change three things and it breaks, you don't know which one did it.
- **Read the first error, not the last.** Later errors are often echoes. Double-click an error to jump to the line.
- **Never edit `*.Designer.cs`.** If the designer seems corrupted: close VS without saving, then `git checkout` the file if it is tracked; if it is not, delete all three `Form1.*` files and add a fresh form. Do not hand-repair half the file. Prevention: commit after every working milestone.
- **Commit messages:** `Lab1: calculator adds two numbers` beats `update`.

---

## 8. Exam check

Answer first; key at the bottom.

1. Du skapar ett nytt projekt. Vilken projekttyp ska du välja för den här kursen?
   a) Windows Forms App
   b) Windows Forms App (.NET Framework)
   c) Console App
   d) Class Library

2. Vilken fil innehåller metoden `Main`?
   a) `Form1.cs`  b) `Form1.Designer.cs`  c) `Program.cs`  d) `App.config`

3. Du dubbelklickar på en knapp i designern. Vad skapas?
   a) en ny klass  b) en händelsemetod och en prenumeration på `Click`  c) en ny form  d) en `Timer`

4. Vad är skillnaden mellan ett kompileringsfel och ett körtidsfel? Ge ett exempel på varje från §6.

5. Sant/falskt: `Form1.cs` och `Form1.Designer.cs` innehåller två olika klasser som båda heter `Form1`.

---

### Key

1. **a.** The course requires .NET 6 or newer; use the plain **Windows Forms App** template targeting .NET 8 or newer.
2. **c.** `Program.cs` holds `[STAThread] static void Main()`, which calls `Application.Run(new Form1())`.
3. **b.** The designer adds `btnClose.Click += btnClose_Click;` in `Form1.Designer.cs`; the empty method body goes in `Form1.cs`.
4. Compile-time: the program never starts (missing `;`, typo'd name, string into `int`). Runtime: it starts and then throws (`FormatException` on `int.Parse("")`).
5. **False.** It is *one* class split across two files with `partial class Form1`.

**Swedish exam words:** *kompileringsfel* = compile error · *körtidsfel* = runtime error · *undantag* = exception · *händelse* = event · *händelsehanterare* = event handler · *händelsemetod* = event method · *projekt* = project · *lösning* = solution · *egenskap* = property · *fält* = field.

---

## Done criteria

- [ ] Visual Studio installed with *.NET desktop development* + the .NET 8+ SDK
- [ ] `HelloForm` created from **Windows Forms App**, target **.NET 8+**
- [ ] Label + button, `this.Close()` works on F5
- [ ] All four deliberate errors reproduced and fixed; you can explain each message
- [ ] You can point at `Program.cs`, `Form1.cs`, `Form1.Designer.cs` and say what each is for

Next: `docs/02` (Ch 1 — what the machine actually is) and `docs/03` (Ch 2 — forms, controls, events in depth).
