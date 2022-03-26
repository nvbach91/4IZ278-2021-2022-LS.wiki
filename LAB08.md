# Cvičení 08 - There is nothing more deceptive than an obvious fact.

## Povinná četba (na doma)
- https://github.com/4iz278/cviceni/tree/master/06-databaze
- https://github.com/4iz278/cviceni/tree/master/07-session-cookies
- https://github.com/4iz278/cviceni/tree/master/08-uzivatele

## Náplň cvičení
- local authentication
![hash](https://user-images.githubusercontent.com/20724910/55518332-e681ba00-5673-11e9-9d40-39959da23425.png)
- hašovací funkce, hašování a osolení hesel při registraci
- rainbow table
- autentizace - zjištění totožnosti uživatele
- autorizace - rozlišení rolí uživatelů
- datum a čas: 
  - date, timezone, Y, m, d, l, H, h, i, s, a, mktime, strtotime, 
  - Y-m-d H:i:s (YYYY-MM-DD HH:mm:ss) do MySQL
  - konstanty formátů datumu
  - https://www.w3schools.com/php/php_ref_date.asp

## Bodovaná samostatná práce na cvičení (i doma)
- Vytvořte registrační stránku, kde pro registraci budete vyžadovat pouze email a heslo. Heslo ukládejte do databáze v zahašované podobě.
- Při ukládání uživatele z registrace defaultně přidejte stupeň oprávnění 1 (běžný uživatel)
- Zaregistrujte se několik krát a ručně v phpMyAdmin u jednoho z nich změňte stupeň oprávnění (`privilege`) na 2 (manažer) a u jednoho dalšího nastavte hodnotu 3 (administrátor)
- Vytvořte stránku pro přihlášení pomocí emailu a hesla. Po přihlášení přesměrujte uživatele na hlavní stránku.
- Změňte vaše eshopy stránky (kromě indexu, registrace a loginu) tak, aby povolily přístup jen přihlášeným uživatelům
  - pomocí funkce `header` přesměrujte uživatele na přihlašovací stránku, pokud není přihlášený
  - stav přihlášení uložte do sessionu
- Dále omezte přístup na stránky `update`, `remove-item`, `new-item`, aby byly přístupné jen manažerovi a administrátorovi
- Dále vytvořte stránku `users`, kde budou uvedeni všichni uživatelé v systému. U každého uživatele lze nastavit jeho stupeň oprávnění `privilege`. Tato stránka bude přístupná jen administrátorovi.
- Vytvořte stránku `world-clock`, kde budou zobrazeny hodiny z minimálně 5 časových zón. Zóny definujte dle měst. U každého času uveďte název města. Použijte formáty datumu a času dle lokálních zvyklostí, viz https://en.wikipedia.org/wiki/Date_format_by_country. Uveďte i časový rozdíl u jednotlivých zón na `Europe/Prague`.


## That's all folks
- Ukázkové řešení: https://eso.vse.cz/~nguv03/cv08/ - nemá rozlišení oprávnění ;)
- 1 bod dostanete až po 
  - nahrání programu na GitHub přes PullRequest včetně odkazu https://eso.vse.cz/~xname/cv08/
  - jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2021-2022-LS/wiki/Postup-pro-odevzd%C3%A1n%C3%AD-prac%C3%AD-p%C5%99es-Pull-Request)
- termín odevzdání do příštího čtvrtka, ale dá se to stihnout na místě, pokud budete dávat pozor

![joke](http://2.bp.blogspot.com/-lPUHMvUOSvU/UrdAJaa6cCI/AAAAAAAAAUE/rZaz7axnl4Y/s1600/tech_support_security.jpg)