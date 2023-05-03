# Objektorienteret programmering
- Eleven kan anvende et objektorienteret programmeringssprog til at udarbejde konsolprogrammer, der indeholder flere klasser og er i overensstemmelse med OOP koncpetet.  
På billedet kan det ses, at jeg både har flere filer i mit projekt, gør brug af fields og constructor.
![image](https://user-images.githubusercontent.com/111432890/235862798-1e4d859b-9c6a-49cd-b46d-a74e8747721a.png)

- Eleven har en grundlæggende viden om det valgte programmeringssprog/framework.  
Jeg kender både til syntaks, styling guide og lettere avanceret brug af C#
![image](https://user-images.githubusercontent.com/111432890/235863145-259008dc-3406-49bd-9e0d-1d673a25e013.png)

- Eleven kan definere og designe egne klasser  
Her er et eksempel på en `User` klasse, som har 4 fields og 2 forskellige constructors.
```cs
public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
    public string Mail { get; set; }
    
    public User()
    {

    }
    public User(int id, string name, int age, string mail)
    {
        Id = id;
        Name = name;
        Age = age;
        Mail = mail;
    }
}
```
- Eleven kan erklære og instantiere objekter.  
I dette eksempel vises der, hvordan den ovenstående klasse bliver instantieret i Program klassen med begge constructors.
```cs
internal class Program
{
    private static void Main(string[] args)
    {
        User user = new();
        User user = new(1, "Sebastian", 20, "mail@gmail.com");
    }
}
```
- Eleven kan redgøre for typer af collections og kan udpege hensigtsmæssigt i forhold til et behov.  
Der findes arrays som er en static size, de er gode hvis man ikke skal tilføje eller fjerne til det under runtime. List<type> er dynamic size og kan derfor blive modificeret i "runtime", som gør det nemmere at opdatere noget visuelt også. List har en masse funktioner til at modificere sin liste som gør den nemmere at arbejde med end et standard array. Dictionary er ligesom en List, men med en keyvalue også.
-  Eleven kan håndtere "exception handling"  
Her fremvises der et eksempel på at åbne en sql connection og have en catch som udskriver fejlen og lukker programmet.
```cs
try
{
    sql.Open();
} 
catch (Exception ex)
{
    Console.WriteLine($"Error: {ex}");
    throw;
}
```
- Eleven kan redegøre for OOP konceptetet såsom indkapsling, polymorfi og arv.  
Encapsulation kan både bruges til kode-optimering og sikkerhed. Et eksempel kunne være, at en klasse nedarver fra en anden, men får 2 fields med som ikke skal bruges, så kan man ændre access modifieren. Et eksempel på polymorfi kunne være som at override den normale ToString som kommer med når man laver en klasse.
```cs
public override string ToString()
{
    return $"[{Id}] Name: {Name} | Age: {Age} | Mail: {Mail}";
}
```
Arv kan gøres brug af ved nedarvning i en klasse og derved "inherit" fields mm.
```cs
public class Admin : User
{
    int Immunity { get; set; }
}

public override string ToString()
{
    return $"[{Id}] Name: {Name} | Age: {Age} | Mail: {Mail}";
} 
```
- Eleven kan udarbejde en applikation som gør brug af OOP konceptet.  
Repo eksempel: https://github.com/Sebastian-tec/Galactica
Billede eksempel: [![image](https://user-images.githubusercontent.com/111432890/235869957-2a7a7631-732e-41b2-9fe4-b51388d95704.png)](https://github.com/sebastian-tec/Library)

- Eleven kan implementere abstrakte klasser og metoder.  
Abstrakte klasser kan bruges til inheritance, men ikke instantieres.
```cs
public abstract class test
{
    public virtual void Greeting()
    {
        Console.WriteLine("Greetings!");
    }
}
internal class test2 : test
{
    public override void Greeting()
    {
        Console.WriteLine("Greetings from test2!");
    }
}
internal class test3 : test2
{
    public override void Greeting()
    {
        Console.WriteLine("Greetings from test3!");
    }
}

```

- Eleven kan skelne mellem override og overload af metoder.  
Override overskrider funktionens kode og parameter, hvorimod overload tilføjer flere funktioner, såsom at sige objekt + objekt = nyt objekt.