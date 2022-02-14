### Návod k použití serveru eso.vse.cz

0. Přístup k serveru **eso.vse.cz** je možný pouze ze školní sítě. Pokud se připojujete z domova, musíte se přihlásit do školní VPN pomocí Cisco Any Connect, viz https://internet.vse.cz/vpn/nastaveni-vpn/
1. Spusťte program WinSCP a připojte se pomocí:
    - Host name: **eso.vse.cz**
    - User name: **XNAME**
    - Password: **heslo do InSISu**
    - Pokud to nejde, může to být tím, že nemáte založený účet, v tom případě požádejte správci o jeho založení https://eso.vse.cz/faq/
2. Zde uvidíte složku **public_html**. Do této složky budete nahrávat veškeré zdrojové kódy a **NIKAM JINAM**.
    - např. jestli v ní máte `cv01/index.php`, tak tato stránka bude dostupná na https://eso.vse.cz/~xname/cv01/
3. Vedle složky **public_html** uvidíte soubor **mysql-heslo.txt**, ve kterém najdete **heslo** do své MySQL databáze a **http://eso.vse.cz/phpmyadmin**
