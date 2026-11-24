# Exam quiz bank

Format: **single choice** unless marked **[flersvarsfråga]** (choose all that apply). The real exam is ~20 questions, mostly these two shapes, and 60 % (12/20) passes.

How to use: answer in your head or on paper *before* scrolling to the answer key at the bottom. Every answer has the reason, not just the letter — the reason is the part that transfers to unseen questions.

Add one line to `weak-spots.md` for every question you miss.

---

## Unit 0–1 — setup and mental model

**Q1.** What does the C# compiler actually produce?

- A. machine code directly executable by the CPU
- B. Intermediate Language (IL), which the CLR compiles further at runtime
- C. a Python script
- D. a text file that Windows Interpreter reads line by line

**Q2.** `Application.Run(new Form1())` is removed from `Main`. What happens?

- A. the program compiles but exits immediately, showing no window
- B. compile error `CS0246`
- C. the window opens and closes once
- D. the window opens but the title bar is empty

**Q3.** [flersvarsfråga] Which statements about `partial class Form1` are true?

- A. the class's source code may be split across several files
- B. all parts must use the same class name and namespace
- C. each part must declare its own constructor
- D. the parts are merged by the compiler into one class

**Q4.** You hand-edit `Form1.Designer.cs` and break it. Most likely result?

- A. nothing, the designer rewrites it
- B. compile error only
- C. the WinForms designer shows an error page instead of your form
- D. Visual Studio reinstalls the .NET Framework

**Q5.** Which target framework satisfies "implemented in .NET Framework 4.6 or newer"?

- A. `net8.0-windows`
- B. `.NET Framework 4.5`
- C. `.NET Framework 4.7.2`
- D. `netstandard2.0`

**Q6.** `[STAThread]` on `Main` — what is it for?

- A. it marks the entry point
- B. it makes the main thread run in Single-Threaded Apartment mode, required by clipboard/dialogs/COM
- C. it enables visual styles
- D. it makes the program 32-bit

**Q7.** Where do you add a field to a form?

- A. in `Form1.Designer.cs`, next to `components`
- B. in the class body in `Form1.cs`, outside any method
- C. in `Program.cs`, before `Main`
- D. in `Form1.resx`

---

## Answer key

**Q1 — B.** C# → IL → JIT → machine code. A is wrong because the compiler does not know the target CPU; D is wrong because C# is not interpreted.

**Q2 — A.** `Main` returns, the process ends. No window, no error. This is why the line is load-bearing, and why "the app closes instantly" almost always means `Main` or the constructor threw.

**Q3 — A, B, D.** C is false: a class has exactly one effective constructor per signature; a `partial` part must not redeclare it. This is a classic *flersvarsfråga*: three true, one plausible-sounding false.

**Q4 — C.** The designer parses the file to draw the surface. Compile errors are the *nice* outcome; the designer error page is the usual one.

**Q5 — C.** 4.7.2 ≥ 4.6. `net8.0-windows` is modern .NET. `netstandard2.0` is a library contract, not a runnable app target.

**Q6 — B.** It is not the entry-point marker (that is `Main` itself). Clipboard, drag-drop, `OpenFileDialog` need STA.

**Q7 — B.** Fields go in the class body. Putting them in the Designer file means the next designer save may delete them.

---

## Progress

| Unit | Score | Notes |
|---|---|---|
| 0–1 | /7 | |
