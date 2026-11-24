# 00 — Setup: Windows, Visual Studio, and the first window

**Goal of this chapter:** by the end, a grey empty window with your own title bar is running on your machine, you understand what you clicked to get there, and you can tell a compiler error from a runtime error.

Read this once fully. Then do the steps. It should take 45–90 minutes, most of it download time.

---

## 1. Why Visual Studio and not "just a compiler"

C# is compiled, not interpreted. You write `.cs` text files; something has to turn that text into machine code and then run it. That something is the **.NET SDK / .NET Framework**, plus a compiler called `csc` (C# compiler).

You *could* run `csc` from a terminal forever. Nobody does, because a graphical program is made of dozens of files and hundreds of settings, and because you need:

- a **project file** that lists every source file and every setting,
- a **graphical designer** where you drag buttons onto a form instead of writing coordinates by hand,
- a **debugger** that stops your program mid-line and lets you inspect variables,
- an **error list** that tells you which line is broken *before* you run anything.

Visual Studio is all four in one window, free, and it is what your course assumes. **Visual Studio Community 2022** is the version. Not "Visual Studio Code" — that is a different, lighter editor with no WinForms designer. Do not confuse them.

> **Vocab:** *IDE* = Integrated Development Environment. A text editor + compiler + debugger + project manager in one program. Visual Studio is the IDE. `code` (VS Code) is not.

---

## 2. Install Visual Studio 2022 Community

1. Go to <https://visualstudio.microsoft.com/vs/community/> and download the 2022 Community installer.
2. Run it. You get a window called **Visual Studio Installer** with a list of **Workloads** — large bundles of tools.
3. Tick exactly one workload: **.NET desktop development**.
   - That workload includes the WinForms designer, the C# compiler, and the .NET Framework targeting packs. This is the only one you need.
4. On the right side, click **Installation details** → **Individual components** and confirm these are ticked:
   - **.NET Framework 4.7.2 targeting pack** (this is your target; "4.6 or newer" is satisfied)
   - **.NET Framework 4.8 targeting pack** (optional, harmless)
   - **C# and Visual Basic** (Roslyn compiler)
5. Click **Install**. Expect 4–8 GB and 20–60 minutes depending on your connection. Let it finish.
6. Launch Visual Studio. Sign in is optional; you can click "Skip this step" or "Not now". A Microsoft account only matters for syncing settings, not for building anything.

### If the targeting pack is missing

Newer VS 2022 installers sometimes stop shipping 4.7.2 as a selectable pack. If you cannot find it, don't panic: install **4.8**, and when we create the project, pick `v4.8` under *Target framework*. Your course requires "4.6 or newer", so 4.8 is valid. Just be consistent — do not switch target mid-lab.

Verify later by right-clicking your project → **Properties** → **Application** → **Target framework**. It must say `.NET Framework 4.7.2` (or 4.8). If it says `.NET 8.0` or `net8.0-windows`, you created the wrong kind of project — see §4.

---

## 3. Check your Swedish environment

The labs must "gå att köra på en svensk dator, med ett svenskt operativsystem". That is not decoration — it is where most lost points come from.

Two things matter, and they are different things:

| Thing | What it affects | Where you notice it |
|---|---|---|
| **OS locale** (`sv-SE`) | how dates, numbers and currency are *formatted and parsed* | `double.Parse("1,5")` works; `double.Parse("1.5")` throws |
| **File encoding** | how bytes in a `.txt`/`.csv` become characters | `å ä ö` turning into `Ã¥ Ã¤ Ã¶` |

Check the locale once, in a PowerShell window:

```powershell
Get-Culture
```

Expected output starts with `sv-SE`. If you see `en-US`, you will hit bugs on *your* machine that a Swedish grader never sees — the worst kind. Change it: **Settings → Time & Language → Language & region → Windows display language → Svenska**, then sign out and back in.

> **Why this is a trap on labs, not just theory:** a Swedish machine formats the number `1234.5` as `1234,5`. If you write `double.Parse(textBox.Text)` and test on an `en-US` machine, it silently accepts `1.5`. On the grader's Swedish machine it throws `FormatException`. Same code, different result. Later, in `docs/02`, you learn the fix: `double.Parse(text, CultureInfo.InvariantCulture)` or `double.Parse(text, CultureInfo.CurrentCulture)`, chosen deliberately rather than by accident.

---

## 4. Create the project — and avoid the template trap

This is the single most common way beginners lose an evening.

**File → New → Project**. In the search box type `Windows Forms`.

You will see **two almost identical entries**. They are not the same:

| Template name | What it actually is | Take it? |
|---|---|---|
| **Windows Forms App (.NET Framework)** | .NET Framework 4.7.2/4.8, classic WinForms designer, matches the course | ✅ **THIS ONE** |
| Windows Forms App | .NET 8 / modern .NET, different runtime, different project format | ❌ no |

If the description pane mentions `.NET Framework 4.7.2` or `4.8`, you have the right one. If it mentions `.NET 8.0`, back out and pick the other.

Then:

- **Project name:** `HelloWinForms`
- **Location:** `C:\csharp-course\labs\scratch`
- **Solution name:** leave as `HelloWinForms`
- **Framework:** `.NET Framework 4.7.2`

Click **Create**.

### How to tell immediately if you picked wrong

Open `Program.cs`. It must look roughly like this:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace HelloWinForms
{
    static class Program
    {
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new Form1());
        }
    }
}
```

If instead you see:

```csharp
ApplicationConfiguration.Initialize();
Application.Run(new Form1());
```

…then you are on .NET 8. `ApplicationConfiguration` does not exist in .NET Framework and none of the course's sample code will line up. Delete the project and create it again with the other template. Do this now, while the project is one file old, not on day five.

---

## 5. Run it

Press **F5**. After a few seconds a grey empty window appears, titled `Form1`.

That is a working Windows program. Note what you did *not* write:

- no line creating a window,
- no line drawing the title bar,
- no event loop.

All of it is inside `System.Windows.Forms`. `Application.Run(new Form1())` is the line that hands control to Windows and says "here is my window, keep it alive until the user closes it".

Stop it with the red ■ button in the toolbar, or **Shift+F5**.

---

## 6. The 5 deliberate errors — learn to read the Error List

Errors are 80 % of a beginner's day. Get comfortable with them now, while nothing is at stake.

For each step: make the change, press **Ctrl+Shift+B** (build without running), read the **Error List** at the bottom, then undo the change.

1. Delete the semicolon after `Application.Run(new Form1());`
   → `CS1002: ; expected`. The compiler is literal-minded. It tells you the *position* where it gave up, not always the *cause*.
2. Change `new Form1()` to `new Form2()`
   → `CS0246: The type or namespace name 'Form2' could not be found`. Meaning: I have never heard of this name. Either you misspelled it, or the file containing it isn't in the project.
3. Rename the namespace in `Program.cs` to `HelloWinForm` (drop the `s`) but leave `Form1.cs` alone
   → `CS0246` again, but this time it is telling you the two files are no longer in the same namespace. This is the error you will meet most often in labs, and it usually means *"you moved a class into a different namespace"*.
4. Delete the closing `}` at the end of `Form1.cs`
   → `CS1513: } expected`. Braces come in pairs. When the compiler complains about a brace, the missing one is usually *above* the line it names.
5. Write `int x = "hej";`
   → `CS0029: Cannot implicitly convert type 'string' to 'int'`. This is C# being statically typed: a variable's type is fixed at declaration, and you cannot pour text into a number slot. You will convert explicitly instead (`int.Parse`, `TryParse`) — that is `docs/02`.

**The distinction that matters for the rest of this course:**

- **Compile-time error** — the program never starts. The Error List shows it, with a `CS` code. Fix the code.
- **Runtime error (exception)** — the program starts, runs, and then explodes on some input. Nothing in the Error List beforehand. You see a dialog box or the program dies silently. This is what the labs mean by *"Hantera alla fel med exceptions"*.

Everything up to `docs/04` is mostly compile-time errors. From exceptions onward it is mostly runtime.

---

## 7. Explore the window for two minutes

Click around; you need to recognise these five panels by name, because I will refer to them constantly.

| Panel | Where | What it's for |
|---|---|---|
| **Solution Explorer** | right | the file tree. Solution → Project → files. Double-click a file to open it. |
| **Toolbox** | left | the list of controls you drag onto a form. If it's missing: **View → Toolbox**. |
| **Properties** | bottom-right | shows the settings of whatever is selected (the form, a button). If missing: **View → Properties Window** (F4). |
| **Error List** | bottom | compile errors and warnings. Double-click an error to jump to the line. |
| **Output** | bottom | build log, debug messages (`Debug.WriteLine`). Different from Error List. |

The **designer surface** is the grey window in the middle. When you double-click `Form1.cs` in Solution Explorer you get *code*. **Shift+F7** and **F7** toggle between designer and code.

---

## 8. Exercises

Do these, in this order. Do not skip 3.

1. **Retitle the window.** Select the form (click its grey background, not a control). In Properties, find `Text` and change `Form1` to `Hello`. Run. The title bar changes. Now find `Text` for the *project* — that's in Properties → Application, and it is what the `.exe` is called. Two different `Text`s; only one is the title bar.
2. **Resize-lock.** With the form selected, find `FormBorderStyle` and set it to `FixedSingle`. Run, and try to drag the window edges. Now set `MaximizeBox` to `False`. Run. Then put both back to defaults. You will need exactly this for the calculator.
3. **Break it on purpose, then fix it.** Add a `Button` from the Toolbox. Run. Click it — nothing happens. That is not a bug: a control does nothing until an **event handler** is attached. You will attach one in `docs/06`. For now, just confirm you can drag a control, move it, and see it appear in Properties.
4. **Find the build output.** In Solution Explorer, expand `bin → Debug`. There is a `HelloWinForms.exe`. That file — not your `.cs` files — is what runs. Delete `bin` and `obj`, then press F5 and watch them reappear. This is why "it works on my machine" and "send me your source" are different things.

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Designer shows an error page with a stack trace instead of the form | you edited `Form1.Designer.cs` by hand, or a constructor throws | see `docs/01` §7; never hand-edit the Designer file. Revert with Ctrl+Z or git. |
| `The project type is not supported by this installation` | .NET desktop workload not installed | reopen Visual Studio Installer → Modify → tick the workload. |
| Build succeeds, F5 does nothing | you are in Release, or a breakpoint is stuck, or the app is running behind the window | **Debug → Start Debugging**, check the taskbar. |
| `CS0246` on `Form1` | namespace mismatch between files | check that both files declare the same `namespace`. |
| Antivirus quarantines the new `.exe` | false positive on freshly compiled binaries | add `C:\csharp-course` as an exclusion. |
| Everything is in another language | VS UI language | **Tools → Options → Environment → International Settings**. |

---

## 10. Done means

- [ ] Visual Studio 2022 opens without errors
- [ ] **.NET desktop development** workload installed
- [ ] Target framework is `.NET Framework 4.7.2` (or 4.8) — **not** `net8.0-windows`
- [ ] `Get-Culture` returns `sv-SE`
- [ ] You have created `HelloWinForms` and run it with F5
- [ ] You produced and read all 5 deliberate errors
- [ ] You can name Solution Explorer, Toolbox, Properties, Error List, Output

Then go to `docs/01-mental-model.md`. Answer the 5 questions at the end of it *without* looking back. That is the gate.
