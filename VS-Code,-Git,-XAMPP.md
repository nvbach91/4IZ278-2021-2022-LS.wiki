## Instalace VS Code
- https://code.visualstudio.com/download
- všude dát next/accept

## Instalace Git
- https://git-scm.com/downloads
- všude dát next/accept

<!--
## Integrace Gitu ve VS Code
1. Otevřete VS Code a klikněte na **File > Preferences > Settings**.
1. Klikněte na tři tečky vpravo nahoře a vyberte **Open settings.json**.
1. V pravé části vložte následující konfigurační kód a uložte. Tohle slouží k propojení Gitu ve VS Code.
    ```js
    {
        "terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe",
        "git.path": "C:\\Program Files\Git\\bin\\git.exe"
    }
    ```
1. Ve VS Code si otevřete integrovaný terminál pomocí **Ctrl + `**. Měl by Vám naskočit terminál s barevnými písmeny.
-->

## Instalace XAMPP
- https://www.apachefriends.org/download.html
- všude dát next/accept


<!--
## Nastavení vývojového prostředí v PC učebnách VŠE (pro vlastní PC viz dole)
Tento návod Vám pomůže s nastavením vývojového prostředí VS Code, webový server XAMPP a Git v počítačových učebnách VŠE.

### Instalace Gitu
0. Na ploše je složka Programy. V ní si najděte soubor **`\_Menu\Verify application on D\GIT - verify`** a spusťte ho (chvíli to potrvá). Tím u sebe rozchodíte Git.

### Instalace VS Code
1. Stáhněte si **VS Code** v zip distribuci (portable) - [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download).
2. Rozbalte obsah zip souboru do **`D:\Users\XNAME\Programs\vscode\`**.
3. Vytvořte si odkaz na soubor **`D:\Users\XNAME\Programs\vscode\Code.exe`** a umístěte ho na plochu.

### Integrace Gitu ve VS Code
4. Otevřete VS Code a klikněte na **File > Preferences > Settings**.
5. Klikněte na tři tečky vpravo nahoře a vyberte **Open settings.json**.
6. V pravé části vložte následující konfigurační kód a uložte. Tohle slouží k propojení Gitu ve VS Code.
```js
{
    "terminal.integrated.shell.windows": "D:\\Programy\\GIT\\bin\\bash.exe",
    "git.path": "D:\\Programy\\GIT\\bin\\git.exe"
}
```
7. Ve VS Code si otevřete integrovaný terminál pomocí **Ctrl + `**. Měl by Vám naskočit terminál s barevnými písmeny.

### Instalace XAMPP
8. Stáhněte si **XAMPP Portable** [https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/7.2.1/](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/7.2.1/) (**zip 152.4MB**)
9. Extrahujte zip soubor na **`D:\Users\XNAME\Programs\xampp\`**
10. Vytvořte si odkaz na soubor **`D:\Users\XNAME\Programs\xampp\xampp-control.exe`** a dejte ho na plochu.
11. Otevřete XAMPP Control Panel a u **Apache** klikněte na start. Pokud se Vám Apache nespustí, spusťte tento soubor **`D:\Users\XNAME\Programs\xampp\setup_xampp.bat`** a zkuste znovu.
12. V Google Chrome zadejte url **`http://localhost`**, měla by se Vám zobrazit domovská stránka XAMPP.
13. Otevřete složku **`D:\Users\XNAME\Programs\xampp\htdocs`** a zde smažte všechno.
14. Vložte sem Váš první **`index.php`** soubor a v Google Chrome dejte F5.


### Poznámky: 
1. Pokud používáte vlastní PC, stáhněte si instalačku VSCode z [https://code.visualstudio.com/download](https://code.visualstudio.com/download).
2. Pokud používáte vlastní PC, stáhněte si instalačku Git z [https://git-scm.com/downloads](https://git-scm.com/downloads) a nainstalujte Git někam na disk **C:**, a pak je potřeba v tom nastavení nahradit odpovídajícími cestami k těmto souborům takto.
```js
{
    "terminal.integrated.shell.windows": "C:\\cesta\\ke\\slozce gitu\\bin\\bash.exe",
    "git.path": "C:\\cesta\\ke\\slozce gitu\\bin\\git.exe"
}
```
3. Pokud používáte vlastní PC, stáhněte si instalačku XAMPP z [https://www.apachefriends.org/download.html](https://www.apachefriends.org/download.html).

-->

