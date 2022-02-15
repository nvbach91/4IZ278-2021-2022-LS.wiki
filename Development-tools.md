# Nastavení vývojového prostředí a nástrojů na vlastním PC

### Instalace prohlížeče
- https://www.google.com/chrome/

### Instalace VS Code pro editaci kódu
- https://code.visualstudio.com/download

<!--
### Instalace Git
- https://git-scm.com/downloads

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

### Instalace XAMPP pro lokální vývoj
- https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/ (nejnovější verze 7.x.x installer)
![image](https://user-images.githubusercontent.com/20724910/154073831-1fc93521-9da3-4a9d-962f-a105ce933a80.png)
- Vytvořte si odkaz na soubor XAMPP Control Panel **`C:\xampp\xampp-control.exe`** a dejte ho na plochu
- Otevřete XAMPP Control Panel a u **Apache** klikněte na start
- V Google Chrome zadejte url **`http://localhost`**, měla by se Vám zobrazit domovská stránka XAMPP
- Otevřete složku **`C:\xampp\htdocs`** a zde smažte vše
- Vložte sem Váš první **`index.php`** soubor a v Google Chrome dejte F5

### Instalace FTP pro nahrávání souborů na server
- WinSCP (Windows) https://winscp.net/eng/download.php 
- nebo Filezilla (MacOS) https://filezilla-project.org/

# Nastavení vývojového prostředí a nástrojů v PC učebnách VŠE

### Instalace prohlížeče
- https://www.google.com/chrome/

### Instalace VS Code pro editaci kódu
- Stáhněte si **VS Code** v zip distribuci (portable) - [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download).
- Rozbalte obsah zip souboru do nové složky **`D:\Users\XNAME\Programs\vscode\`**
- Vytvořte si odkaz na soubor **`D:\Users\XNAME\Programs\vscode\Code.exe`** a umístěte ho na plochu.

<!---
### Integrace Gitu ve VS Code
- Otevřete VS Code a klikněte na **File > Preferences > Settings**.
- Klikněte na tři tečky vpravo nahoře a vyberte **Open settings.json**.
- V pravé části vložte následující konfigurační kód a uložte. Tohle slouží k propojení Gitu ve VS Code.
```js
{
    "terminal.integrated.shell.windows": "D:\\Programy\\GIT\\bin\\bash.exe",
    "git.path": "D:\\Programy\\GIT\\bin\\git.exe"
}
```
- Ve VS Code si otevřete integrovaný terminál pomocí **Ctrl + `**. Měl by Vám naskočit terminál s barevnými písmeny.
-->

### Instalace XAMPP pro lokální vývoj
- Stáhněte si **XAMPP Portable** [https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/) (nejnovější verze 7.x.x)
![image](https://user-images.githubusercontent.com/20724910/154073970-a1e14e3a-04c3-413f-ae85-f1a4975cb22a.png)
- Rozbalte obsah zip souboru do nové složky **`D:\Users\XNAME\Programs\xampp\`**
- Vytvořte si odkaz na soubor XAMPP Control Panel **`D:\Users\XNAME\Programs\xampp\xampp-control.exe`** a dejte ho na plochu.
- Otevřete XAMPP Control Panel a u **Apache** klikněte na start. Pokud se Vám Apache nespustí, spusťte tento soubor **`D:\Users\XNAME\Programs\xampp\setup_xampp.bat`** a zkuste znova
- V Google Chrome zadejte url **`http://localhost`**, měla by se Vám zobrazit domovská stránka XAMPP
- Otevřete složku **`D:\Users\XNAME\Programs\xampp\htdocs`** a zde smažte vše
- Vložte sem Váš první **`index.php`** soubor a v Google Chrome dejte F5


### Instalace FTP pro nahrávání souborů na server
- na školním PC už je nainstalovaný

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

