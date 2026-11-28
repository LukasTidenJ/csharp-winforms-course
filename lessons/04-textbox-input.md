# 04 — TextBox and input

**Goal:** let the user type into the window, and control what the text box accepts.

**Before this:** `lessons/03-form-label-button.md`.

**Time:** 20–30 min.

---

## The idea

A **TextBox** is the control for input. The user clicks it, a caret appears, and they type. Whatever is in the box at that moment is its `Text` property — the same property name a label and a button use, but here the user can change it.

Four properties shape the input before any code runs:

- **`MaxLength`** — the largest number of characters the box accepts. Typing stops at the limit.
- **`ReadOnly`** — the user can select and copy the text but cannot change it. The box still gets focus.
- **`Multiline`** — allows several lines, so the box can hold instructions or notes.
- **`UseSystemPasswordChar`** — displays dots instead of the real characters. The `Text` value itself is unchanged.

Two methods act on a box while the program runs: **`Clear()`** empties `Text`, and **`Focus()`** moves the caret there so the next keypress lands in that box.

To get code to run on a click you double-click the button in the designer. Visual Studio writes an empty method for you; today you only fill in the body. The two parameters are supplied by the framework — ignore them for now.

## Type it

1. In your project, drag these controls onto the form:

| Control | `(Name)` | `Text` | Properties |
|---|---|---|---|
| Label | `lblName` | `Namn` | `AutoSize = True` |
| TextBox | `txtName` | *(empty)* | |
| Label | `lblCode` | `Postnummer` | `AutoSize = True` |
| TextBox | `txtCode` | *(empty)* | `MaxLength = 6` |
| Button | `btnClear` | `Rensa` | |

2. Double-click `btnClear` on the form. Visual Studio opens `Form1.cs` inside a new method.
3. Fill in the body exactly:

```csharp
private void btnClear_Click(object sender, EventArgs e)
{
    // Clear() sets Text to an empty text, so the old input disappears.
    txtName.Clear();
    txtCode.Clear();

    // Focus() puts the blinking caret back in the first box.
    txtName.Focus();
}
```

4. Press **F5**. Type a name and a postal code. Try to type a seventh character in the code box — it stops. Click `Rensa`: both boxes empty and the caret returns to `txtName`.

## Exercise — build it yourself

1. Start a new **Windows Forms App** named `LoginForm` and set the form title to `Logga in`.
2. Add `lblUser` (`Användarnamn`) and `txtUser` with `MaxLength = 12`.
3. Add `lblPassword` (`Lösenord`) and `txtPassword` with `UseSystemPasswordChar = True`.
4. Add `txtHelp`: `ReadOnly = True`, `Multiline = True`, made tall enough for three lines, `Text` = `Minst 8 tecken. Fråga om du fastnar.`
5. Add `btnClear` (`Rensa`) and make its handler clear `txtUser` and `txtPassword`, then focus `txtUser`. Leave the help text alone.
6. Run and test: the 12-character limit, the dots in the password box, that the help text cannot be edited, and that `Rensa` twice in a row does not crash.

## Solution — compare after you finish

| Control | `(Name)` | `Text` | Properties |
|---|---|---|---|
| Form | `Form1` | `Logga in` | `StartPosition = CenterScreen` |
| Label | `lblUser` | `Användarnamn` | `AutoSize = True` |
| TextBox | `txtUser` | *(empty)* | `MaxLength = 12` |
| Label | `lblPassword` | `Lösenord` | `AutoSize = True` |
| TextBox | `txtPassword` | *(empty)* | `UseSystemPasswordChar = True` |
| TextBox | `txtHelp` | `Minst 8 tecken. Fråga om du fastnar.` | `ReadOnly = True`, `Multiline = True` |
| Button | `btnClear` | `Rensa` | |

```csharp
private void btnClear_Click(object sender, EventArgs e)
{
    // Only the two input boxes are cleared; txtHelp keeps its instructions.
    txtUser.Clear();
    txtPassword.Clear();

    // The user can start typing again without clicking the box first.
    txtUser.Focus();
}
```

**Why it works**

- **`MaxLength` stops input at the source.** The extra characters are never added, so no later check is needed for that limit.
- **`UseSystemPasswordChar` hides characters, not the text.** The box still holds the real characters; the dots are only what is drawn.
- **`ReadOnly` still allows focus and copying.** It prevents editing, not reading — useful for instructions and results.
- **`Clear()` only empties `Text`.** It does not change `MaxLength`, `ReadOnly`, or any other property.
- **`Focus()` chooses where typing goes.** After clearing, it saves the user a click.
- **The help box keeps its text because no code clears it.** The program does exactly the calls you wrote, nothing more.
- **The designer wrote the method for you.** You supplied only the three lines inside the braces.

## Check yourself

1. Which property limits the user to 12 characters, and which one displays dots?
2. After `Rensa`, why does `txtHelp` still show its instructions?

**Key:** 1. `MaxLength = 12`; `UseSystemPasswordChar = True`. 2. Because the handler calls `Clear()` only on `txtUser` and `txtPassword`.

**Next:** `lessons/05-events.md` — make a button actually do something, and close the window from code.
