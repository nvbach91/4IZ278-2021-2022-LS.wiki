# Cvičení 07 - I am a brain, Watson. The rest of me is a mere appendix.

## Povinná četba (na doma)
- https://github.com/4iz278/cviceni/tree/master/06-databaze
- https://github.com/4iz278/cviceni/tree/master/07-session-cookies
- https://github.com/4iz278/cviceni/tree/master/08-uzivatele

## Náplň cvičení
- [SQL injection](https://github.com/nvbach91/4IZ278-2021-2022-LS/blob/master/www/nguv03/cv07/sql-injection.php), [příklady](https://www.w3schools.com/sql/sql_injection.asp)
```php
$minPrice = $_POST['minPrice'];
// $minPrice = "0 OR 1 = 1; --";
// $minPrice = "0; DROP TABLE products; --";
$sql = "SELECT * FROM products WHERE price >= $minPrice LIMIT 5;";
$statement = $pdo->query($sql);
```
- Stránkování
- Cookies
- Session

## Bodovaná samostatná práce na cvičení (i doma)
- Vytvořte e-shop s následujícími funkcionalitami (zatím bez rozlišení role uživatele):
  - Uživatelská část
    - Výpis zboží z databáze v počtu max. 5 na 1 stránce se stránkováním.
    - Přihlášení uživatele pomocí cookies.
    - Stránka profilu uživatele.
    - Uživatel může přidávat zboží do košíku a zobrazit obsah košíku.
    - V košíku může odstranit přidané položky.
    - Odhlášení uživatele.
  - Administrační část
    - Přidávání nových zboží do katalogu.
    - Editace existujících zboží v katalogu.
    - Odstranění existujícího zboží z katalogu.

## Návod
- Vytvořte si novou tabulku `goods` v databázi s [touto strukturou](https://github.com/4iz278/cviceni/blob/master/07-session-cookies/07-schema.sql) a poté do ní nahrajte [tato data](https://github.com/4iz278/cviceni/blob/master/07-session-cookies/07-data.sql).
- Připravte si Bootstrap šablonu a vytvořte soubory pro `include` (header, footer). Hlavní část stránky bude tedy dynamická.
```php
<?php require __DIR__ . '/incl/header.php'; ?>
<main class="container">
    <!-- The main, dynamic content -->
</main>
<?php require __DIR__ . '/incl/footer.php'; ?>
```
- V rámci `header.php` vytvořte navigační pruh, kde budou odkazy na Domovskou stránku, Košík, Profil, Login, Logout. Podle stavu přihlášení vhodně zobrazte tyto odkazy. Stav přihlášení zjistíte podle cookie `name` (viz dále)
- Vytvořte soubor `index.php` kde budete vypisovat seznam zboží se stránkováním. Pro každé zboží použijte [Bootstrap komponentu Card](https://getbootstrap.com/docs/4.0/components/card/)
  - Stránkování funguje tak, že zjistíte celkový počet záznamů a celočíselně vydělíte počtem položek na jedné stránce. Výsledek dělení je počet stránek pro stránkování. Podle toho vygenerujete odkazy na tyto stránky. Např. počet položek je 56, tj. počet stránkování je 6 pokud máte 5 položek na jedné stránce.
  - Při zpracování stránek použijte parametr `offset`, který odpovídá pozici prvního zboží v celé databázi. Tuto hodnotu použijte pro skládání SQL dotazu. Použijte PDO prepared statement s pojmenovanými parametry.
```sql
-- http://localhost/cv07/index.php?offset=50
SELECT * FROM goods ORDER BY id DESC LIMIT 5 OFFSET 50
```
- Vytvořte stránku `login.php`, kde bude formulář pro přihlášení. Vstupní parametry zvalidujte a poté nasaďte cookie `name` s dobou vypršení 60 minut. Po přihlášení přesměrujte uživatele na hlavní stránku, kde již bude vidět, že je uživatel přihlášený (to zjistíte podle cookie `name`).
- Vytvořte soubor `logout.php`, kde zneplatníte cookie `name` tím, že jeho dobu vypršení nastavíte na současný moment. Poté přěsměrujte uživatele na hlavní stránku.
- V souboru `index.php` u generování zboží přidejte link na soubor `buy.php` s parametrem `id` zboží.
- Vytvořte soubor `buy.php`, kde nastartujete `session`. Zjistěte hodnotu `id` zboží a zkontrolujte v databázi, zda toto zboží existuje. Pokud ano uložte ho do košík `cart` v rámci proměnné `$_SESSION`, jinak vypište error. Poté přesměrujte uživatele na stránku `cart.php`
- Vytvořte stránku `cart.php`, kde si přečtěte všechny `id` zboží a podle nich načtěte záznamy zboží z databáze a vypište je do košíku.
- V rámci každého zboží v košíku umístěte odkaz na soubor `remove-item.php` s parametrem `id` zboží.
- Vytvořte soubor `remove-item.php`, kde odstraníte předanou hodnotu `id` z proměnné `$_SESSION` a přesměrujte uživatele zpět na stránku `cart.php`

- Vytvořte soubor `create-item.php`, kde bude formulář na vytváření nového zboží do katalogu. Po odeslání formuláře zpracujte vstupní data a uložte nový zbožní záznam do databáze pomocí SQL příkazu `INSERT`. Na hlavní stránce umístěte jeden odkaz na tuto stránku.

- Vytvořte soubor `edit-item.php`, kde bude formulář na editace existujícího zboží v katalogu. Zde si načtěte zboží podle `id` do formuláře. Po editaci a odeslání formuláře zpracujte vstupní data a uložte záznam do databáze pomocí SQL příkazu `UPDATE` a přesměrujte uživatele zpět na tuto stránku s hláškou o úspěšnosti editace.
- Vytvořte soubor `delete-item.php`, kde budete odebírat zboží z katalogu podle `id`. Použijte SQL příkaz `DELETE` a přesměrujte uživatele zpět na hlavní stránku.
- Vytvořte příslušné odkazy na tyto dvě stránky u jednotlivých produktů na hlavní stránce.

## That's all folks
- Ukázkové řešení: https://eso.vse.cz/~nguv03/cv07/
- 1 bod dostanete až po 
  - nahrání programu na GitHub přes PullRequest včetně odkazu https://eso.vse.cz/~xname/cv07/
  - jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2021-2022-LS/wiki/Postup-pro-odevzd%C3%A1n%C3%AD-prac%C3%AD-p%C5%99es-Pull-Request)
- termín odevzdání do příštího čtvrtka, ale dá se to stihnout na místě, pokud budete dávat pozor

```
--
-- Database: `nguv03`
--

-- --------------------------------------------------------

--
-- Table structure for table `goods`
--

CREATE TABLE `goods` (
  `id` int(11) NOT NULL,
  `name` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `price` double NOT NULL,
  `description` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `img` text COLLATE utf8mb4_unicode_ci NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

--
-- Dumping data for table `goods`
--

INSERT INTO `goods` (`id`, `name`, `price`, `description`, `img`) VALUES
(1, 'Tommy Atkins', 49.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://www.mango.org/wp-content/uploads/2017/11/kent-variety.jpg'),
(2, 'Ataulfo', 60.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://elbefruit.eu/wp-content/uploads/2018/07/tommy-variety-1.jpg'),
(3, 'Kent', 47.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://media.mercola.com/assets/images/foodfacts/mango-nutrition-facts.jpg'),
(4, 'Haden', 51.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://images-na.ssl-images-amazon.com/images/I/21jivLJsAeL.jpg'),
(5, 'Keitt', 39.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://betterhomegardening.com/wp-content/uploads/2015/05/pakistan-Ataulfo-mango.jpg'),
(6, 'Francine', 59.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStvS-QHWIlsLILy-fIIGXcxlb2jUIrXNDjKXs4eLbSJt4gJKLu'),
(7, 'Tommy Atkins 2', 49.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://www.mango.org/wp-content/uploads/2017/11/kent-variety.jpg'),
(8, 'Ataulfo 3', 60.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://elbefruit.eu/wp-content/uploads/2018/07/tommy-variety-1.jpg'),
(9, 'Kent 4', 47.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://media.mercola.com/assets/images/foodfacts/mango-nutrition-facts.jpg'),
(10, 'Haden 5', 51.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://images-na.ssl-images-amazon.com/images/I/21jivLJsAeL.jpg'),
(11, 'Keitt', 39.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://betterhomegardening.com/wp-content/uploads/2015/05/pakistan-Ataulfo-mango.jpg'),
(12, 'Francine 6', 59.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStvS-QHWIlsLILy-fIIGXcxlb2jUIrXNDjKXs4eLbSJt4gJKLu'),
(13, 'Tommy Atkins 7', 49.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://www.mango.org/wp-content/uploads/2017/11/kent-variety.jpg'),
(14, 'Ataulfo 8', 60.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://elbefruit.eu/wp-content/uploads/2018/07/tommy-variety-1.jpg'),
(15, 'Kent 9', 47.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://media.mercola.com/assets/images/foodfacts/mango-nutrition-facts.jpg'),
(16, 'Haden 10', 51.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://images-na.ssl-images-amazon.com/images/I/21jivLJsAeL.jpg'),
(17, 'Keitt 11', 39.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://betterhomegardening.com/wp-content/uploads/2015/05/pakistan-Ataulfo-mango.jpg'),
(18, 'Francine 12', 59.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStvS-QHWIlsLILy-fIIGXcxlb2jUIrXNDjKXs4eLbSJt4gJKLu'),
(19, 'Tommy Atkins 13', 49.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://www.mango.org/wp-content/uploads/2017/11/kent-variety.jpg'),
(20, 'Ataulfo 14', 60.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://elbefruit.eu/wp-content/uploads/2018/07/tommy-variety-1.jpg'),
(21, 'Kent 15', 47.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://media.mercola.com/assets/images/foodfacts/mango-nutrition-facts.jpg'),
(22, 'Haden 16', 51.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://images-na.ssl-images-amazon.com/images/I/21jivLJsAeL.jpg'),
(23, 'Keitt 17', 39.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://betterhomegardening.com/wp-content/uploads/2015/05/pakistan-Ataulfo-mango.jpg'),
(24, 'Francine 18', 59.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStvS-QHWIlsLILy-fIIGXcxlb2jUIrXNDjKXs4eLbSJt4gJKLu'),
(25, 'Tommy Atkins 19', 49.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://www.mango.org/wp-content/uploads/2017/11/kent-variety.jpg'),
(26, 'Ataulfo 20', 60.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://elbefruit.eu/wp-content/uploads/2018/07/tommy-variety-1.jpg'),
(27, 'Kent 21', 47.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://media.mercola.com/assets/images/foodfacts/mango-nutrition-facts.jpg'),
(28, 'Haden 22', 51.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://images-na.ssl-images-amazon.com/images/I/21jivLJsAeL.jpg'),
(29, 'Keitt 23', 39.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'http://betterhomegardening.com/wp-content/uploads/2015/05/pakistan-Ataulfo-mango.jpg'),
(30, 'Francine 24', 59.9, 'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.', 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStvS-QHWIlsLILy-fIIGXcxlb2jUIrXNDjKXs4eLbSJt4gJKLu');

--
-- Indexes for dumped tables
--

--
-- Indexes for table `goods`
--
ALTER TABLE `goods`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `goods`
--
ALTER TABLE `goods`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=31;
COMMIT;
```

```css
        .goods {
            display: flex;
            flex-wrap: wrap;
        }
        .good {
            width: 25%;
        }
        .img {
            height: 100px;
            background-size: contain;
            background-repeat: no-repeat;
            background-position: center;
        }
        .price {
            font-size: 32px;
        }
        .name {
            font-weight: bold;
        }
```