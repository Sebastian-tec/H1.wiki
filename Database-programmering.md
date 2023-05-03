# Database programmering

### Målepinde

- Eleven kan kan anvende SQL Server Management Studio som værktøj.
![image](https://user-images.githubusercontent.com/111432890/235903837-16d84cb1-089a-4175-9d5c-fd600953d97d.png)
- Eleven kan anvende SQL syntaks der gør det muligt at manipulere databaser, views og tabeller, samt tilhørende data og datatyper (DDL og DML).  
```sql
CREATE VIEW Bookings AS
SELECT Booking.Dato AS Dato, Bruger.[Name] AS Bruger FROM Booking
JOIN Bruger ON Booking.BrugerId = Bruger.id
JOIN Maskine ON Booking.BrugerId = Maskine.id;
```
- Eleven kan gøre brug af ORM (Object Relational Mapping) til at opbygge databaser.  
```sql
CREATE TABLE Booking(
id INT IDENTITY(1,1) PRIMARY KEY,
Dato DATETIME,
BrugerId INT FOREIGN KEY REFERENCES Bruger(id),
MaskineId INT FOREIGN KEY REFERENCES Maskine(id)
);
```
- Eleven aflæse- og anvende mere end en SQL klausul.  
```sql
CREATE VIEW gmails AS
SELECT * FROM Bruger WHERE Mail LIKE '%@gmail.com';
```
- Eleven kan skrive supplerende dokumentation til database og SQL.  
Kodekommentarer skrives ved brug af `--` eller `/*` `/*` som kan være supplerende dokumentation.
- Eleven kan designe, dokumentere og implementere en mindre database med minimum 5 tabeller ved at gøre brug af en CLI.  
Eksempel på et enkelt tabel ved brug af kode som kan skrives i en CLI.
```sql
CREATE TABLE Bruger(
id INT IDENTITY(1,1) PRIMARY KEY,
[Name] NVARCHAR(25) NOT NULL,
Mail NVARCHAR(50) UNIQUE NOT NULL,
pw NVARCHAR(20) NOT NULL CHECK (LEN(pw) >= 5),
Oprettelse DateTime DEFAULT CURRENT_TIMESTAMP,
Konto DECIMAL,
VaskeriId INT FOREIGN KEY REFERENCES Vaskeri(id)
);
```



