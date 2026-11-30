# Afterglow pro Windows a Mac

Instalačky Afterglow, soukromého seznamu filmů a seriálů. Tohle repo obsahuje jen instalačky, zdrojový kód je soukromý.

Návod krok za krokem pro Windows i Mac. Nic složitého, zabere to pár minut.

Všechno se stahuje z jedné stránky:
**https://github.com/T0mmyS13/afterglow-releases/releases/latest**

Na té stránce sjeď dolů k části **Assets** (soubory ke stažení). Pokud ji nevidíš, klikni na slovo **Assets**, rozbalí se.

| Máš… | Stáhni soubor |
|---|---|
| počítač s Windows | `Afterglow-Setup-…exe` |
| Mac s čipem Apple (M1, M2, M3, M4…), tj. skoro všechny Macy od konce roku 2020 | `Afterglow-…-mac-arm64.zip` |
| starší Mac s procesorem Intel | `Afterglow-…-mac-x64.zip` |

**Nevíš, jaký máš Mac?** Klikni vlevo nahoře na **jablíčko  → O tomto Macu**. Když u položky **Čip** vidíš „Apple M…“, stáhni `mac-arm64`. Když tam je **Procesor** a „Intel“, stáhni `mac-x64`.

Ostatní soubory (`latest.yml`, `.blockmap`, `Source code`…) nestahuj, ty nepotřebuješ.

Po instalaci budeš potřebovat **kód profilu**. Ten ti dá ten, kdo tě do Afterglow pozval. Při prvním spuštění se objeví okno **Welcome to Afterglow**: vlož kód a klikni na **Connect profile**. Dostaneš vlastní soukromý seznam, nikdo jiný ho nevidí.

---

## Windows

### 1. Stažení
Na stránce výše klikni na `Afterglow-Setup-…exe`. Soubor se uloží do složky **Stažené soubory**.

### 2. Spuštění instalace
Otevři **Stažené soubory** a dvakrát klikni na `Afterglow-Setup-…exe`.

### 3. Modré okno „Systém Windows ochránil váš počítač“
To je normální, aplikace jen není koupeně „podepsaná“ u Microsoftu. Není to virus.
1. Klikni na malý odkaz **Další informace**.
2. Objeví se tlačítko **Přesto spustit**, klikni na něj.

Pokud se Windows zeptá „Chcete povolit této aplikaci provádět změny?“, klikni na **Ano**.

### 4. Průvodce instalací
Klikej na **Další** a nakonec na **Instalovat** a **Dokončit**. Nic měnit nemusíš.

### 5. Hotovo
Na ploše a v nabídce Start máš ikonu **Afterglow**. Při prvním spuštění zadej kód profilu.

**Aktualizace:** dějí se samy. Když je nová verze stažená, aplikace se zeptá, jestli ji chceš restartovat. Klikni na **Restart now**, nebo počkej, nainstaluje se po zavření.

---

## Mac

### 1. Stažení
Na stránce výše klikni na správný soubor: `…-mac-arm64.zip`, nebo `…-mac-x64.zip` (viz tabulka nahoře). Uloží se do složky **Stažené soubory** (Downloads).

### 2. Rozbalení
Otevři **Finder → Stažené soubory**. Pokud tam už vidíš aplikaci **Afterglow** s ikonou, Safari ji rozbalilo samo. Jestli tam je jen soubor `Afterglow-…-mac-….zip`, dvakrát na něj klikni a Afterglow se vedle něj objeví.

### 3. Instalace
**Chyť Afterglow myší a přetáhni ho do složky Aplikace** (v levém panelu Finderu, anglicky Applications). Soubor `.zip` pak klidně smaž.

### 4. Odblokování (jen napoprvé, zabere minutu)
Aplikace není „podepsaná“ u Applu (stojí to 99 $ ročně), proto ji Mac sám nespustí a může hlásit, že je „poškozená“. Není, jen ji musíš jednou povolit:

1. Otevři aplikaci **Terminál**: stiskni **⌘ + mezerník**, napiš `Terminál` (nebo `Terminal`) a stiskni **Enter**. Otevře se okno s textem.
2. Označ celý tento řádek a zkopíruj ho (**⌘ + C**):
   ```
   xattr -cr /Applications/Afterglow.app && codesign --force --deep --sign - /Applications/Afterglow.app
   ```
3. Klikni do okna Terminálu, vlož řádek (**⌘ + V**) a stiskni **Enter**.
4. Vypíše se něco jako `replacing existing signature`, nebo nic. Obojí je v pořádku. Terminál zavři.

### 5. Spuštění
Otevři **Finder → Aplikace** a dvakrát klikni na **Afterglow**. Pokud se Mac ještě zeptá, jestli ho opravdu chceš otevřít, klikni na **Otevřít**. Zadej kód profilu a je hotovo.

Příště už ho otevíráš normálně: z **Aplikací**, z **Launchpadu**, nebo přes hledání (⌘ + mezerník, napiš „Afterglow“).

> Tip: aby byl Afterglow po ruce, při spuštěné aplikaci klikni pravým tlačítkem na jeho ikonu v Docku (lišta dole) → **Volby → Ponechat v Docku**.

#### Když to nejde
- **Terminál hlásí „No such file or directory“:** Afterglow není ve složce Aplikace. Vrať se ke kroku 3.
- **Mac pořád píše, že aplikaci nelze otevřít:** klikni na **jablíčko  → Nastavení systému → Soukromí a zabezpečení**, sjeď úplně dolů a u zmínky o Afterglow klikni na **Přesto otevřít**. Potvrď heslem k počítači.
- **Aplikace se otevře a hned zavře:** nejspíš máš soubor pro jiný typ Macu. Smaž Afterglow z Aplikací a stáhni ten druhý (`arm64` ↔ `x64`).

### Aktualizace na Macu
Na Macu se Afterglow neaktualizuje sám. Když vyjde nová verze, aplikace ti to oznámí okénkem:
1. Klikni na **Download**, otevře se stránka ke stažení.
2. Stáhni nový soubor pro svůj Mac a udělej znovu **kroky 2 až 5**. Když se Mac při přetahování zeptá, jestli nahradit stávající aplikaci, klikni na **Nahradit**.

Tvůj seznam filmů a seriálů zůstane zachovaný, je uložený u tvého profilu.

### Odinstalace
Finder → Aplikace → Afterglow přetáhni do Koše.

---

## English (short)

1. Open the [latest release](https://github.com/T0mmyS13/afterglow-releases/releases/latest) and download:
   **Windows:** `Afterglow-Setup-<version>.exe` · **Mac with Apple chip (M1–M4):** `Afterglow-<version>-mac-arm64.zip` · **Intel Mac:** `Afterglow-<version>-mac-x64.zip`.
2. **Windows:** run the installer. It is not code-signed, so SmartScreen may say "Windows protected your PC": click **More info** → **Run anyway**.
   **Mac:** unzip, drag **Afterglow** to **Applications**, then open **Terminal** and run once:
   ```
   xattr -cr /Applications/Afterglow.app && codesign --force --deep --sign - /Applications/Afterglow.app
   ```
   (The app is not signed with an Apple Developer ID; this unblocks it.)
3. On first launch, **Welcome to Afterglow** asks for the **profile code** you received: enter it and click **Connect profile**.

**Updates:** on Windows they download in the background and install when you close the app (or **Restart now**). On Mac the app tells you about a new version and opens this page; install it the same way.

