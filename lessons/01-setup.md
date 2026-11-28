# 01 — Install and run

**Goal:** install Visual Studio, create a Windows Forms project, and see your own window on screen.

**Before this:** nothing — start here.

**Time:** 20–30 min.

---

## The idea

A Windows Forms program is a window with controls on it: labels, buttons, text boxes. To build one you need three pieces. **C#** is the language you write. **.NET** is the platform that runs your program and supplies the window classes. **Visual Studio** is the editor that creates the project, compiles it, and starts it.

You do not start from an empty file. The **Windows Forms App** template writes a small, complete program: one empty window. Your work is to change that window.

Choose the template carefully. **Windows Forms App** targets modern .NET (8 or newer here). **Windows Forms App (.NET Framework)** targets the old, frozen runtime and is not used in this course.

**F5** means *build and run*. The compiler turns your `.cs` files into an `.exe`; only if that succeeds does the window open. If the build fails, you get an error list and no window. A **build error** is therefore different from a **runtime error**: the first stops the program before it starts.

**Design time** is you, dragging controls in Visual Studio. **Runtime** is the user, clicking in the running program.

## Type it

1. Install **Visual Studio 2022 Community or newer** from <https://visualstudio.microsoft.com/vs/community/>. In the installer tick **.NET desktop development** and make sure a **.NET 8 SDK or newer** is included.
2. **Create a new project** → search **Windows Forms App** → the plain one, not (.NET Framework) → **Next**.
3. Name it `HelloForm`, choose a course folder, framework **.NET 8.0** (or newer) → **Create**.
4. Click the form. In **Properties** (bottom right) set:
   - `Text` → `HelloForm` — the title bar
   - `StartPosition` → `CenterScreen`
5. From **Toolbox**, drag a **Label** onto the form. In Properties set:
   - `(Name)` → `lblMessage` — the name your code will use
   - `Text` → `Hej från C#!` — what the user reads
   - `Font` → size 16, bold
6. Press **F5**. The window opens centred with your text.
7. Close the window with the X. The program ends.

## Exercise — build it yourself

Work in the same `HelloForm` project.

1. Change the form's `Text` to `Mitt första program`.
2. Add a second label named `lblOwner` with your name as `Text`, font size 12.
3. Drag the two labels so they sit under each other with a small gap; make the window a little wider.
4. Press F5, resize the window while it runs, then close it.
5. Change the title again while the program is closed, and run once more.

## Solution — compare after you finish

The form now has these design-time values:

| Control | `(Name)` | `Text` | Other properties |
|---|---|---|---|
| Form | `Form1` | `Mitt första program` | `StartPosition = CenterScreen` |
| Label | `lblMessage` | `Hej från C#!` | `Font` 16 pt, bold |
| Label | `lblOwner` | your name | `Font` 12 pt |

The exact positions do not matter. What matters is that you changed properties in the **Properties** window, ran the program, and saw the result.

**Why it works**

- **F5 compiles before it runs.** A typing mistake in any `.cs` file stops the build, so the window never appears.
- **The plain template targets .NET 8+.** The (.NET Framework) template is a different runtime; this course uses the modern one.
- **`Text` is not one property with one meaning.** On a form it is the title bar; on a label it is the words inside the window.
- **`(Name)` and `Text` have different audiences.** `(Name)` is for you and your code; `Text` is for the user.
- **Closing the only window ends the program,** because the app has no window left to show.
- **No code was typed by hand.** The designer saved your property values into a generated file, not into code you wrote.

## Check yourself

1. Which project template and framework should you choose for this course?
2. What two things does F5 do, and in which order?

**Key:** 1. **Windows Forms App** (not .NET Framework), targeting **.NET 8 or newer**. 2. It **builds** the project into an `.exe`, then **runs** it; a build error means no window.

**Next:** `lessons/02-what-vs-generated.md` — see exactly which files Visual Studio wrote, and which one is yours.
