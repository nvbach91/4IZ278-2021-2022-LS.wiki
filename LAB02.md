# Cvičení 02 - Return of the Function
## Povinná četba (na doma)
- https://github.com/4iz278/cviceni/tree/master/01-html-zaklady-php/
- https://github.com/4iz278/cviceni/tree/master/02-retezce-soubory
- https://github.com/4iz278/cviceni/tree/master/03-objekty

## Nejčastější chyby z CV01
- nevalidní HTML - veškeré vygenerované HTML musí být validní dle https://validator.w3.org, validátor však nezachytně úplně všechny chyby, používejte také HTML lint, napr. https://marketplace.visualstudio.com/items?itemName=mkaufman.HTMLHint
- neformátovaný kód - je velmi důležité dodržet konvence psaní kódu pro snadnou orientaci v kódu
    - nainstalujte si VS Code Plugin PHP Intelephense a kód průběžně naformátujte
    - https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client
- psaní kódu v češtině je neakceptovatelné, vždy používejte anglické pojmy pro názvy proměnných

## Náplň cvičení
- hot reload - automatický refresh po uložení zdrojovébo kódu, viz [návod](https://github.com/nvbach91/4IZ278-2021-2022-LS/wiki/Hot-reload)
- PHP Sandbox https://www.tutorialspoint.com/execute_php_online.php, https://www.runphponline.com/
- pole, pole polí
- cykly
- funkce
- cykly + funkce
- OOP třídy a instance
- inline foreach + endforeach
- include + require - rozdělení programu do více souborů
- asociativní pole (ekvivalent JavaScript object)
- datum v PHP

## Bodovaná samostatná práce na cvičení (i doma)
- vytvořte složku `/www/XNAME/cv02`
- připravte si tam výstup z prvního cvičení (vizitka). Pokud se vám nelibí to, co jste naprogramovali, nebo jste chyběli na prvním cvičení, můžete vycházet z https://github.com/nvbach91/4IZ278-2021-2022-LS/tree/master/www/nguv03/cv01
- vytvořte pomocnou funkci, která spočítá věk z datumu narození
- místo jednoduchých proměnných ze cv01 namodelujte třídu `Person` s konstruktorem pro stejné proměnné ale bez konkrétních hodnot - konkrétní hodnoty se specifikují až při vytváření konkrétních instancí
- pro informace, které se skládají z více proměnných nebo se z něčeho odvozují, vytvořte metody, např. 
  - `getAddress()`, 
  - `getFullName()`, 
  - `getAge()`
- pro tuto třídu vytvořte jednu instanci s konkrétními hodnotami
- ve vizitce, kde se informace vypisují, kód upravte tak, aby vycházely z vámi vytvořené instance
- =====================================================
- vytvořte instance třídy `Person` pro další dvě osoby (třeba pro kamaráda, maminku, ježíška, vašeho idola, fiktivní postavy...) a uložte všechny tyto tři instance do jednoho pole
- použijte inline `foreach` + `endforeach` pro vygenerování vizitek pro všechny vytvořené instance osob
- =====================================================
- **tuto následující část úkolu (`include` a `require`) dokončíme na dalším cvičení**
  - dále vhodně rozdělte program na více částí, a pak použijte příkazy `include` nebo `require`, kde to dává smysl
    - část, kde definujete třídu `Person` (Person.php)
    - část, kde definujete pomocné funkce (utils.php)
    - část, která slouží jako začátek HTML dokumentu, tj. od `<!DOCTYPE html>` do začátku `<body>`
    - část, která slouží jako konec HTML dokumentu, tj. od `<script></script></body>` do konce
    - a hlavní proměnlivá část `<main></main>`, kde instancujete osoby a vypisujete jejich informace do HTML
- příklad řešení:
    - https://eso.vse.cz/~nguv03/cv02/
- 1 bod dostanete až po 
  - nahrání programu na GitHub přes PullRequest včetně odkazu https://eso.vse.cz/~xname/cv02/
  - jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2021-2022-LS/wiki/Postup-pro-odevzd%C3%A1n%C3%AD-prac%C3%AD-p%C5%99es-Pull-Request)
- termín odevzdání do příštího čtvrtka, ale dá se to stihnout na místě, pokud budete dávat pozor