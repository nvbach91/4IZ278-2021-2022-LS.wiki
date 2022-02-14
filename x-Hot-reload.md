## Návod ke zjednodušení vývojového procesu

abychom při vývoji nemuseli pokaždé změně v kódu mačkat F5, nastavíme skript, který to udělá za nás.

1. Stáhněte si tento soubor 
    - https://raw.githubusercontent.com/nvbach91/4IZ278-2021-2022-LS/main/www/nguv03/hotreloader.php
    - a dejte ho do složky **`C:\xampp\htdocs\4IZ278-2021-2022-LS\www\XNAME\`**.
2. Ve svých php zdrojácích vložte následující kód před ukončovacím tagem `</body>` (tj. relativní odkaz na `hotreloader.php` soubor podle toho, kde se nachází)
    ```php
    <?php require '../hotreloader.php'; ?>
    ``` 
3. Nezapomeňte tento kousek kódu odstranit před nahráváním na eso.vse.cz nebo vymažte obsah souboru `hotreloader.php` na serveru eso.vse.cz




