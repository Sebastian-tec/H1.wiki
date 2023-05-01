# Grundlæggende programmering

### Målpinde
- 1 Eleven kan anvende et programmeringssprog til at udarbejde mindre konsolprogrammer, herunder fejlfinde og teste dem.  
C# er et sprog jeg kan anvende til at udarbejde konsolprogrammer, hvor at visual studio som understøtter sproget har nogle hjælpsomme debug funktioner som nemt kan gøres brug af, såfremt løsningen ikke selv kommer.
- 2 Eleven kan vælge en hensigtsmæssig datatype til en opgave.  
Datatypen er altafgørende for hvor vidt den givne data bliver gemt ordentligt, datatyperne kan som eksempel indeholde tal eller tegn, så for at være sikker på at den specifikke type af data der skal indsættes i en variabel også kan 
```cs
int result =  10 / 3; // result = 3
double dec = 10 / 3; // result = 3.3333

internal int divider(int a, int b)
{
  return a / b;
}
```
- 3 Eleven kan oprette og gøre brug af både enkelt- og multidimensionelle arrays.  
Arrays er et perfekt redskab til at at gemme statiske tal/numre i. Måden et array defineres er ved at tilføje `[]` efter datatypen. Fordelen ved et array er, at den kan indeholde flere (men af samme datatype) værdier, så hvis man som eksempel skulle printe en tilfældig besked, ville men kunne have en variabel med alle værdier, i stedet for mange separate variabler. 
```cs
int[] arr = { 1, 2, 3, 4, 5, 6, 7, 8 };
Console.WriteLine($"First: {arr[0]}\nLast: {arr[arr.Length - 1]}"); // Output: 1 8
```
Multidimensionelle arrays er arrays der indeholder arrays. Jo flere arrays man har inde i sit "hoved" array, jo flere kommaer skal tilføjes i de 2 første brackets.
```cs
int[,] arrTest = 
    {
        { 1, 2, 3, 4 }, 
        { 1, 3, 9, 7 }
    };

Console.WriteLine(arrTest[1,2]); // Output: 9
```
- 4 Eleven kan erklære og anvende simple metoder.  
Metoder kommer til at gøre en verden til forskel når man lære at gøre brug af dem, såvel som at anvende dem korrekt. En metode består af et par grundlæggende komponenter: Access modifier, returntype, name og parameters. Access modifiers specificere hvor metoden kan tilgås fra, ved default er de `private`. Returntype returnere den datatype som er specificeret, medmindre det er en `void`, så returnere den ikke noget. Hvis man vælger at bruge en datatype i sin returntype, skal ens metode ende ud i `return x`. Navnet på metoden er der som sådan ikke så meget ved, det er dog anbefalet at den får et passende navn, og følger den case styling guide i det pågældende sprog. Parametre er det udegående data som kommer ind og kan bruges i metoden, såsom at kontrollere om et navn indeholder whitespace.
```cs
private bool IsValidName(string name)
{
    if (name.Any(char.IsWhiteSpace))
    {
        return false;
    
    return true;
}
```
- 5 Eleven kan diagrammere sit arbejde.  
Diagrammer såsom mockup, wireframe eller klassediagram har hvert sit formål. Et wireframe bruges lidt mere som et eksempel på UI, hvordan ser det ud hvis man trykker her eller gør sådan her. Et mockup viser processen af selve koden, hvad sker der hvis man trykker ja eller navnet ikke bliver godkendt i verifikationsprocessen. Use case er til at vise hvilke ting man kan bruge applikationen til som bruger og/eller administrator.
![image](https://user-images.githubusercontent.com/111432890/235080563-8454fcd9-4542-4cc4-9059-aea9681c420b.png)

- 6 Eleven kan benytte forskellige kontrolstrukturer.  
Kontrolstrukturer er et vigtigt punkt for sikkerheds- eller fejloptimering. Dette kan for eksempel være, at man gør brug af et while loop indtil man er helt sikker på at dataen var som forventet. En anden type kan være if statements eller do while. Her kontrolleres at den alder de skriver ind er en integer, da en alder ikke kan være et bogstav.
```cs
int age = 0;
do
{
    Console.Write("Write your age: ");
} while (!int.TryParse(Console.ReadLine(), out age));
```

- 7 Eleven kan erklære og bruge variable samt konstanter.  
Variabler er normalt opbygget med følgende rækkefølge: `datatype navn = værdi`, men variabler kan også blive udefineret. Man kan derudover tilføje access methods eller keywords. Et af disse eksempler kunne være `const` som fastsætter værdien til variablen når programmet køres. 
```cs
const double saldo = 0.00;
```
- 8 Eleven kan redegøre for brugen af kodekommentar.  
Kodekommentarer er et utrolig godt og næsten afgørende i et projekt. Hvis man arbejder sammen med en anden, ligegyldigt om man sidder med 2 meters mellemrum eller flere lande, er det en nødvendighed for at være sikker på, at den anden person har en chance for også at forstå hvad der er blevet lavet. Derudover kan det også hjælpe en selv, hvis man vender tilbage til et gammelt projekt. Kodekommentarer øger minimalt også debugging, da man generelt skriver hvad den nuværende metode eller linje skal gøre, så hvis det ikke stemmer overens med koden er det relativt iøjnefaldende. Man skal passe på ikke at skrive unødvendige lange kommentar.
```cs
// This line defines a const variable with my name
string const name = "Sebastian";
```
- 9 Eleven kan versionsstyre sit arbejde.  
Versionsstyring burde være- og er blevet normaliseret blandt udviklere, da det er med til at redde projekter som ellers var ved at ryge i vasken. Et eksempel kunne være at man ved et tilfælde har fået lavet en fejl i noget der allerede virker i troen om at alt var fint, så derfor pusher det til Github. Når det åbnes igen virker det ikke og man prøver at debug sig gennem hver linje, men i stedet skal man enten gå et commit tilbage, eller stille den nuværende og sidste commit op mod hinanden.
- 10 Eleven kan benytte et debugging-værktøj.  
I visual studio er der breakpoints som hjælper med at gå gennem linje fra linje, imens man kan se værdier fra variabler i bottom-toolbaren.
![image](https://user-images.githubusercontent.com/111432890/234851119-9e946a89-810f-44cc-b2cd-3f009719f663.png)

- 11 Eleven kan vælge hensigtsmæssige datatyper til variable og metoder.  
Alle datatype har sine unikke egenskaber, for eksempel er en `int` et heltal, altså der kan ikke være decimaler. i double/float kan der være decimaler og en string er flere characters samlet et sted, men det kunne også deles op i `char` som kun er et tegn. En boolean værdi er 0/1 som hver især er en bit værdi som enten vil visualisere falsk/sandt. Disse datatyper er gennemgående for variabler og metoder.
```cs
public string NameToLower(string name)
{
    return name.toLower();
}
```
- 12 Eleven kan erklære og oprette metoder i et objekt med og uden returværdi og parametre, samt gøre brug af disse.
Metoder i et objekt kan simplificere og strukture et projekt. I takt med at klasser bliver oprettet og objekter instantieret, er data og information noget som gerne skal kunne tilgås eller ændres alt afhængig af funktionaliteten. For ikke at have alle metoder i en fil da det hurtigt vil ende ud i mange linjer, bliver alt separeret ud til hver sin klasse. Det vil både gøre strukturen af projektet bedre, men lige så vel mere overskuelig for skribenten selv og dem der nu ellers skulle have sin del af projektet.
```cs
internal class Methods
{
    public int Name { get; set; }

    public string GreetName()
    {
        return $"Hello {Name}!";
    }
}

internal class Program
{
    static void Main(string[] args)
    {
        Methods methods = new Methods();
        methods.Name = "World";
        Console.WriteLine(methods.GreetName()); // output: Hello World!
    }
}
```

