# Mock exam 1 — grundnivå

**20 frågor · 25 minuter · 12/20 för godkänt · inga hjälpmedel**

Försök att svara utan att titta i boken. Markera ett svar per fråga om inget annat anges. Skriv upp varje fel i `weak-spots.md` **innan** du rättar.

---

**Fråga 1.** Vad producerar C#-kompilatorn?

- A. maskinkod som processorn kör direkt
- B. Intermediate Language (IL), som CLR kompilerar vidare vid körning
- C. en Python-fil
- D. en textfil som Windows tolkar rad för rad

**Fråga 2.** Användaren klickar på en knapp. Vad händer?

- A. formulärets `Load`-händelse körs
- B. knappens `Click`-händelse körs och dess händelsehanterare anropas
- C. hela programmet kompileras om
- D. ingenting förrän man trycker Enter

**Fråga 3.** Vad skrivs ut?

```csharp
Console.WriteLine(9 / 2);
```

- A. `4,5`  B. `4`  C. `5`  D. `4.5`

**Fråga 4.** Vilken datatyp är lämpligast för ett pris i kronor?

- A. `int`  B. `double`  C. `decimal`  D. `string`

**Fråga 5.** Vad skrivs ut?

```csharp
int x = 5;
if (x > 3 && x < 10)
    Console.Write("A");
else
    Console.Write("B");
```

- A. `A`  B. `B`  C. `AB`  D. ingenting

**Fråga 6.** Vad är felet i raden?

```csharp
bool isReady = false;
if (isReady = true)
```

- A. inget fel
- B. `=` är tilldelning, inte jämförelse; villkoret blir alltid sant och `==` ska användas
- C. bool-värden kan inte jämföras
- D. `if` kräver parenteser runt villkoret

**Fråga 7.** Hur många gånger körs loopens kropp?

```csharp
for (int i = 1; i <= 5; i++)
{
    Console.WriteLine(i);
}
```

- A. 4  B. 5  C. 6  D. oändligt

**Fråga 8.** Vad returnerar anropet `Double(4)`?

```csharp
static int Double(int x)
{
    return x * 2;
}
```

- A. `2`  B. `4`  C. `8`  D. ingenting (void)

**Fråga 9.** Vad skrivs ut?

```csharp
int[] a = { 1, 2, 3, 4 };
Console.WriteLine(a.Length);
```

- A. `3`  B. `4`  C. `5`  D. `0`

**Fråga 10.** Vad gör `Array.Sort(a)`?

- A. returnerar en ny sorterad array
- B. sorterar arrayen `a` på plats
- C. sorterar bara strängar
- D. sorterar i fallande ordning

**Fråga 11.** Vad returnerar `"Visual C#".Substring(0, 6)`?

- A. `"Visual"`  B. `"Visual "`  C. `"Visua"`  D. `"C#"`

**Fråga 12.** Vad är skillnaden mellan en `struct` och en `class`?

- A. en struct är en värdetyp och kopieras vid tilldelning; en class är en referenstyp
- B. en struct kan inte ha metoder
- C. en class kan inte ha fält
- D. ingen skillnad

**Fråga 13.** Givet:

```csharp
enum Dag { Måndag, Tisdag, Onsdag }
```

Vad är `(int)Dag.Tisdag`?

- A. `0`  B. `1`  C. `2`  D. `"Tisdag"`

**Fråga 14.** [flera svar] Hur kan kod utanför klassen komma åt data i ett `private` fält?

- A. direkt med punkt, `objekt.fält`
- B. via en publik egenskap i klassen
- C. via en publik metod i klassen
- D. via `static`

**Fråga 15.** Vad gör `new` när man skriver `Product p = new Product();`?

- A. deklarerar variabeln `p`
- B. skapar ett objekt och anropar en konstruktor
- C. kopierar en befintlig produkt
- D. anropar `ToString()`

**Fråga 16.** Du lägger ett objekt i en `ListBox` och ser `Lab4.Product`. Vad saknas?

- A. en `ToString()`-override i klassen
- B. en konstruktor
- C. `public` på klassen
- D. `List<string>` i stället

**Fråga 17.** Vad skrivs ut?

```csharp
class A { public virtual string M() => "A"; }
class B : A { public override string M() => "B"; }

A x = new B();
Console.WriteLine(x.M());
```

- A. `A`  B. `B`  C. `AB`  D. kompileringsfel

**Fråga 18.** Vad innebär det att en klass är `abstract`?

- A. den kan inte instansieras med `new`
- B. den kan inte ärvas
- C. alla dess metoder är statiska
- D. den finns bara i minnet

**Fråga 19.** Vad är ett gränssnitt (interface)?

- A. ett kontrakt som en klass lovar att uppfylla
- B. en klass utan fält
- C. en abstrakt klass med kod
- D. en lista med konstanter

**Fråga 20.** Vad gör LINQ-metoden `Where`?

- A. filtrerar en sekvens och returnerar de element som matchar villkoret
- B. sorterar sekvensen
- C. transformerar varje element till ett nytt värde
- D. räknar antalet element

---

## Facit

1. **B.** Kompilatorn ger IL; CLR/JIT gör maskinkod per metod.
2. **B.** Klicket utlöser `Click`-delegaten, som anropar din hanterare.
3. **B.** `int / int` är heltalsdivision och trunkerar.
4. **C.** `decimal` har exakt decimalrepresentation; `double` avrundar binärt.
5. **A.** Båda villkoren är sanna.
6. **B.** `=` tilldelar. Eftersom `isReady` är `bool` kompilerar det, men villkoret blir alltid `true`. `==` jämför.
7. **B.** i = 1,2,3,4,5.
8. **C.** `4 * 2 = 8`.
9. **B.** Fyra element, index 0–3.
10. **B.** `Array.Sort` sorterar på plats; LINQ:s `OrderBy` returnerar en ny sekvens.
11. **A.** Startindex 0, längd 6 → `"Visual"`.
12. **A.** Struct = värdetyp (kopieras), class = referenstyp (referensen kopieras).
13. **B.** Enumen börjar på 0: Måndag 0, Tisdag 1.
14. **B, C.** Inkapsling: egenskaper och metoder är klassens publika yta; fältet självt är dolt.
15. **B.** `new` allokerar och kör en konstruktor.
16. **A.** `ListBox` anropar `ToString()`; utan override blir det typnamnet.
17. **B.** Virtuell dispatch väljer metod efter objektets faktiska typ.
18. **A.** Abstrakta klasser är ofullständiga och får inte instansieras.
19. **A.** Ett kontrakt med metoder/egenskaper som implementerande klasser måste tillhandahålla.
20. **A.** `Where` filtrerar; `Select` projicerar, `OrderBy` sorterar, `Count` räknar.

---

**Poäng:** ____ / 20. **Godkänt:** 12. Om du missade fråga 6, 12, 17 eller 18: läs `docs/04`, `docs/10`, `docs/13` igen — de är examens kärna.
