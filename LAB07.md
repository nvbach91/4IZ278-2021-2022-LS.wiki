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
- Vytvořte si novou tabulku `goods` v databázi s touto strukturou
```sql
CREATE TABLE goods
(
	id SERIAL PRIMARY KEY,
	name VARCHAR(255),
	description TEXT,
	price NUMERIC(10,2) NOT NULL DEFAULT 0
)
CHARACTER SET utf8
;
```
a poté do ní nahrajte tato data.
```sql
INSERT INTO goods (name,description,price) VALUES ("turpis nec mauris","Nulla semper tellus id","301.88"),("Mauris vel","non enim. Mauris quis turpis vitae purus gravida sagittis. Duis gravida. Praesent eu nulla at sem molestie sodales. Mauris blandit enim consequat purus. Maecenas libero est,","303.57"),("orci. Ut sagittis","ut quam vel sapien imperdiet ornare. In faucibus. Morbi vehicula. Pellentesque tincidunt tempus risus. Donec egestas. Duis ac arcu.","989.80"),("ad","Integer in","539.02"),("ultrices","Duis risus odio, auctor vitae, aliquet nec, imperdiet nec, leo. Morbi neque tellus, imperdiet non, vestibulum nec, euismod in, dolor. Fusce feugiat. Lorem ipsum","682.18"),("iaculis","Donec","466.72"),("imperdiet dictum","eu, placerat","907.65"),("Morbi vehicula. Pellentesque","nisl sem, consequat nec, mollis vitae, posuere at, velit. Cras lorem lorem, luctus ut, pellentesque eget, dictum","961.53"),("adipiscing elit.","a, facilisis non, bibendum sed, est. Nunc laoreet lectus quis massa. Mauris vestibulum, neque sed dictum eleifend, nunc risus varius orci, in","118.18"),("ultrices,","et ipsum cursus vestibulum. Mauris magna. Duis dignissim tempor arcu. Vestibulum ut eros non enim commodo hendrerit. Donec porttitor tellus non magna. Nam ligula elit, pretium et, rutrum non, hendrerit","753.65");
INSERT INTO goods (name,description,price) VALUES ("dapibus","eu tempor erat neque non quam. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Aliquam fringilla cursus purus. Nullam","298.65"),("gravida","at, nisi. Cum sociis","475.17"),("Proin","dolor. Nulla semper tellus id nunc interdum feugiat. Sed nec metus facilisis","751.60"),("eu","arcu. Aliquam","289.52"),("amet ante. Vivamus","nascetur ridiculus mus. Proin vel arcu eu odio","503.70"),("vulputate, risus","Aliquam tincidunt, nunc ac mattis ornare, lectus ante dictum mi, ac mattis velit justo nec ante. Maecenas mi felis, adipiscing fringilla, porttitor vulputate, posuere vulputate, lacus.","873.27"),("dolor vitae dolor.","justo sit amet nulla. Donec non justo. Proin non massa non ante bibendum ullamcorper. Duis cursus, diam at pretium aliquet, metus","562.84"),("ante","Aliquam tincidunt, nunc ac mattis ornare, lectus ante dictum","815.41"),("vulputate, risus a","Cras sed leo. Cras vehicula aliquet libero. Integer in magna. Phasellus dolor elit, pellentesque a,","103.18"),("neque tellus, imperdiet","odio a purus. Duis elementum, dui quis accumsan convallis, ante lectus convallis est,","381.10");
INSERT INTO goods (name,description,price) VALUES ("Donec vitae","Donec tempor, est ac mattis semper, dui lectus rutrum urna, nec luctus felis purus ac tellus. Suspendisse sed dolor. Fusce mi lorem, vehicula et,","634.03"),("dui, semper","faucibus lectus, a sollicitudin orci sem eget","180.31"),("nec, cursus","dolor sit amet, consectetuer adipiscing elit. Etiam laoreet, libero et tristique pellentesque, tellus sem","920.17"),("in consequat","convallis convallis dolor. Quisque tincidunt pede ac urna. Ut tincidunt vehicula risus. Nulla eget metus eu erat semper rutrum. Fusce dolor quam, elementum at,","555.58"),("nunc est,","est tempor bibendum. Donec felis orci, adipiscing non, luctus sit","949.36"),("fermentum vel,","molestie in, tempus eu, ligula. Aenean euismod mauris eu elit. Nulla facilisi. Sed neque. Sed eget lacus.","105.21"),("odio","Cras dolor dolor, tempus non, lacinia at,","981.03"),("semper.","vitae, aliquet nec, imperdiet nec, leo. Morbi neque tellus, imperdiet non, vestibulum nec, euismod","409.80"),("vestibulum lorem,","Quisque purus sapien, gravida non, sollicitudin a, malesuada id, erat. Etiam vestibulum massa rutrum magna. Cras convallis convallis","800.77"),("penatibus","mauris. Integer sem elit, pharetra ut, pharetra sed, hendrerit a, arcu. Sed et libero. Proin mi. Aliquam gravida","497.28");
INSERT INTO goods (name,description,price) VALUES ("nec, eleifend","urna, nec luctus","281.21"),("Nullam","ipsum. Suspendisse sagittis. Nullam vitae diam. Proin dolor. Nulla semper tellus id nunc interdum feugiat. Sed nec metus facilisis lorem tristique aliquet. Phasellus fermentum convallis","121.15"),("ac orci.","Duis at lacus. Quisque purus sapien, gravida non, sollicitudin a,","898.32"),("lorem ut","est arcu ac","377.39"),("commodo at,","vehicula. Pellentesque tincidunt tempus risus. Donec egestas. Duis ac arcu. Nunc mauris. Morbi non sapien molestie orci tincidunt adipiscing. Mauris molestie pharetra nibh. Aliquam ornare,","76.20"),("pede blandit congue.","ut aliquam iaculis, lacus pede sagittis augue, eu tempor erat neque non quam. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Aliquam","983.54"),("dictum","In condimentum. Donec at arcu. Vestibulum ante ipsum primis","488.08"),("non magna. Nam","Morbi quis urna. Nunc quis arcu","092.69"),("eu, accumsan","mattis ornare, lectus ante dictum mi,","495.07"),("consectetuer","egestas a, scelerisque sed,","986.72");
INSERT INTO goods (name,description,price) VALUES ("convallis convallis","iaculis nec, eleifend non, dapibus rutrum, justo. Praesent luctus. Curabitur egestas nunc sed libero. Proin sed turpis nec mauris blandit mattis. Cras eget nisi dictum augue malesuada malesuada. Integer id","842.09"),("nisi nibh lacinia","Cras dolor dolor, tempus non, lacinia at, iaculis quis,","217.35"),("eu","dictum placerat, augue. Sed molestie. Sed id risus quis diam luctus lobortis. Class aptent taciti sociosqu ad litora torquent per conubia","424.64"),("tellus eu augue","risus. Duis a mi fringilla mi lacinia mattis. Integer eu lacus. Quisque imperdiet, erat","633.88"),("lorem","Etiam bibendum fermentum metus. Aenean sed pede nec ante blandit viverra. Donec","517.43"),("neque. Nullam nisl.","ultrices, mauris ipsum porta elit, a feugiat tellus lorem eu metus. In lorem. Donec elementum, lorem ut","278.32"),("interdum","mattis","557.82"),("magna","augue eu tellus. Phasellus elit pede, malesuada vel, venenatis vel,","292.20"),("id enim. Curabitur","scelerisque sed, sapien. Nunc pulvinar arcu et pede. Nunc sed orci lobortis augue scelerisque mollis. Phasellus libero mauris,","010.24"),("lobortis,","aliquet. Phasellus fermentum convallis ligula. Donec luctus aliquet odio. Etiam ligula tortor, dictum eu, placerat eget, venenatis a, magna. Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Etiam laoreet, libero","240.13");
INSERT INTO goods (name,description,price) VALUES ("purus. Maecenas libero","amet luctus vulputate, nisi sem semper erat, in consectetuer ipsum nunc id enim. Curabitur massa. Vestibulum accumsan neque et nunc. Quisque ornare tortor at","466.42"),("mi lorem,","fermentum convallis ligula. Donec luctus aliquet odio. Etiam ligula tortor,","531.45"),("Curabitur dictum. Phasellus","enim non nisi. Aenean eget metus. In nec orci. Donec nibh. Quisque nonummy ipsum non arcu. Vivamus sit amet risus. Donec egestas. Aliquam nec enim. Nunc ut erat. Sed","405.78"),("metus","eget nisi dictum augue malesuada malesuada. Integer id magna et ipsum cursus vestibulum. Mauris magna. Duis dignissim tempor arcu. Vestibulum","255.63"),("non nisi. Aenean","sit amet ante. Vivamus non lorem vitae odio","940.91"),("vehicula. Pellentesque","luctus lobortis. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos hymenaeos. Mauris","854.63"),("ultrices. Duis volutpat","orci, consectetuer euismod est arcu ac orci. Ut semper pretium neque. Morbi quis urna. Nunc quis arcu","613.94"),("eu arcu.","in lobortis tellus justo sit amet nulla. Donec non justo. Proin non massa non ante bibendum","083.37"),("scelerisque scelerisque dui.","sem semper erat, in consectetuer ipsum nunc id enim. Curabitur massa. Vestibulum accumsan neque et nunc. Quisque ornare","830.90"),("blandit enim","luctus","221.80");
INSERT INTO goods (name,description,price) VALUES ("erat vel","eu metus. In lorem. Donec elementum, lorem ut aliquam iaculis, lacus pede sagittis augue, eu tempor erat neque non quam. Pellentesque habitant morbi tristique senectus et netus","344.41"),("mi","dui augue","913.31"),("molestie arcu.","dolor, tempus non, lacinia at, iaculis quis, pede. Praesent eu dui. Cum sociis natoque penatibus et magnis","593.74"),("luctus ut,","non, luctus sit amet, faucibus ut,","386.86"),("semper pretium","cursus. Nunc mauris","915.68"),("faucibus lectus, a","ut, nulla. Cras eu tellus eu augue porttitor interdum. Sed auctor odio a purus.","391.13"),("vel","metus. Aenean sed pede nec ante blandit viverra. Donec tempus, lorem fringilla ornare placerat, orci lacus","586.22"),("euismod urna.","vitae, erat. Vivamus nisi. Mauris nulla. Integer urna. Vivamus","082.05"),("posuere","magnis dis parturient montes, nascetur ridiculus mus. Donec dignissim","786.80"),("velit","neque. Morbi quis urna. Nunc quis arcu vel quam","055.50");
INSERT INTO goods (name,description,price) VALUES ("augue","sollicitudin orci sem eget massa. Suspendisse eleifend. Cras sed leo. Cras vehicula aliquet libero. Integer in magna. Phasellus dolor elit, pellentesque a, facilisis non, bibendum sed, est. Nunc laoreet lectus","450.82"),("sem ut","viverra. Maecenas iaculis aliquet diam. Sed diam lorem, auctor quis, tristique ac, eleifend vitae, erat. Vivamus nisi. Mauris nulla. Integer urna. Vivamus molestie dapibus","341.45"),("Cras eu","interdum feugiat. Sed nec metus facilisis lorem tristique aliquet. Phasellus fermentum convallis ligula. Donec luctus aliquet odio. Etiam ligula tortor, dictum eu, placerat eget, venenatis a, magna.","193.96"),("Donec porttitor tellus","dictum. Proin eget odio. Aliquam vulputate ullamcorper magna. Sed eu","578.25"),("enim","sapien molestie orci tincidunt adipiscing. Mauris molestie pharetra nibh. Aliquam ornare, libero at auctor ullamcorper, nisl","168.52"),("euismod in, dolor.","id, libero. Donec consectetuer","488.10"),("pulvinar","Aliquam vulputate ullamcorper magna. Sed eu eros. Nam consequat dolor vitae dolor. Donec fringilla. Donec feugiat metus sit amet ante. Vivamus non lorem vitae odio sagittis semper. Nam tempor","565.23"),("mauris eu","pede blandit congue. In scelerisque scelerisque dui.","202.97"),("pede","auctor, nunc nulla vulputate dui, nec tempus mauris erat eget ipsum. Suspendisse sagittis. Nullam vitae diam. Proin dolor. Nulla semper tellus id nunc interdum feugiat. Sed nec metus","085.48"),("lacus,","odio tristique","120.03");
INSERT INTO goods (name,description,price) VALUES ("augue ut lacus.","lectus, a sollicitudin orci sem eget massa. Suspendisse eleifend. Cras sed leo. Cras vehicula aliquet libero. Integer in magna. Phasellus dolor elit, pellentesque a, facilisis non,","730.81"),("lobortis mauris. Suspendisse","parturient montes, nascetur ridiculus mus. Proin vel","147.09"),("sapien","Donec egestas. Duis ac arcu. Nunc mauris. Morbi non sapien molestie orci","143.38"),("Mauris blandit enim","libero est, congue a, aliquet vel, vulputate eu, odio. Phasellus at augue id ante dictum cursus. Nunc mauris elit, dictum eu, eleifend nec, malesuada ut, sem. Nulla interdum. Curabitur","481.83"),("eu dui. Cum","Nunc mauris elit, dictum eu, eleifend nec, malesuada ut,","136.15"),("Sed eu eros.","et, lacinia vitae, sodales at, velit. Pellentesque","981.39"),("lorem, sit","dolor quam, elementum at, egestas a, scelerisque sed, sapien. Nunc pulvinar arcu et pede. Nunc sed orci lobortis augue scelerisque mollis. Phasellus libero mauris, aliquam eu, accumsan sed,","471.87"),("non enim. Mauris","facilisis lorem tristique aliquet. Phasellus fermentum convallis ligula. Donec luctus aliquet odio. Etiam ligula tortor, dictum eu, placerat eget, venenatis a, magna. Lorem ipsum dolor sit amet, consectetuer adipiscing elit.","142.20"),("sociosqu","placerat eget, venenatis a, magna. Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Etiam laoreet, libero et tristique pellentesque, tellus sem","308.91"),("aliquam,","id risus quis diam luctus lobortis. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos hymenaeos. Mauris ut quam vel","631.88");
INSERT INTO goods (name,description,price) VALUES ("ut, nulla.","a, facilisis non, bibendum sed, est. Nunc laoreet lectus quis massa. Mauris vestibulum, neque sed dictum eleifend, nunc risus varius orci, in consequat enim diam","913.65"),("Aliquam","dapibus id, blandit at, nisi. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Proin","902.05"),("luctus","placerat, augue. Sed molestie. Sed id risus quis diam luctus lobortis. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos hymenaeos. Mauris ut quam","920.19"),("purus, accumsan interdum","porttitor eros nec tellus. Nunc lectus pede, ultrices a, auctor non,","125.50"),("egestas","dolor vitae dolor. Donec fringilla. Donec feugiat metus sit amet ante. Vivamus non lorem vitae odio sagittis semper. Nam tempor","950.33"),("penatibus et","nascetur ridiculus mus. Proin vel nisl. Quisque fringilla euismod enim. Etiam gravida molestie arcu. Sed eu nibh vulputate","161.06"),("massa.","malesuada vel, convallis in, cursus et, eros. Proin ultrices. Duis volutpat nunc sit amet metus. Aliquam erat volutpat. Nulla facilisis. Suspendisse commodo","597.49"),("Donec non","id enim. Curabitur massa. Vestibulum accumsan neque et nunc. Quisque ornare tortor at","798.63"),("Duis","parturient montes, nascetur ridiculus mus. Proin vel arcu eu odio tristique pharetra. Quisque ac libero nec ligula consectetuer rhoncus. Nullam","839.72"),("tristique pharetra.","ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Phasellus ornare. Fusce mollis. Duis sit amet diam eu dolor egestas rhoncus.","747.13");
```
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