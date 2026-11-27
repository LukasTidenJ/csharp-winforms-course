# 16 — Swedish–English glossary for the exam

> The exam is in Swedish; the code is in English. You lose marks for not recognising a term, not for bad Swedish. This list is the vocabulary that actually appears in Swedish C# courses and in the book.
>
> **How to use:** read a section, cover the English column, say the English term out loud. Then reverse. Do one section per day in the last week. The **false friends** section at the end is where most marks are lost — read it twice.

---

## Exam phrasebook (the stems you will see)

| Svenska | English | What to do |
|---|---|---|
| Förklara skillnaden mellan X och Y. | Explain the difference between X and Y. | Two sentences: what each is, then the distinguishing property. |
| Vad skrivs ut? | What is printed? | Trace line by line, write intermediate values. |
| Vad blir resultatet? | What is the result? | Same; watch types and integer division. |
| Vilket alternativ är korrekt? | Which option is correct? | One answer unless "flera" / "multi-select". |
| Ange … | State / give … | One word or one line; no essay. |
| Ge ett exempel på … | Give an example of … | One short code line is enough. |
| Sant eller falskt? | True or false? | If false, know *why* — sometimes asked. |
| Vad är felet i koden? | What is wrong with the code? | Name the error type + the fix. |
| Vilken datatyp passar? | Which data type fits? | Money → `decimal`, whole number → `int`, text → `string`. |
| Skriv en rad kod som … | Write one line of code that … | Exactly one statement. |
| Vad returnerar metoden? | What does the method return? | Trace the return value, not the output. |
| Rita / beskriv … | Draw / describe … | Boxes and arrows are fine. |

---

## 1. Program, tools, and the machine

| Svenska | English | Note |
|---|---|---|
| program | program | |
| programvara | software | |
| hårdvara | hardware | |
| applikation | application | |
| gränssnitt | interface / GUI | context decides |
| grafiskt användargränssnitt | graphical user interface (GUI) | |
| händelsestyrd | event-driven | |
| händelse | event | `Click`, `Load` |
| händelsehanterare | event handler | `btn_Click` |
| kontroll | control | a widget (Button, Label) |
| formulär | form | `Form1` |
| fönster | window | |
| knapp | button | |
| textruta | text box | `TextBox` |
| etikett | label | `Label` |
| kryssruta | check box | `CheckBox` |
| radioknapp | radio button | `RadioButton` |
| listruta | list box | `ListBox` |
| kombinationsruta | combo box | `ComboBox` |
| bildruta | picture box | `PictureBox` |
| panel / gruppruta | panel / group box | |
| meny | menu | |
| verktygsfält | toolbar | |
| egenskapsfönster | Properties window | |
| lösningsutforskaren | Solution Explorer | |
| verktygslådan | Toolbox | |
| felsökning | debugging | |
| brytpunkt | breakpoint | F9 |
| kompilera | compile | |
| köra | run | |
| bygga | build | |
| projekt | project | `.csproj` |
| lösning | solution | `.sln` |
| sammansättning | assembly | `.exe`/`.dll` |
| källkod | source code | |
| maskinkod | machine code | |
| kompilator | compiler | |
| körtid | runtime | |
| undantag | exception | |
| fel | error | |
| varning | warning | |
| syntaxfel | syntax error | |
| logiskt fel | logic error | |
| körtidsfel | runtime error | |

---

## 2. Data and types

| Svenska | English | Note |
|---|---|---|
| datatyp | data type | |
| heltal | integer | `int` |
| flyttal | floating-point number | `double` |
| decimaltal | decimal number | `decimal` for money |
| tecken | character | `char` |
| sträng | string | `string` |
| text | text | |
| boolesk / sanningsvärde | Boolean | `bool` |
| sant / falskt | true / false | |
| variabel | variable | |
| deklarera | declare | `int x;` |
| initiera | initialise | `int x = 0;` |
| tilldela | assign | `x = 5;` |
| tilldelning | assignment | |
| konstant | constant | `const` |
| literalt | literal | `42`, `"hej"` |
| standardvärde | default value | `0`, `null`, `false` |
| omvandla / konvertera | convert | |
| typomvandling | type conversion / cast | |
| implicit omvandling | implicit conversion | `int → double` |
| explicit omvandling | explicit conversion | `(int)3.9` |
| trunkera | truncate | drop decimals |
| avrunda | round | |
| heltalsdivision | integer division | `7 / 2 == 3` |
| rest | remainder | `%` |
| prioritet / precedens | precedence | |
| uttryck | expression | |
| sats | statement | |
| operator | operator | |
| operand | operand | |
| aritmetisk operator | arithmetic operator | `+ - * / %` |
| relationsoperator | relational operator | `> < >= <= == !=` |
| logisk operator | logical operator | `&& \|\| !` |
| sammansatt tilldelning | compound assignment | `+=`, `-=` |
| öka / minska | increment / decrement | `++`, `--` |
| prefix / postfix | prefix / postfix | `++x` / `x++` |
| noll | zero | |
| negativ | negative | |
| positiv | positive | |
| jämn / udda | even / odd | `n % 2 == 0` |
| medelvärde | average | |
| summa | sum | |
| kvadratrot | square root | `Math.Sqrt` |
| potens | power | `Math.Pow` |
| absolutbelopp | absolute value | `Math.Abs` |
| avrunda uppåt / nedåt | round up / down | `Math.Ceiling` / `Floor` |

---

## 3. Decisions and loops

| Svenska | English | Note |
|---|---|---|
| villkor | condition | |
| beslutsstruktur | decision structure | `if` |
| urvalssats | selection statement | `if`/`switch` |
| förgrening | branch | |
| nästlad | nested | |
| logisk och / eller / inte | and / or / not | `&&` / `\|\|` / `!` |
| kortslutning | short-circuit | `&&` stops early |
| jämförelse | comparison | |
| intervall | range | |
| giltig / ogiltig | valid / invalid | |
| validera | validate | |
| användarinmatning | user input | |
| upprepning / loop | loop | |
| iterationsstruktur | iteration structure | |
| villkorsstyrd loop | condition-controlled loop | `while` |
| antalsstyrd loop | count-controlled loop | `for` |
| eftertest | post-test | `do-while` |
| förtest | pre-test | `while`, `for` |
| oändlig loop | infinite loop | |
| räknare | counter | |
| ackumulator | accumulator | `sum += x` |
| hoppa över | skip | `continue` |
| avbryta | break | `break` |
| varv | iteration | |
| upprepa | repeat | |
| så länge | as long as | `while` |
| tills | until | |
| minst en gång | at least once | `do-while` |

---

## 4. Methods, scope, debugging

| Svenska | English | Note |
|---|---|---|
| metod | method | |
| anropa | call / invoke | |
| anrop | call | |
| parameter | parameter | in the declaration |
| argument | argument | in the call |
| returtyp | return type | |
| returnera | return | |
| returvärde | return value | |
| void | void | returns nothing |
| överlagra | overload | same name, different params |
| överlagring | overloading | |
| signatur | signature | name + parameter list |
| standardargument | default argument | `int x = 0` |
| namngivet argument | named argument | `M(x: 1)` |
| referensparameter | reference parameter | `ref` |
| utparameter | out parameter | `out` |
| värdeparameter | value parameter | default |
| kopiera | copy | |
| omfång / räckvidd | scope | |
| lokal variabel | local variable | |
| fält | field | class-level variable |
| skugga | shadow | local hides field |
| anropstrappa | call stack | |
| stack | stack | |
| heap | heap | |
| felsökare | debugger | |
| stega in / över / ut | step into / over / out | F11 / F10 / Shift+F11 |
| fortsätt | continue (debugger) | F5 |
| inspektera | inspect | |
| lokaler | Locals window | |
| anropsstack | Call Stack window | |

---

## 5. Arrays and collections

| Svenska | English | Note |
|---|---|---|
| matris / array | array | |
| element | element | |
| index | index | 0-based |
| nollbaserat | zero-based | |
| längd | length | `Length` |
| gräns | bound | |
| utanför gränserna | out of bounds | `IndexOutOfRangeException` |
| flerdimensionell | multidimensional | `[,]` |
| tvådimensionell | two-dimensional | |
| taggig | jagged | `[][]` |
| rad / kolumn | row / column | |
| lista | list | `List<T>` |
| samling | collection | |
| lägga till | add | `Add` |
| ta bort | remove | `Remove`, `RemoveAt` |
| infoga | insert | |
| söka | search | |
| linjär sökning | linear search | |
| binär sökning | binary search | requires sorted |
| sortera | sort | |
| stigande / fallande | ascending / descending | |
| vända | reverse | |
| kopiera en array | copy an array | |
| referens | reference | |
| alias | alias | two refs, one object |
| nyckel | key | dictionary |
| värde | value | dictionary |
| ordlista / uppslagsverk | dictionary | `Dictionary<K,V>` |
| nyckel–värde-par | key–value pair | |
| uppräkna | enumerate | `foreach` |
| genomlopp | traversal | |

---

## 6. Text

| Svenska | English | Note |
|---|---|---|
| teckensträng | string | |
| delsträng | substring | |
| sammanfoga | concatenate | `+`, `Join` |
| tolka | parse | |
| formatera | format | |
| formateringssträng | format string | `"C2"` |
| interpolation | interpolation | `$"{x}"` |
| citattecken | quotation mark | |
| escaped tecken | escape character | `\n`, `\"` |
| verbatim-sträng | verbatim string | `@"C:\"` |
| versaler / gemener | upper / lower case | |
| skiljetecken | delimiter / separator | |
| tokenisera | tokenize | `Split` |
| trimma | trim | `Trim()` |
| ersätta | replace | |
| innehåller | contains | |
| börjar med / slutar med | starts with / ends with | |
| förekomst | occurrence | |
| frekvens | frequency | |
| oföränderlig | immutable | `string` |
| föränderlig | mutable | `StringBuilder` |
| bygga upp | build up | |

---

## 7. Classes and OOP

| Svenska | English | Note |
|---|---|---|
| klass | class | |
| objekt | object | |
| instans | instance | |
| instansiera | instantiate | `new` |
| skapa | create | |
| konstruktor | constructor | |
| standardkonstruktor | default constructor | parameterless |
| parameteriserad konstruktor | parameterized constructor | |
| kopieringskonstruktor | copy constructor | |
| destruktor | destructor | not in this course |
| fält | field | |
| egenskap | property | |
| bakomliggande fält | backing field | |
| auto-egenskap | auto-property | `{ get; set; }` |
| get-metod / set-metod | getter / setter | |
| läsbar / skrivbar | readable / writable | |
| skrivskyddad | read-only | `get` only |
| åtkomstmodifierare | access modifier | |
| privat / offentlig / skyddad | private / public / protected | |
| inkapsling | encapsulation | |
| dölja | hide | |
| validering | validation | |
| invariant | invariant | always-true condition |
| metod | method | |
| statisk | static | |
| instansmedlem | instance member | |
| klassmedlem | class member | |
| arv | inheritance | |
| basklass | base class | |
| härledd klass | derived class | |
| underklass / överklass | subclass / superclass | |
| ärva | inherit | |
| åsidosätta | override | |
| överskugga | hide | `new` |
| virtuell | virtual | |
| abstrakt | abstract | |
| gränssnitt | interface | |
| implementera | implement | |
| kontrakt | contract | |
| polymorfism | polymorphism | |
| dynamisk bindning | dynamic dispatch | |
| typomvandling | cast | |
| förlängningsmetod | extension method | |
| aggregering | aggregation | has-a |
| komposition | composition | owns-a |
| samverkan | collaboration | |
| oföränderlig klass | immutable class | |
| föränderlig klass | mutable class | |
| anonymt objekt | anonymous object | |
| objektinitierare | object initializer | |

---

## 8. Files, exceptions, databases, LINQ

| Svenska | English | Note |
|---|---|---|
| fil | file | |
| sökväg | path | |
| relativ / absolut sökväg | relative / absolute path | |
| katalog / mapp | directory / folder | |
| läsa / skriva | read / write | |
| skriva över | overwrite | `CreateText` |
| lägga till | append | `AppendText` |
| ström | stream | `StreamWriter` |
| stänga | close | |
| resurs | resource | `using` |
| undantag | exception | |
| kasta | throw | |
| fånga | catch | |
| hantera | handle | |
| försök | try | |
| slutligen | finally | |
| felmeddelande | error message | |
| stackspårning | stack trace | |
| databas | database | |
| tabell | table | |
| rad / kolumn | row / column | |
| primärnyckel | primary key | |
| främmande nyckel | foreign key | |
| fråga | query | |
| sats | statement | |
| villkor | condition | `WHERE` |
| sortera | sort | `ORDER BY` |
| sammanfoga | join | |
| databunden | data-bound | |
| anslutningssträng | connection string | |
| delegat | delegate | |
| lambda-uttryck | lambda expression | |
| återanrop | callback | |
| fördröjd exekvering | deferred execution | |
| frågesyntax | query syntax | |
| metodsyntax | method syntax | |
| projektion | projection | `Select` |
| filtrering | filtering | `Where` |
| aggregering | aggregation | `Sum` |

---

## False friends and easy mixes

| Pair | Why it bites |
|---|---|
| `ref` vs `out` | `ref` must be assigned before the call; `out` must be assigned **inside** the method. |
| `const` vs `readonly` | `const` is compile-time, implicit static, only literals; `readonly` is runtime, per-instance (or static). |
| field vs property vs local | field = class-level data; property = accessor around data; local = inside a method. |
| `==` on strings vs objects | strings compare content; class objects compare references. |
| `Length` vs `Count` | arrays and strings use `Length`; `List<T>` uses `Count`; LINQ uses `Count()`. |
| `int` vs `double` vs `decimal` | whole numbers / measurements / money. Mixing `int`/`double` is fine; money is `decimal`. |
| overloading vs overriding | same class, different params vs derived class, same signature. |
| abstract vs virtual | must override vs may override. |
| interface vs abstract class | contract/no state/multiple vs shared code/single base. |
| `Show` vs `ShowDialog` | modeless vs modal. |
| `First` vs `FirstOrDefault` | throws vs default. |
| `OrderBy` vs `Sort` | returns new sequence vs sorts in place (`List.Sort`). |
| `Parse` vs `TryParse` | throws vs returns `bool`. |
| `WriteLine` vs `Write` | newline vs no newline. |
| `=` vs `==` | assignment vs comparison. |
| `&&` vs `&` | short-circuit vs always evaluates. |
| `i++` vs `++i` | value before vs after increment. |
| `break` vs `continue` | leave loop vs skip to next iteration. |
| `while` vs `do-while` | test before vs after (≥1 run). |
| `public` field vs property | no validation vs validation/encapsulation. |

---

## When you are one week out (suggested, not dated)

The course has no internal deadlines. Use this sequence whenever your exam is about a week away:

- **First four sessions:** one section per session, cover the English column, then reverse.
- **Then:** the false-friends table only. Write the pairs from memory.
- **Then:** read a mock exam in Swedish and underline every term you had to translate. Look those up here.
- **Last session:** the phrasebook + the false friends. No new material.
- **Exam:** if a term is unknown, look for the code in the question — the code usually disambiguates (`ref`, `virtual`, `=>` are language-independent).
