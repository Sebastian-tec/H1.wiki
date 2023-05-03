# Database programmering

### Målepinde

- Eleven kan kan anvende SQL Server Management Studio som værktøj.
![image](https://user-images.githubusercontent.com/111432890/235903837-16d84cb1-089a-4175-9d5c-fd600953d97d.png)
- Eleven kan anvende SQL syntaks der gør det muligt at manipulere databaser, views og tabeller, samt tilhørende data og datatyper (DDL og DML).  
Her er et eksempel på et view.
```sql
CREATE VIEW Bookings AS
SELECT Booking.Dato AS Dato, Bruger.[Name] AS Bruger FROM Booking
JOIN Bruger ON Booking.BrugerId = Bruger.id
JOIN Maskine ON Booking.BrugerId = Maskine.id;
```
- Eleven kan gøre brug af ORM (Object Relational Mapping) til at opbygge databaser.  
Dette tabel har referencer til de andre tabels og vil derfor virker som et bridge tabel.
```sql
CREATE TABLE Booking(
id INT IDENTITY(1,1) PRIMARY KEY,
Dato DATETIME,
BrugerId INT FOREIGN KEY REFERENCES Bruger(id),
MaskineId INT FOREIGN KEY REFERENCES Maskine(id)
);
```
- Eleven kan aflæse- og anvende mere end en SQL klausul.  
Her er der gjort brug af flere sql klausuler.
```sql
BEGIN TRANSACTION
DECLARE @BrugerId INT, @MaskineId INT, @Pris INT, @Konto INT;

SELECT @BrugerId = id, @Konto = Konto
FROM Bruger 
WHERE [Name] = 'Goldman Sachs'

SELECT @MaskineId = id, @Pris = Pris
FROM Maskine
WHERE [Name] = 'Siemons IClean';

IF (@Konto >= @Pris AND @BrugerId IS NOT NULL AND @MaskineId IS NOT NULL)
BEGIN
	INSERT INTO Booking (Dato, BrugerId, MaskineId) VALUES ('2023-02-02 12:00', @BrugerId, @MaskineId);

	UPDATE Bruger
		SET Konto = Konto - @Pris
		WHERE Id = @BrugerId
END
COMMIT TRANSACTION;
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



