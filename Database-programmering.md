# Database programmering

### Målepinde

- Eleven kan kan anvende SQL Server Management Studio som værktøj.
- Eleven kan anvende SQL syntaks der gør det muligt at manipulere databaser, views og tabeller, samt tilhørende data og datatyper (DDL og DML). 
- Eleven kan gøre brug af ORM (Object Relational Mapping) til at opbygge databaser.
- Eleven kan gøre brug aflæse- og anvende mere end en SQL klausul. 
- Eleven kan skrive supplerende dokumentation til database og SQL. 
- Eleven kan designe, dokumentere og implementere en mindre database med minimum 5 tabeller ved at gøre brug af en CLI.

### Opsummering
- Udpenslet forklaring af JOIN klausul.
- Gøre brug af STRING_AGG().
- Lokale variabler i SQL.
- TRANSACTION med en eller flere funktionaliteter.
- Oprettelse og anvendelse af VIEW.
- CHECK med if statements i table kolonner. 
- Forklaring på bridge-tables og hvordan de kan bruges.


### Eksempler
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
```sql
CREATE VIEW Bookings AS
SELECT Booking.Dato AS Dato, Bruger.[Name] AS Bruger FROM Booking
JOIN Bruger ON Booking.BrugerId = Bruger.id
JOIN Maskine ON Booking.BrugerId = Maskine.id;
```
```sql
CREATE VIEW gmails AS
SELECT * FROM Bruger WHERE Mail LIKE '%@gmail.com';
```
```sql
CREATE TABLE Booking(
id INT IDENTITY(1,1) PRIMARY KEY,
Dato DATETIME,
BrugerId INT FOREIGN KEY REFERENCES Bruger(id),
MaskineId INT FOREIGN KEY REFERENCES Maskine(id)
);
```
