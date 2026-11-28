# 05 — Events and handlers

**Goal:** make buttons respond to clicks, and close the window from code.

**Before this:** `lessons/04-textbox-input.md`.

**Time:** 20–30 min.

---

## The idea

A running WinForms app spends almost all its time waiting. Windows sits in a **message loop**: mouse moves, key presses, and clicks arrive as messages. WinForms turns a click on a button into a **`Click` event** and calls every method that subscribed to that event.

A method that handles an event is an **event handler**. Its shape is fixed by the event:

```csharp
private void btnClose_Click(object sender, EventArgs e)
```

- **`sender`** is the control that raised the event — here, the button. It lets one handler serve several controls.
- **`e`** carries extra information about the event. A `Click` has nothing you need yet, but the parameter must be there.
- The name `btnClose_Click` is a convention, not a rule: control name, underscore, event name.

You never call a handler yourself. The framework calls it. What you write is the **subscription**, and the designer writes it for you in `Form1.Designer.cs`:

```csharp
this.btnClose.Click += btnClose_Click;   // "when btnClose is clicked, call this method"
```

Double-clicking a button in the designer creates both pieces: the empty method in `Form1.cs` and the `+=` line in `Form1.Designer.cs`. Delete either one and the click does nothing — or the code does not compile.

Inside a handler, `this` means the form itself. **`this.Close()`** asks the form to close. When it is the main form, the message loop ends and the program exits.

## Type it

1. On your form (or in a new Windows Forms App), add a button: `(Name)` → `btnClose`, `Text` → `Stäng`.
2. Double-click `btnClose` on the form surface. A new method appears in `Form1.cs`.
3. Type one line inside it:

```csharp
private void btnClose_Click(object sender, EventArgs e)
{
    // Close this form. No return value, no confirmation.
    this.Close();
}
```

4. Press **F5**, then click `Stäng`. The window closes and the program ends.
5. Open `Form1.Designer.cs` and find the line containing `btnClose.Click +=`. That is the subscription the designer added. Do not edit it.

## Exercise — build it yourself

1. Start a new **Windows Forms App** named `EventDemo`.
2. Add a label `lblMessage` with `Text` `Inget har hänt ännu`, font 14 pt.
3. Add `btnHello` with `Text` `Säg hej`. Double-click it and set `lblMessage.Text` to `Hej!`.
4. Add `btnBye` with `Text` `Säg hejdå`. Double-click it and set `lblMessage.Text` to `Hejdå!`.
5. Add `btnClose` with `Text` `Stäng` and make it call `this.Close()`.
6. Run and click in this order: `Säg hej`, `Säg hejdå`, `Säg hej`, `Stäng`. The label must show the last thing you clicked.

## Solution — compare after you finish

| Control | `(Name)` | `Text` | Event handler |
|---|---|---|---|
| Label | `lblMessage` | `Inget har hänt ännu` | — |
| Button | `btnHello` | `Säg hej` | `btnHello_Click` |
| Button | `btnBye` | `Säg hejdå` | `btnBye_Click` |
| Button | `btnClose` | `Stäng` | `btnClose_Click` |

```csharp
private void btnHello_Click(object sender, EventArgs e)
{
    // Setting Text changes the screen at once; Windows repaints the label.
    lblMessage.Text = "Hej!";
}

private void btnBye_Click(object sender, EventArgs e)
{
    lblMessage.Text = "Hejdå!";
}

private void btnClose_Click(object sender, EventArgs e)
{
    // this = the form object. Close() ends it, and with it the program.
    this.Close();
}
```

In `Form1.Designer.cs` the designer has added three subscriptions, one per button, for example:

```csharp
this.btnHello.Click += btnHello_Click;
```

Some Visual Studio versions write `new System.EventHandler(this.btnHello_Click)` instead. Both forms mean the same thing: subscribe this method to this event.

**Why it works**

- **Windows calls the handler, not you.** Your code only prepares the method and subscribes it.
- **The signature is dictated by the event.** `object sender, EventArgs e` must match, or the subscription does not compile.
- **`sender` answers "who?".** It is the clicked control, which is how one handler can serve many buttons.
- **`e` answers "what else?".** For `Click` there is nothing to read; other events put useful data there.
- **`this.Close()` closes this form.** When the main form closes, `Application.Run` returns and the process ends.
- **The `+=` line is the whole connection.** Without it, a perfect handler is never called.
- **A property assignment is instantly visible.** `lblMessage.Text = "Hej!";` updates the label while the program runs.

## Check yourself

1. Who calls `btnHello_Click` — your code, or the framework?
2. When `btnBye` is clicked, what does `sender` refer to, and what does `e` contain?

**Key:** 1. The **framework**, when the button's `Click` event fires. 2. `sender` is the `btnBye` button; `e` is an empty `EventArgs` with no extra click data.

**Next:** `lessons/06-variables-types.md` — store values in variables instead of writing everything directly on controls.
