# 03 — Form, Label, Button

**Goal:** build a small, finished-looking window by setting control properties in the designer.

**Before this:** `lessons/02-what-vs-generated.md`.

**Time:** 20–30 min.

---

## The idea

A **control** is a small object that draws itself inside a window: a label, a button, a text box. The **form** is the container. Every control sits at a `Location` measured in pixels from the top-left corner of the form's inside area, and has a `Size` in pixels.

`Size` on the form includes the border and title bar; **`ClientSize`** is only the inside area where controls can live. When you drag a button near the edge, you are working in the client area.

A **Label** shows text the user can read but not change. A **Button** shows text the user can press. Both have the same basic properties, which is why learning three controls teaches you most of the others.

Two properties are easy to confuse. **`(Name)`** is the identifier your code uses: `lblTitle`, `btnBook`. **`Text`** is what a human sees: `Kafé C#`, `Boka bord`. Name controls before you write code, because renaming later means fixing every place that used the old name.

Other properties you will use today: **`Font`** (family, size, bold), **`ForeColor`** (text colour), **`AutoSize`** (a label shrinks to fit its text), and **`StartPosition`** (where the window appears). The **Properties** window writes each value into `Form1.Designer.cs`, exactly as Lesson 2 showed.

A button with no code attached is still a real button: it presses down, then springs back and does nothing. That is not a bug; it has no instructions yet.

## Type it

1. Create a new **Windows Forms App** named `KafeCSharp` (or reuse `HelloForm`).
2. Click the form and set: `Text` → `Kafé C#`, `StartPosition` → `CenterScreen`, `ClientSize` → `420, 240`.
3. Drag a **Label** and set: `(Name)` → `lblTitle`, `Text` → `Kafé C#`, `Font` → 20 pt bold, `ForeColor` → `DarkGreen`, `AutoSize` → `True`, `Location` → `24, 20`.
4. Drag a second **Label**: `(Name)` → `lblOffer`, `Text` → `Dagens kaffe 25 kr`, `Font` → 12 pt, `AutoSize` → `True`, `Location` → `24, 70`.
5. Drag a **Button**: `(Name)` → `btnBook`, `Text` → `Boka bord`, `Font` → 11 pt, `Location` → `24, 110`, `Size` → `130, 36`.
6. Press **F5**. Click the button: it reacts visually, but nothing else happens.

## Exercise — build it yourself

1. Add a label `lblHours` with `Text` `Öppet 08–16`, font 10 pt, `ForeColor` `Gray`, placed under the price.
2. Add a second button `btnMenu` with `Text` `Visa meny`, the same size as `Boka bord`, placed to its right.
3. Change the form title to `Kafé C# – meny` and make the window slightly taller.
4. Run the program, click both buttons, resize the window, then close it.
5. Change one label's `ForeColor` and run again. Watch only that label change.

## Solution — compare after you finish

| Control | `(Name)` | `Text` | Key properties |
|---|---|---|---|
| Form | `Form1` | `Kafé C# – meny` | `StartPosition = CenterScreen` |
| Label | `lblTitle` | `Kafé C#` | 20 pt bold, `DarkGreen`, `AutoSize` |
| Label | `lblOffer` | `Dagens kaffe 25 kr` | 12 pt |
| Label | `lblHours` | `Öppet 08–16` | 10 pt, `Gray` |
| Button | `btnBook` | `Boka bord` | 11 pt, `Size = 130, 36` |
| Button | `btnMenu` | `Visa meny` | 11 pt, same size |

Your pixel positions will differ; that is fine. The finished window should look deliberate: a title, two lines of information, and two buttons that line up.

**Why it works**

- **The form is just another control with properties.** Its `Text` is the title bar, its `ClientSize` is the usable inner area.
- **`(Name)` is for code, `Text` is for people.** The compiler only cares about the first; the user only sees the second.
- **`AutoSize` lets a label fit its text.** Without it, a long text is cut off at the label's edge.
- **Font and colour are properties, not code.** The designer stores them in `Form1.Designer.cs`; no code is needed to see them.
- **Location is measured from the form's top-left,** inside the border. Moving the window does not change a control's `Location`.
- **A button with no code attached does nothing on click.** Pressing it only draws the pressed state.

## Check yourself

1. Which property changes the words the user reads on a button, and which changes the name your code uses?
2. You run the program and click `btnBook`; the window does not change. Is something broken?

**Key:** 1. `Text` is what the user reads; `(Name)` is what the code uses. 2. No — no code is attached to its click, so it has nothing to do.

**Next:** `lessons/04-textbox-input.md` — let the user type something into the window.
