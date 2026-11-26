# Mock exam 2 — medelnivå

**20 frågor · 25 minuter · 12/20 för godkänt · inga hjälpmedel**

Blandade begrepp och kodtracing. En fråga är flervalsfråga — den är markerad.

---

**Fråga 1.** Vilken del av datorn utför maskininstruktioner?

- A. hårddisken  B. CPU  C. RAM  D. skärmen

**Fråga 2.** Vad är skillnaden mellan en kontrolls `Name` och `Text`?

- A. ingen
- B. `Name` är identifieraren i koden; `Text` är det användaren ser
- C. `Text` används i koden; `Name` visas
- D. `Name` finns bara för formulär

**Fråga 3.** Vad skrivs ut?

```csharp
Console.WriteLine(7 % 3);
```

- A. `0`  B. `1`  C. `2`  D. `2,33`

**Fråga 4.** Vad returnerar `int.TryParse("abc", out int n)` och vad blir `n`?

- A. `true`, `n = 0`
- B. `false`, `n = 0`
- C. `false`, `n = "abc"`
- D. det kastar `FormatException`

**Fråga 5.** Vad skrivs ut?

```csharp
int x = 10;
if (x > 5)
{
    if (x < 8)
        Console.Write("A");
    else
        Console.Write("B");
}
```

- A. `A`  B. `B`  C. `AB`  D. ingenting

**Fråga 6.** Vilken operator kräver att **båda** villkoren är sanna?

- A. `||`  B. `&&`  C. `!`  D. `|`

**Fråga 7.** Vad skrivs ut?

```csharp
int i = 0;
while (i < 3)
{
    Console.Write(i);
    i++;
}
```

- A. `012`  B. `123`  C. `0123`  D. `0`

**Fråga 8.** Vad är skillnaden mellan `ref` och `out`?

- A. ingen
- B. `ref` måste vara tilldelad före anropet; `out` måste tilldelas inuti metoden
- C. `out` används bara för klasser
- D. `ref` returnerar ett värde

**Fråga 9.** Vad händer?

```csharp
int[] a = new int[3];
Console.WriteLine(a[3]);
```

- A. skriver `0`
- B. kastar `IndexOutOfRangeException`
- C. kastar `NullReferenceException`
- D. kompileringsfel

**Fråga 10.** Vad gör följande kod?

```csharp
List<int> l = new List<int>();
l.Add(5);
```

- A. skapar en array med fem element
- B. skapar en tom lista och lägger till talet 5
- C. lägger till fem nollor
- D. kompileringsfel

**Fråga 11.** Vad returnerar `"Hello".IndexOf("l")`?

- A. `1`  B. `2`  C. `3`  D. `-1`

**Fråga 12.** Vad gör `DateTime.Now.AddDays(1)`?

- A. ändrar `Now` permanent
- B. returnerar ett nytt `DateTime`-värde, ett dygn senare
- C. lägger till en timme
- D. kastar ett undantag

**Fråga 13.** [flera svar] Vilka påståenden om en `Dictionary<string, int>` är sanna?

- A. den lagrar nyckel–värde-par
- B. `dict["saknas"]` returnerar `null` om nyckeln saknas
- C. `TryGetValue` kan användas för att undvika undantag
- D. ordningen på elementen är garanterat densamma som insättningsordningen

**Fråga 14.** Vad kännetecknar en konstruktor?

- A. den har klassens namn och ingen returtyp
- B. den har klassens namn och returnerar objektet
- C. den är alltid `void`
- D. den anropas manuellt efter `new`

**Fråga 15.** Vad innebär `static` för ett fält?

- A. en kopia per objekt
- B. en kopia för hela klassen, delad av alla objekt
- C. fältet kan inte ändras
- D. fältet är privat

**Fråga 16.** Vad gör `p?.Name` om `p` är `null`?

- A. kastar `NullReferenceException`
- B. returnerar `null` i stället för att kasta
- C. returnerar `""`
- D. kompileringsfel

**Fråga 17.** Vad krävs för att en härledd klass ska kunna åsidosätta en metod med `override`?

- A. basmetoden måste vara `virtual` eller `abstract`
- B. basmetoden måste vara `static`
- C. den härledda klassen måste vara `sealed`
- D. metoden måste returnera `void`

**Fråga 18.** Vad menas med polymorfism?

- A. att en klass har många fält
- B. att samma metodanrop kan ge olika beteende beroende på objektets faktiska typ
- C. att man ärver flera basklasser
- D. att man gömmer fält

**Fråga 19.** Hur många basklasser kan en C#-klass ärva?

- A. en  B. två  C. obegränsat  D. inga

**Fråga 20.** Vad gör LINQ-metoden `Select`?

- A. filtrerar bort element
- B. transformerar/projicerar varje element till ett nytt värde
- C. sorterar elementen
- D. räknar elementen

---

## Facit

1. **B.** CPU:n utför instruktionerna; RAM lagrar, disken lagrar beständigt.
2. **B.** `Name` = kodidentifierare, `Text` = synlig text.
3. **B.** 7 = 2·3 + 1.
4. **B.** `TryParse` returnerar `false` och sätter `n` till standardvärdet 0.
5. **B.** 10 > 5, men 10 < 8 är falskt → else.
6. **B.** `&&` = logiskt och; `||` = eller.
7. **A.** 0, 1, 2 skrivs; sedan är i = 3.
8. **B.** `ref` är in/ut och kräver initiering; `out` är ut och kräver tilldelning i metoden.
9. **B.** Giltiga index är 0–2.
10. **B.** `List<int>` är tom tills `Add` anropas.
11. **B.** Index: H0 e1 l2 l3 o4 → första `l` på 2.
12. **B.** `DateTime` är oföränderlig; metoden returnerar ett nytt värde.
13. **A, C.** B är falsk — indexer kastar `KeyNotFoundException`; D är falsk — ordningen är inte garanterad.
14. **A.** Namnet och ingen returtyp, inte ens `void`.
15. **B.** Statiskt = klassnivå, en kopia, nås via klassnamnet.
16. **B.** Null-villkorlig operator kortsluter till `null`.
17. **A.** `virtual` (eller `abstract`) i basen + `override` i härledd klass.
18. **B.** Dynamisk bindning: rätt metod väljs vid körning.
19. **A.** Enkel arv; multipla kontrakt via gränssnitt.
20. **B.** `Select` projicerar; `Where` filtrerar.

---

**Poäng:** ____ / 20. **Godkänt:** 12. Missade du 13 eller 17: `docs/10` och `docs/13` har tabellerna du behöver.
