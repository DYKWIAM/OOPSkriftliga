# Skriftlig Examination - Introduktion till C#

**Kursnamn**: Introduktion till C#  
**Examination av**: Läranderesultat 1, 2 och 3 (Kunskaper)  
**Betyg**: Icke Godkänt (IG) eller Godkänt (G)  
**Tidsåtgång**: Ca 3-4 timmar  
**Inlämning**: Senast söndag den 9 november (23:59)  
**Format**: Kopiera den här filen och skriv svaren här inne.

---

**Elevens namn**: Masoud Dehdar

---

## Instruktioner

- Svara på alla frågor med egna ord
- Det är inte tillåtet att använda AI i sina svar.
- Alla inlämningar kontrolleras i ett antiplagiat-verktyg. Fusk kan leda till disciplinära åtgärder och risk för avstängning.
- Förklara tydligt och koncist - inga långa utläggningar krävs
- Ge korta kodexempel endast där det efterfrågas (oftast räcker 1-3 rader)
- Strukturera dina svar tydligt med rubriker
- Försök att använda korrekt terminologi.
- Det är okej att använda kursmaterial och anteckningar

---

## Del 1: Objektorienterad programmering i C# (Läranderesultat 1)

### Fråga 1 - Grundläggande OOP

**Vad är objektorienterad programmering?** Förklara med egna ord vad OOP innebär och ge minst två fördelar med att använda OOP.

med OOP vi kan konceptualisera ett problem eller en tanke, vi kan skapa en objekt från ett koncept. Fördelarna är att vi kan hantera objektet lätt och skilja lägga till eller
använda det med den logiken vi vill.

### Fråga 2 - Klasser och Objekt

**.**
a) Förklara skillnaden mellan en klass och ett objekt, använd gärna en analogi från verkligheten för att illustrera din förklaring.
b) Vad innebär det om en klass benämns static? Ex: `public static class File`

a) ett objekt är då en instace av en klass, till exempel vi har en blueprint på hur en bil ska skapas med metoder, fält, etc det är då en klass, när vi har skapat bilen då är bilen en objekt.
B) "public" den är tillgängligt utanför klassen, "static" att det finns bara en av denna klassen, vi kan inte skapa nya genom new().
Allting i en static klass måste vara static också, och vi använder en static som den är.

### Fråga 3 - Konstruktorer

**Vad är en konstruktor och vad används den till?** Förklara vad som händer när man skapar ett nytt objekt med `new` keyword.

en konstruktör är den metoden som man använder för att initialize en klass.
den kan ta parametrar eller inga. New = skapar och kallar på konstrukt och sen returnerar referens till de skapade
klassen i det här fallet.
det är liknande i c++.

### Fråga 4 - Properties och Fields

**Förklara skillnaden mellan ett field och en property i C#.** Ge exempel på när man bör använda respektive.

field är en "fält" med data t.ex int x, detta är mest för det interna användning eller om man vill gömma data.
property är field som har get/set, detta är om data ska valideras eller hämtas utifrån.
t.ex int counter = 10; public string name{get;set;}

### Fråga 5 - Inkapsling

**Vad är inkapsling (encapsulation) och varför är det viktigt?** Förklara skillnaden mellan `private` och `public`, och när man bör använda vad.

encapsulation är då att kunna skydda eller gömma data, t.ex genom anonyma funktioner, gömda returns eller fields samt public eller private.
public kan ses utifrån och användas av andra men private kan bara hanteras inne i klassen.
oftas när data eller field behöver/ska inte ändras.

private på email adress,  public account balance ! 
### Fråga 6 - Metoder

**Förklara följande:**

a) Vad är skillnaden mellan en metod som returnerar något (t.ex. `int`) och en `void` metod?  
b) Vad innebär det att en metod är `static`?

a)en method som har en return value måste returnera det som förväntas t.ex public int x(y){return y+1;};
en void returnerar inget.
b) static method är som staic class en för sig själv, används utan instance och används mest för kapsylering samt för saker och ting som är inte
"state dependent" alltså som är statisk.

## Del 2: Applikationstyper (Läranderesultat 2)

### Fråga 7 - Applikationstyper i .NET

**C# och .NET kan användas för att bygga olika typer av applikationer.**

a) Nämn minst tre olika typer av applikationer man kan bygga med C# och .NET (t.ex. console)  
b) Beskriv kort vad dessa applikationstyper har för syfte.

---

### Fråga 8 - Konsolapplikationer

**Vi har fokuserat på konsolapplikationer (Console Application) i kursen.**

a) Vad är en konsolapplikation?  
b) Ge ett exempel på när en konsolapplikation kan vara lämplig att använda.

a) en app i console/terminalen som har tillgång till basics input/output
b) för att lära sig, för Utilities & Tools och för debugging ! 

## Del 3: Datatyper i C# (Läranderesultat 3)

### Fråga 9 - Primitiva Datatyper

**Beskriv följande datatyper och när man använder dem:**

a) `int` heltal, age,telefon nr
b) `double` decimal tal, när man vill ha mer korrekta siffror, eller mer decimaler
c) `string`  för text, namn, efternamn
d) `bool`  för true/false, on/off

Förklara också skillnaden mellan `int` och `double`.
double kan hålla i mer antal siffror än int, för double är då double int = 64 bits.


### Fråga 10 - Stark typning

**C# är ett starkt typat språk, medan JavaScript är löst typat.**

a) Vad innebär det att ett språk är starkt typat?  
b) Ge ett exempel på en fördel med stark typning som du märkt av i C#.

a) Alla typer måste vara känd innan vi kompilerar, t.ex om nånting är int så måste den vara en heltal och inte string.
b)det gör språket mer säkrare och förutsägbar.

### Fråga 11 - Arrays och Listor

**Förklara skillnaden mellan en array och en `List<T>` i C#.**

a) När bör man använda en array?  när typen är känd, vi vet t.ex att vi ska hålla på med hel tal.
b) När bör man använda en `List<T>`?  när vi ska hantera objekt eller typen är inte känd.
c) Skriv ett kort kodexempel (1-3 rader) som visar hur man lägger till ett element i en `List<int>`.

List nr = new List(); nr.add(10);

### Fråga 12 - Dictionary

**Vad är en `Dictionary<TKey, TValue>` och när är den användbar?**

Förklara med egna ord och ge två exempel på scenarion där Dictionary är ett bra val (inget kodexempel krävs).

det är en key-value pair mappning av data. används när key-value storage behövs, när man vill ha snabbt checkups uteefter id eller unika keys så är dictionary bra.

### Fråga 13 - LINQ

**Vad är LINQ och vad används det till?**

Ge exempel på minst två LINQ-metoder du använt (t.ex. `Where`, `Select`, `OrderBy`, `Count`, etc.) och förklara kort vad de gör.

LINQ är Entity ORM som låter oss prata med databasen utan att använda ADO.
var adults = context.Users.Where(u => u.Age > 18); den tittar i tabellen Users varje rad där den nuvarande raden är > 18
var adults = context.Users.Where(u => u.Age > 18).Take(10);  här säger vi ta 10, samma som limit = 10;

## Inlämning och Bedömning

### Format

- Dokument i **PDF-format**
- Tydliga rubriker för varje fråga (Fråga 1, Fråga 2, etc.)
- Kodexempel (där det efterfrågas) ska vara formaterade med monospace font
- Skriv ditt **namn och datum** överst i dokumentet

### Bedömning

#### Godkänt (G)

För att få **Godkänt** krävs att du:

- Besvarar **alla 13 frågor**
- Visar förståelse för grundläggande koncept
- Ger tydliga förklaringar med egna ord
- Använder korrekt terminologi
- Ger kodexempel där det efterfrågas (behöver inte vara perfekt, men ska visa förståelse)

#### Icke Godkänt (IG)

Du får **Icke Godkänt** om:

- Flera frågor är obesvarade eller mycket ofullständiga
- Svaren visar grundläggande missförstånd av koncept
- Svaren är uppenbart kopierade från AI eller andra källor utan egen förståelse
- Svaren är så kortfattade att de inte visar förståelse

**Vid gränsfall**: Om du är nära G men några svar är otillräckliga kan du få möjlighet att komplettera specifika frågor.

---

## Tips för att lyckas

- Börja med frågorna du känner dig säkrast på
- Svara koncist - kvalitet över kvantitet
- Läs igenom dina svar innan inlämning
- Börja i tid - du har två veckor på dig
- Fråga på lektioner om något är oklart

**Kom ihåg**: Det viktiga är att du visar att du **förstår** koncepten, inte hur mycket du skriver. Tydliga, korta förklaringar är ofta bättre än långa utsvävningar.

---

## Hjälp och resurser

### Tillåtet

- Använda kursmaterial och dina egna anteckningar
- Titta på kod du själv skrivit under kursen
- Använda C# dokumentation (docs.microsoft.com)
- Fråga läraren om du inte förstår vad en fråga betyder
- Man får också använda AI för egen inlärning

### Inte tillåtet

- Kopiera svar från ChatGPT eller andra AI-verktyg
- Kopiera svar från klasskamrater eller internet
- Låta någon annan skriva dina svar

---

**Lycka till! 🚀**