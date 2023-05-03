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
