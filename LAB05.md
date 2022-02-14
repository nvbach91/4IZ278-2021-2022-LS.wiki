# Cvičení 05 - In Code We Thrust.

## Povinná četba (na doma)
- https://github.com/4iz278/cviceni/tree/master/04-objekty-II-validace
- https://github.com/4iz278/cviceni/tree/master/05-sql
- https://github.com/4iz278/cviceni/tree/master/06-databaze

## Náplň cvičení
- https://eso.vse.cz/~nguv03/cv05/oop/
- OOP **zapouzdření**
- OOP přetěžování metod
- OOP konstanty, statické proměnné a statické metody
- OOP abstraktní třídy a abstraktní metody
- OOP **dědičnost**
- OOP **rozhraní**
- OOP **polymorfismus**
- OOP magické metody
- phpMyAdmin
- SQL CREATE TABLE
```sql
CREATE TABLE Users (
    Name varchar(255),
    Age int,
    Email varchar(255) 
);
```
- SQL INSERT
```sql
INSERT INTO Users(Name, Age, Email) VALUES ('Nathan Drake', 38, 'nathan@drake.net');
INSERT INTO Users(Name, Age, Email) VALUES ('Samuel Drake', 42, 'samuel@drake.net');
INSERT INTO Users(Name, Age, Email) VALUES ('Elena Fisher', 34, 'elena@fisher.org');
INSERT INTO Users(Name, Age, Email) VALUES ('Victor Sullivan', 62, 'victor@sullivan.biz');
```
- SQL SELECT
```sql
SELECT * FROM Users;
SELECT Name, Email FROM Users;
SELECT * FROM Users WHERE Email = 'nathan@drake.net';
SELECT * FROM Users WHERE Age > 40;
```
- SQL UPDATE
```sql
UPDATE Users
SET Age = 39
WHERE Email = 'nathan@drake.net';
```
- SQL DELETE
```sql
DELETE FROM Users WHERE Email = 'nathan@drake.net';
```

## Bodovaná samostatná práce na cvičení (i doma)
- Vytvořte strukturu tříd a rozhraní pro práci s databázovým souborem. Struktura bude umožňovat operace jako čtení, zápis, změna a odstranění záznamů z souborů (příště už budeme pracovat s databází).

## Postup
- Vytvořte rozhraní `DatabaseOperations` s operacemi:
  - create (Create),
  - fetch (Read),
  - save (Update),
  - delete (Delete), jejichž implementace bude spočívat v skutečněm čtení, vytváření, modifikaci a mazání záznamů ze souboru a také vypisování hlášek o vykonaných operací, případně s předanými parametry.
- Vytvořte abstraktní třídu `Database` implementující toto rozhraní 
  - s výchozími konfiguračním vlastnostmi:
    - cesta ke složce databázových souborů
    - přípona databázových souborů
    - odělovač polí v databázovém souboru
  - s magickou metodou
    - `__construct` pro oznámení instancování konkrétní třídy
    - `__toString` pro výpis konfiguračních parametrů
- Vytvořte její podtřídy a naimplementujte zmíněné 4 metody ze rozhraní
  - pro práci s uživateli `UsersDB`.
  - pro práci produkty `ProductsDB`.
  - pro práci s objednávkami `OrdersDB`.
- V neposlední řadě otestujte vaše implementace vytvářením instancí a voláním jejich metod.
  - zavoláte třeba `create` a následně ověřte metodou `fetch`
- ukázka řešení: https://eso.vse.cz/~nguv03/cv05/oop/15-oopdatabase.php
- 1 bod dostanete až po 
  - nahrání programu na GitHub přes PullRequest včetně odkazu https://eso.vse.cz/~xname/cv05/
  - jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2021-2022-LS/wiki/Postup-pro-odevzd%C3%A1n%C3%AD-prac%C3%AD-p%C5%99es-Pull-Request)
- termín odevzdání do příštího čtvrtka, ale dá se to stihnout na místě, pokud budete dávat pozor