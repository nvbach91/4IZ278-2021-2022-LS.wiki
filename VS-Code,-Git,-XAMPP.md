# Nastavení vývojového prostředí a nástrojů na vlastním PC

### Instalace VS Code
- https://code.visualstudio.com/download
- všude dát next/accept

<!--
### Instalace Git
- https://git-scm.com/downloads
- všude dát next/accept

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

### Instalace XAMPP
- https://www.apachefriends.org/download.html
- všude dát next/accept


# Nastavení vývojového prostředí a nástrojů v PC učebnách VŠE
Tento návod Vám pomůže s nastavením vývojového prostředí VS Code, webový server XAMPP v počítačových učebnách VŠE.

### Instalace VS Code
1. Stáhněte si **VS Code** v zip distribuci (portable) - [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download).
1. Rozbalte obsah zip souboru do nové složky **`D:\Users\XNAME\Programs\vscode\`**
1. Vytvořte si odkaz na soubor **`D:\Users\XNAME\Programs\vscode\Code.exe`** a umístěte ho na plochu.

<!---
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
-->

### Instalace XAMPP
1. Stáhněte si **XAMPP Portable** [https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/) (nejnovější verze 7.x.x)
1. Rozbalte obsah zip souboru do nové složky **`D:\Users\XNAME\Programs\xampp\`**
1. Vytvořte si odkaz na soubor **`D:\Users\XNAME\Programs\xampp\xampp-control.exe`** a dejte ho na plochu.
1. Otevřete XAMPP Control Panel a u **Apache** klikněte na start. Pokud se Vám Apache nespustí, spusťte tento soubor **`D:\Users\XNAME\Programs\xampp\setup_xampp.bat`** a zkuste znova.
1. V Google Chrome zadejte url **`http://localhost`**, měla by se Vám zobrazit domovská stránka XAMPP
1. Otevřete složku **`D:\Users\XNAME\Programs\xampp\htdocs`** a zde smažte vše
1. Vložte sem Váš první **`index.php`** soubor a v Google Chrome dejte F5


<!---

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

