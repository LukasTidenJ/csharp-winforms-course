# 02 — Ch 1: What the machine actually is

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 20 min on paper: binary drills, the five components, and compile-vs-runtime.
> **Optional book:** Ch 1 §1.2–1.7 (pp. 2–26 core; §1.8 is the VS tutorial, pp. 27–48). ~47 pages, **read only 25**.
> **Time:** 60–90 min. This chapter is mostly background; the exam asks 1–2 questions from it, and they are easy marks if you know the vocabulary.
> **You are done when:** you can explain, without the book, why `int x = "5";` is a compile error and what the CPU actually executes.

---

## Chapter summary — read this first

This chapter explains what a computer actually does before you write much code. If you remember one thing: **your C# text is not what the CPU runs.** C# is compiled to IL, and the CLR/JIT turns IL into machine code when the program runs.

- **Five parts:** input, CPU, main memory (RAM), secondary storage, output.
- **Bits and bytes:** everything is 0/1; 8 bits = 1 byte; a byte holds 0–255.
- **CPU:** executes machine instructions only. It does not understand C#.
- **The chain:** source code → compiler → IL → CLR/JIT → machine code.
- **GUI:** you build a window with controls; the user's clicks raise events, and your handlers run.
- **Objects:** an object bundles data and actions; a class is the blueprint.
- **Development:** design the logic, build the UI, write code, test/debug, maintain.

The sections below explain each point. The exercise at the end is 20 minutes on paper.

---

## The five components (draw this from memory)

```
            ┌─────────────────────────────────────────────┐
            │                  CPU                        │  executes instructions
            └───────────────┬─────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┬──────────────────┐
        │                   │                   │                  │
   Main memory          Secondary           Input              Output
   (RAM)                storage             devices            devices
   running program      disk/SSD/USB        keyboard, mouse    screen, printer
   + its data           survives power-off  scanner, camera    speakers
   volatile, fast       non-volatile, slow
```

- **CPU** = the part that *runs* programs. Modern CPUs are **microprocessors**. It understands only **machine language** (its own instruction set).
- **RAM** = main memory, the work area: holds the program *while it runs* and its data. **Volatile** — contents vanish on power-off. Fast.
- **Secondary storage** = disk/SSD/USB. **Non-volatile**, much slower, much larger.
- **Input / output** = how data gets in and results get out.

Exam wording to recognise: *"vilken komponent är flyktig?"* → RAM. *"Var lagras programmet medan det körs?"* → RAM (not the disk).

---

## Bits, bytes, binary

- A **bit** is one binary digit: 0 or 1. Physically a switch, on/off.
- **8 bits = 1 byte.** One byte holds one character (ASCII) or a small number (0–255 unsigned).
- **All data** — text, images, sound, program code — is stored as sequences of 0s and 1s. There is no "image type" in memory; only a convention for interpreting bytes.
- **1 KB = 1024 bytes** (2¹⁰), **1 MB = 1024 KB**, **1 GB = 1024 MB**, **1 TB = 1024 GB**. Exam trick: answer 1024, not 1000, unless the question says "decimal".

Place values in a byte: `128 64 32 16 8 4 2 1`.

```
 13 = 8 + 4 + 1  =  0000 1101
 65 = 64 + 1     =  0100 0001   ← ASCII 'A'
200 = 128+64+8  =  1100 1000
```

**Text codes:** **ASCII** = 128/256 characters, English-centric. **Unicode** = a code point for every character in every writing system; **UTF-8/UTF-16** are encodings of it. C#'s `char` is a UTF-16 code unit, `string` is UTF-16.

**Negative numbers:** the book's Appendix B covers two's complement — skim it only if you care why `int` goes from −2 147 483 648 to 2 147 483 647. Not exam-critical in this course.

---

## How a program works — the chain you must be able to recite

```
  Hello.cs  ──►  C# compiler (csc)  ──►  Hello.exe  ──►  CLR/JIT  ──►  CPU
  source        syntax check,            IL +            IL → native    machine
  (text)        types, names             metadata        machine code   instructions
```

1. You write **source code** in a **high-level language** (C#): readable, structured, portable.
2. The **compiler** translates it. For C# the output is **IL** (Intermediate Language, a.k.a. MSIL) packaged in an **assembly** (`.exe`/`.dll`) together with **metadata**.
3. At run time the **CLR** (Common Language Runtime) loads the assembly; the **JIT** compiler turns IL into machine code for *this* CPU, method by method, as needed.
4. The **CPU** executes machine instructions: fetch → decode → execute → repeat.

Consequences the exam likes:

- **C# is not interpreted line by line.** It is compiled to IL, then JIT-compiled. (A statement like "C# is an interpreted language" is **false**.)
- The **same `.exe`** can run on any machine with a compatible CLR — that is what "managed code" buys you.
- A **compile error** = the compiler refuses to produce IL. A **runtime error/exception** = IL was produced, the program started, and something failed while executing.

**Machine language vs high-level language:** machine language is binary opcodes for one CPU family; high-level languages use **keywords** (`if`, `while`, `class`), **operators** (`+`, `==`), **punctuation** (`{ } ;`), and **syntax** (the grammar of how they combine). A **syntax error** is breaking that grammar — the compiler catches it.

```
if (x > 0)        ← keyword if, operator >, punctuation ( ) { }
{
    Console.WriteLine("positive");
}
```

---

## GUI and objects (Ch 1's preview of everything else)

- **GUI** — the user interacts with **graphical elements**: windows, icons, buttons, menus, dialog boxes, text boxes. Opposite: command line.
- **Event-driven program** — it sits waiting for **events** (click, keypress, form load) and runs the matching **event handler**. You do not write "step 1, step 2"; the user chooses the order. This is the single biggest mental shift from console programming.
- **Object** — a program component that **contains data** and **performs operations**. In C#: an object has **fields/properties** (data) and **methods** (operations). A **class** is the blueprint; an **object** is one instance built from it. (Full treatment: Ch 10, `docs/11`.)
- **Method** — a named block of code that performs a task. **Property** — a class member that looks like a variable to the outside but is implemented with methods. Both come back in Ch 10.

---

## The program development process (5 steps, memorise)

1. **Design the logic** — what should happen, in what order (pseudocode/flowchart).
2. **Create the user interface** — forms and controls.
3. **Write the code** — event handlers and classes.
4. **Test** — run it with normal, edge, and hostile input.
5. **Debug** — find and fix what testing exposed.

Exam phrasing: *"Vilket steg kommer först?"* → design the logic, not "write code". *"Vad gör man i testfasen?"* → kör programmet med avsiktligt valda indata.

---

## Traps

1. **RAM vs disk.** Program is *stored* on disk, *loaded into RAM* to run. Both statements can be true in different questions — read which one is asked.
2. **"The compiler translates C# directly to machine code."** False for C#: → IL, then JIT at runtime. (C and C++ do go straight to machine code; that is the contrast.)
3. **A byte is not a bit.** 8 bits. A `char` is 2 bytes in C# (UTF-16), not 1.
4. **GB = 1024 MB** in this book. Do not "correct" it to 1000 in the exam.
5. **GUI ≠ event-driven**, though they arrive together. GUI is *what* the user sees; event-driven is *how* the program is structured.
6. **Object ≠ class.** Class = blueprint; object = instance. The book's Ch 1 uses "object" loosely; from Ch 10 it is strict.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| hårdvara | hardware | physical devices |
| mjukvara | software | programs |
| arbetsminne | main memory / RAM | *flyktigt* = volatile |
| sekundärminne, lagring | secondary storage | *icke-flyktigt* |
| inmatningsenhet | input device | |
| utmatningsenhet | output device | |
| bearbetningsenhet, processor | CPU | |
| bit, byte | bit, byte | 8 bitar = 1 byte |
| binär | binary | base 2 |
| teckenkodning | character encoding | ASCII, Unicode |
| maskinkod, maskinspråk | machine code / language | |
| källkod | source code | |
| kompilator | compiler | |
| köra, utföra | run, execute | |
| kompileringsfel | compile-time error | *syntaxfel* is one kind |
| körtidsfel | runtime error | |
| undantag | exception | |
| grafiskt användargränssnitt | GUI | |
| händelsestyrd | event-driven | |
| objekt, klass, metod, egenskap | object, class, method, property | |


---

## Exercise — build it yourself

No lab for this chapter. Do this on paper:

1. Convert 7, 42, 100, 255 to 8-bit binary and back.
2. Write the five CPU components on paper, then explain RAM's two properties out loud.
3. Explain to an imaginary friend: "varför blir `int x = "5";` ett kompileringsfel men `int.Parse("hej")` ett körtidsfel?" (`int.Parse` means "turn this text into an `int`"; it can only fail when the program runs, because the text is not known until then. You will use it in `docs/04`.) If you can, you already understand Ch 3's whole problem.

> **No looking back yet.** If a line feels unfamiliar, the explanation above is the reference — that is normal while learning.

---

## Solution — compare after you finish

This chapter has no program, so the “solution” is a model answer. Compare your reasoning, not just the final numbers.

### 1. Binary conversions

| Decimal | 8-bit binary | Check |
|---:|---|---|
| 7 | `0000 0111` | 4 + 2 + 1 |
| 42 | `0010 1010` | 32 + 8 + 2 |
| 100 | `0110 0100` | 64 + 32 + 4 |
| 255 | `1111 1111` | 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 |

To go back, add the place values where the bit is 1. For example, `0010 1010` = 32 + 8 + 2 = 42. Eight bits give 2⁸ = 256 patterns, which is why an unsigned byte holds 0–255.

### 2. The five components

Input, output, CPU, main memory (RAM), and secondary storage.

RAM is **volatile** (loses its contents when power goes off) and **temporary** (it holds the program and data only while they are in use). Secondary storage — SSD, hard disk, USB — is non-volatile and keeps data without power.

### 3. Compile-time error vs runtime error

`int x = "5";` is a **compile-time** error because the compiler can see the types without running anything: the left side is `int`, the right side is `string`, and no implicit conversion exists (`CS0029`).

`int.Parse("hej")` is syntactically valid: the compiler sees “a method that takes a string and returns an int.” Whether `"hej"` is a number is not known until the program runs, so the failure is a **runtime** exception (`FormatException`).

That is the whole reason `TryParse` exists: it lets the program test the text instead of crashing. You will use it from `docs/04` onward.

---

## Exam check

1. Vilken komponent är **flyktig** och förlorar sitt innehåll när strömmen stängs av?
   a) hårddisken  b) RAM  c) processorn  d) USB-minnet

2. Vad producerar C#-kompilatorn?
   a) maskinkod direkt  b) IL (Intermediate Language)  c) Python-bytekod  d) en databas

3. Hur många bitar finns i en byte, och hur många värden kan en byte lagra (osignerad)?
   a) 4 bitar, 8 värden  b) 8 bitar, 128 värden  c) 8 bitar, 256 värden  d) 16 bitar, 65536 värden

4. Skriv talet 13 binärt med 8 bitar. Skriv sedan ASCII-koden för 'A' binärt (65).

5. Sant eller falskt: "C# är ett tolkat språk som körs rad för rad."
   Motivera med ett ord.

6. Vilket är det **första** steget i programutvecklingsprocessen enligt boken?
   a) skriva koden  b) skapa användargränssnittet  c) designa logiken  d) testa

---

### Key

1. **b.** RAM is volatile; disk and USB are non-volatile.
2. **b.** The C# compiler emits IL + metadata into an assembly; the CLR/JIT turns IL into machine code later.
3. **c.** 2⁸ = 256 values (0–255 unsigned; −128…127 signed).
4. `0000 1101` and `0100 0001`.
5. **False.** It is compiled to IL, then JIT-compiled to machine code. "Tolkat" would mean a runtime reads source text.
6. **c.** Design the logic first; the UI and code follow.

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 1.2 Hardware and software (CPU, RAM, disks, I/O) | 2–5 | **Read.** Learn the five components and RAM's two properties. |
| 1.3 How computers store data (bits, bytes, binary, ASCII/Unicode) | 6–10 | **Read.** Do the binary drills. |
| 1.4 How a program works (machine language, compiler, IL, CLR) | 11–17 | **Read twice.** Highest exam yield in the chapter. |
| 1.5 Graphical user interfaces | 18–19 | **Read.** 2 pages. |
| 1.6 Objects | 20–22 | **Read.** First appearance of class/object/method/property. |
| 1.7 The program development process | 23–26 | **Skim**, memorise the 5 steps. |
| 1.8 Getting started with Visual Studio | 27–48 | **Skip.** You did it in `docs/00`; come back only if a menu name confuses you. |

Next: `docs/03` — Ch 2, where you build the form for real and learn what an event handler actually subscribes to.
