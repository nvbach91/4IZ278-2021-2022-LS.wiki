## Použití verzovacího nástroje Git pro předmět 4IZ278
Tento návod Vám pomůže s použitím Gitu během předmětu 4IZ278.

### Prerekvizita
- Mít nainstalovaný VS Code a Git, viz [https://github.com/nvbach91/4IZ278-2021-2022-LS/wiki/VS-Code,-Git,-XAMPP](https://github.com/nvbach91/4IZ278-2021-2022-LS/wiki/VS-Code,-Git,-XAMPP)

### Setup
1. Registrujte se na GitHub, pokud ještě nemáte účet -- [https://github.com/join](https://github.com/join). Zvolte si nějaké jednoduché a dobře zapamatovatelné uživatelské jméno. Toto uživatelské jméno napište do vlákna v Issues tohoto repozitáře.
3. Otevřete příkazové okno CMD nebo PowerShell v domovském adresáři, např. v **`C:\xampp\htdocs\`**, 
    - tj. otevřete tuto složku, podržíte SHIFT, klikněte někam do prázdna pravou myškou a vyberete **Příkazové okno** nebo **PowerShell**. Tahle finta je hodně užitečná.
4. **Naklonujte** si tento repozitář, 
    - tj. spustíte příkaz **`git clone https://USERNAME@github.com/nvbach91/4IZ278-YYYY-YYYY-SS.git`**, přitom: 
        - nahradíte **`USERNAME`** svým vlastním **username** na github, např. **`nvbach91`**.
        - nahradíte **`YYYY-YYYY`** aktuálním akademickým rokem, např. **`2021-2022`**,
        - nahradíte **`SS`** buď **`ZS`** (zimní semestr) nebo **`LS`** (letní semestr),
        - tedy celkem např. **`git clone https://nvbach91@github.com/nvbach91/4IZ278-2021-2022-LS.git`**,
        - potom se Vám zde vytvoří adresář s názvem **`4IZ278-2021-2022-LS`**.
5. **Otevřete si tento adresář ve VS Code**, 
    - tj. vyberete **File > Open Folder** a najdete si složku **`C:\xampp\htdocs\4IZ278-YYYY-YYYY-SS`**.
    - otevřete si integrovaný příkazový řádek pro zadávání příkazů. (Pro VS Code je to pomocí kláves **Ctrl + `** - zpětný apostrof aka. gravis - to tlačítko je pod tlačítkem **Esc** na anglické klávesnici).
6. Vytvořte si **vlastní branch**, 
    - tj. spustíte příkaz **`git checkout -b student-XNAME`** (nahraďte to **`XNAME`** svým **xname**)
7. Zveřejníte tuto **branch** a přitom ji nastavíte jako **upstream** u sebe, 
    - tj. spustíte příkaz **`git push --set-upstream origin student-XNAME`** (nahraďte to **`XNAME`** svým **xname**)
8. Ve složce **`www`** si vytvoříte svou vlastní složku, kterou nazvete svým **xname**, 
    - např. **`C:\xampp\htdocs\4IZ278-2021-2022-LS\www\nguv03\`**.
9. Sem budete vkládat své soubory.



### Proces nahrávání změn v kódu pomocí příkazů
1. Uděláte nějaké změny v kódu a chcete to uložit na Git, tak spustíte příkazový řádek ve složce projektu.
2. Zkontrolujete stav projektu,
    - tj. spustíte příkaz **`git status`**.
3. Podíváte se na vyznačené změny,
    - tj. spustíte příkaz **`git diff`**. Z toho pak odejděte pomocí klávesy **`Q`**.
4. Přidáte tyto změny do **fáze** (stage),
    - tj. spustíte příkaz **`git add -A`**.
5. Potvrdíte tyto změny,
    - tj. spustíte příkaz **`git commit -m "MESSAGE"`**. Tady místo **`MESSAGE`** napíšete krátký smysluplný popis těch změn.
6. Nahrajete tyto změny na GitHub repozitář,
    - tj. spustíte příkaz **`git push`**. Zadáte heslo a Váš kód je v cloudu na vaší **branch**i.



### Zjednodušené gitování ve VS Code
Pokud používáte nějaké slušné **vývojové prostředí**, např. [VS Code](https://code.visualstudio.com/download), **IDE** Vám bude ukazovat změny v kódu a také se postará o ty Git příkazy nahoře na dva kliky. Nastavení VS Code viz [https://github.com/nvbach91/4IZ278-2021-2022-LS/wiki/IDE-and-Git-installation](https://github.com/nvbach91/4IZ278-2021-2022-LS/wiki/IDE-and-Git-installation).
1. **Změny** uvidíte přímo v IDE když kliknete na levou záložku **Source Control** nebo přes klávesy **Ctrl + Shift + G**.
2. Jestli chcete udělat **commit**, tak tady můžete napsat **commit message** do políčka nahoře a kliknete na ✔.
3. A posledním krokem je **Pull, Push > Push To**. To vyberete vedle ✔ v menu.



### Pull Requesty
Pokud jste spokojeni se svými změnami (po několika **commit**ech + push) a chcetete je zveřejnit na produkci (tj. na **master branch**), musíte udělat tzv. **Pull Request**, tj. požádáte správci o schválení vašich změn na produkci.
1. Jdete na GitHub repozitář, najdete si svou **branch** a uděláte **Pull Request** ze své **branch**.
2. Admin repozitáře dostane notifikaci, pak se na to podívá a případně schválí,
    - tj. admin udělá **review** Vašho kódu,
        - v případě **approve** udělá **merge** Vaší **branch**e na **master branch**,
        - v případě **changes requested** budete muset doladit svůj **Pull Request** tím, že uděláte další úpravy, a pak zase **commit** a **push**.



### Další postupy v gitu
- Zjištění názvu **branch**e, na které právě jste 
    - **`git branch`**.
- Přechod na jinou existující **branch** 
    - **`git checkout BRANCH-NAME`**
- Odstranění **branch**e lokálně
    - **`git branch -d BRANCH-NAME`**
- Aktualizace **branch**e, na které právě jste 
    - **`git pull`**.
- Aktualizace celého projektu nanečisto 
    - **`git fetch`**.
- Vytváření nové **branch**e a přechod na ni 
    - **`git checkout -b BRANCH-NAME`**


### Synchronizace s master branch
Možná budete chtít synchronizovat svou **branch** tak, aby obsahovala to, co obsahuje master branch na GitHubu. V našem případě to není potřeba, jelikož pracujete pouze v rámci své složky/**branch**e, a to vždy samostatně. Ale pokud by bylo potřeba, tak je na to následující sekvence příkazů. **POZOR: tohle nejde vrátit zpět!**
1. **`git checkout BRANCH-NAME`**
2. **`git pull origin master`**
3. **`git push`**



### Poznámky
- Budete mít pouze jednu **branch** s názvem **`student-XNAME`**. Nevytvářej nové.
- Nemanipulujte se **složkami**/**branch**i svých spolužáků, jinak Vám **Pull Request neprojde** :)
- Veškeré kódy musíte naformátovat před **commit**em



### Git the princess
[Credit](https://toggl.com/programming-princess/)
![Git the princess](https://assets.toggl.com/images/toggl-how-to-save-the-princess-in-8-programming-languages-0c32e93f47f3f6401913846c4c184e3e.jpg)
