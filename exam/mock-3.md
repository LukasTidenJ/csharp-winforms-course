# Mock exam 3 — examensnivå

**20 frågor · 25 minuter · 12/20 för godkänt · inga hjälpmedel**

Den svåraste av de tre: flera frågor kräver att du trace:ar kod exakt. Två flervalsfrågor.

---

**Fråga 1.** Vad är IL (Intermediate Language)?

- A. maskinkod för x86
- B. ett mellanspråk som kompilatorn producerar och CLR/JIT kompilerar vidare
- C. ett annat namn för C#
- D. en fil med inställningar

**Fråga 2.** Varför är det olämpligt att anropa `this.Close()` i `Form1_Load`?

- A. det ger kompileringsfel
- B. formuläret stängs innan det hunnit visas, och programmet avslutas
- C. det stänger bara fönstret, appen fortsätter
- D. `Load` kan inte anropa metoder

**Fråga 3.** Vad skrivs ut?

```csharp
Console.WriteLine("3" + 4 + 5);
```

- A. `12`  B. `345`  C. `3 4 5`  D. `39`

**Fråga 4.** Vad returnerar `Math.Round(2.5)`?

- A. `3`  B. `2`  C. `2.5`  D. `0`

**Fråga 5.** Vad skrivs ut?

```csharp
bool a = false;
bool b = true;
Console.WriteLine(a || b && false);
```

- A. `True`  B. `False`  C. `true`  D. kompileringsfel

**Fråga 6.** Vad händer med följande `switch`?

```csharp
int x = 1;
switch (x)
{
    case 1: Console.Write("A");
    case 2: Console.Write("B"); break;
    default: Console.Write("C"); break;
}
```

- A. skriver `AB`
- B. skriver `B`
- C. kompileringsfel — `case 1` faller igenom utan `break`
- D. skriver `A`

**Fråga 7.** Vad skrivs ut?

```csharp
int i = 5;
do
{
    Console.Write(i);
    i++;
} while (i < 3);
```

- A. ingenting  B. `5`  C. `56`  D. `567`

**Fråga 8.** Vad skrivs ut?

```csharp
static void M(int[] a) { a[0] = 9; }

int[] x = { 1, 2, 3 };
M(x);
Console.Write(x[0]);
```

- A. `1`  B. `9`  C. `0`  D. kompileringsfel

**Fråga 9.** Vad skrivs ut?

```csharp
int[,] g = new int[2, 3];
Console.Write(g.Length);
```

- A. `2`  B. `3`  C. `5`  D. `6`

**Fråga 10.** Vad händer?

```csharp
List<int> l = new List<int> { 1, 2, 3 };
foreach (int n in l)
{
    if (n == 2) l.Remove(n);
}
```

- A. listan blir `{1,3}`
- B. `InvalidOperationException` — listan ändras under uppräkningen
- C. kompileringsfel
- D. oändlig loop

**Fråga 11.** Vad blir `"a,b,,c".Split(',').Length`?

- A. `2`  B. `3`  C. `4`  D. `5`

**Fråga 12.** Vad händer vid `dict["saknas"]` i en `Dictionary<string,int>`?

- A. returnerar `null`
- B. returnerar `0`
- C. kastar `KeyNotFoundException`
- D. lägger till nyckeln med värdet 0

**Fråga 13.** Vad händer?

```csharp
struct Point { public int X; }
List<Point> points = new List<Point> { new Point() };
points[0].X = 5;
```

- A. `points[0].X` blir 5
- B. kompileringsfel — en struct i en lista kan inte ändras direkt
- C. kastar `NullReferenceException`
- D. ingenting händer

**Fråga 14.** Klassen `Product` har bara konstruktorn `public Product(string name)`. Vad händer med `new Product()`?

- A. kompileringsfel — det finns ingen parameterlös konstruktor
- B. det fungerar, `name` blir `null`
- C. det kastar `ArgumentException`
- D. det anropar `Product(null)`

**Fråga 15.** Vad skrivs ut?

```csharp
Product a = new Product("Kaffe") { Price = 10m };
Product b = a;
b.Price = 99m;
Console.WriteLine(a.Price);
```

- A. `10`  B. `99`  C. `0`  D. kompileringsfel

**Fråga 16.** En kopieringskonstruktor gör `_items = other._items;` där `_items` är en `List<int>`. Vad är konsekvensen?

- A. en djup kopia
- B. en ytlig kopia — båda objekten delar samma lista
- C. kompileringsfel
- D. listan blir skrivskyddad

**Fråga 17.** Vad skrivs ut?

```csharp
class A { public string M() => "A"; }
class B : A { public new string M() => "B"; }

A x = new B();
Console.WriteLine(x.M());
```

- A. `A`  B. `B`  C. `AB`  D. kompileringsfel

**Fråga 18.** En klass deklarerar `: IStorable` men implementerar inte `Save()`. Vad händer?

- A. kompileringsfel — klassen uppfyller inte kontraktet
- B. metoden blir abstrakt automatiskt
- C. det kastar undantag först när `Save()` anropas
- D. ingenting, gränssnitt är valfria

**Fråga 19.** [flera svar] Vilka krav gäller för en förlängningsmetod?

- A. den måste ligga i en `static` klass
- B. metoden måste vara `static`
- C. första parametern måste ha `this`
- D. den måste ligga i samma namespace som den utökade typen

**Fråga 20.** Vad skrivs ut?

```csharp
List<int> nums = new List<int> { 1, 2, 3 };
var q = nums.Where(n => n > 1);
nums.Add(4);
foreach (int n in q) Console.Write(n);
```

- A. `23`  B. `234`  C. `1234`  D. ingenting — queryn kördes när den skapades

---

## Facit

1. **B.** C# → IL → JIT → maskinkod.
2. **B.** `Load` körs före visning; stängning där avslutar appen.
3. **B.** Strängen först → allt blir konkatenering: `"3" + 4 = "34"`, + 5 = `"345"`.
4. **B.** Banker's rounding: 2,5 avrundas till närmaste jämna tal, 2.
5. **B.** `&&` har högre prioritet: `b && false` = false; `false || false` = false.
6. **C.** `case 1` är icke-tom och saknar `break`; fall-through ger `CS0163`. C# tillåter inte avsiktlig fall-through mellan två icke-tomma case.
7. **B.** `do-while` är eftertest: kroppen körs en gång, sedan är 6 < 3 falskt.
8. **B.** Arrayer är referenstyper; metoden ändrar samma array.
9. **D.** 2 × 3 = 6 element totalt.
10. **B.** Uppräknaren upptäcker ändringen och kastar undantag.
11. **C.** Delarna är `"a"`, `"b"`, `""`, `"c"` — tomma poster behålls.
12. **C.** Indexeraren kastar för saknad nyckel; använd `TryGetValue`.
13. **B.** `points[0]` returnerar en kopia av structen; `CS1612`. Kopiera till en lokal, ändra, tilldela tillbaka.
14. **A.** Alla egna konstruktorer ersätter den implicita parameterlösa.
15. **B.** `b = a` kopierar referensen; samma objekt.
16. **B.** Listreferensen delas; ändringar syns i båda. Djup kopia kräver `new List<int>(other._items)`.
17. **A.** `new` gömmer metoden; anrop via basreferens går till basversionen. `override` hade gett `B`.
18. **A.** Gränssnittet är ett kontrakt; alla medlemmar måste implementeras.
19. **A, B, C.** Namnutrymmet spelar ingen roll så länge klassen är i scope (`using`).
20. **B.** Fördröjd exekvering: queryn körs vid `foreach`, efter `Add(4)`, och `n > 1` ger 2, 3, 4.

---

**Poäng:** ____ / 20. **Godkänt:** 12. Missade du 3, 5, 7, 13 eller 17: dessa är de klassiska fällorna — skriv in dem i `weak-spots.md` med en rad var.
