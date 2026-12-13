# NUP Studio — Switch2Recomp

Interface graphique Windows permettant d'explorer, extraire, packager des ROMs Switch 2 (`.nup`) et de les recompiler en exécutables PC natifs (Vulkan) lorsqu'un recompileur compatible est présent dans `tools/recompilers/`.

## Version compilé
<p align="center">
  <img src="assets/capture.jpg" alt="Aperçu de NUP Studio" width="900">
<i>plus besoin d'avoir Python d'installé sur votre système</i>
</p>

## Désinstallation possible depuis Windows
<p align="center">
  <img src="assets/capture_1.jpg" alt="Désinstallation directe depuis les Applications installées de Windows" width="900">
</p>

-----------
## Super Mario Bros. Wonder
<p align="center">
  <img src="assets/screen_1.jpg" alt="Super Mario Bros. Wonder recompilé sur PC Windows" width="900">
</p>

## The Legend of Zelda: Ocarina of Time
<p align="center">
  <img src="assets/screen_2.jpg" alt="The Legend of Zelda: Ocarina of Time recompilé sur PC Windows" width="900">
</p>

## Mario Kart World
<p align="center">
  <img src="assets/screen_3.jpg" alt="Mario Kart World recompilé sur PC Windows" width="900">
</p>

## Donkey Kong Bananza
<p align="center">
  <img src="assets/screen_4.jpg" alt="Donkey Kong Bananza recompilé sur PC Windows" width="900">
</p>

## Pokémon Legends: Z-A
<p align="center">
  <img src="assets/screen_5.jpg" alt="Pokémon Legends: Z-A recompilé sur PC Windows" width="900">
</p>

## Mario Tennis Fever
<p align="center">
  <img src="assets/screen_6.jpg" alt="Mario Tennis Fever recompilé sur PC Windows" width="900">
</p>

## Pokémon Pokopia
<p align="center">
  <img src="assets/screen_7.jpg" alt="Pokémon Pokopia recompilé sur PC Windows" width="900">
</p>

## Hyrule Warriors: Age of Imprisonment
<p align="center">
  <img src="assets/screen_8.jpg" alt="Hyrule Warriors: Age of Imprisonment recompilé sur PC Windows" width="900">
</p>

## Splatoon Raiders
<p align="center">
  <img src="assets/screen_9.jpg" alt="Splatoon Raiders recompilé sur PC Windows" width="900">
</p>

## Star Fox
<p align="center">
  <img src="assets/screen_10.jpg" alt="Star Fox recompilé sur PC Windows" width="900">
</p>

## Fire Emblem: Fortune's Weave
<p align="center">
  <img src="assets/screen_11.jpg" alt="Fire Emblem: Fortune's Weave recompilé sur PC Windows" width="900">
</p>

## Yoshi and the Mysterious Book
<p align="center">
  <img src="assets/screen_12.jpg" alt="Yoshi and the Mysterious Book recompilé sur PC Windows" width="900">
</p>


## Jeux supportés

| Jeu | Recompileur | Title ID(s) | Backend |
| :--- | :--- | :--- | :--- |
| **The Legend of Zelda: Ocarina of Time** | TOoT:R (The Ocarina of Time: Recomp) | `0400486024DEC000`, `0400486024DEC800` | SDL3 / Vulkan / FFmpeg |
| **Super Mario Bros. Wonder** | SMW PC Recomp (Belmante / SMW-Maker) | `010015100B514000` | SDL3 / Vulkan |
| **Mario Kart World** | mkw-recomp (adriadam10) | `0400C3F00006E000`, `0400C3F00006E800` | SDL3 / Vulkan |
| **Donkey Kong Bananza** | DKB Recomp (dkb-pc-recomp) | `040074A01BF12000`, `040074A01BF12800` | SDL3 / Vulkan |
| **Pokémon Legends: Z-A** | PokeZ-ARecomp (LASRecomp) | `0100F43008C44000`, `0100F43008C44800` | SDL3 / Vulkan |
| **Mario Tennis Fever** | MTF Recomp | `0400D4201C6EA000`, `0400D4201C6EA800` | Win32 / Vulkan |
| **Pokémon Pokopia** | Recompia (pokopia-recomp) | `0400A3A01EE4C000`, `0400A3A01EE4C800` | SDL3 / Vulkan |
| **Hyrule Warriors: Age of Imprisonment** | HWAoI Recomp (Alano6678) | `04003F40232DE000`, `04003F40232DE800` | Win32 / Vulkan |
| **Splatoon Raiders** | SPR Recomp (Elie-0066) | `0400380020056000`, `0400380020056800` | Win32 / Vulkan |
| **Star Fox** | SpaceAnimalsRecomp (SerenityG4K) | `0400E88025B1A000`, `0400E88025B1A800` | Win32 / SDL3 / Vulkan |
| **Fire Emblem: Fortune's Weave** | EmblemWeave / fefw-recomp (XiØN / Goldoire) | `04007EF01F8AE000`, `04007EF01F8AE800` | SDL3 / Vulkan |
| **Yoshi and the Mysterious Book** | SteelTemple YATMB (STS78721) | `0400245021D2C000`, `0400245021D2C800` | Win32 / SDL3 / Vulkan |

## Jeux à venir

_Aucun jeu en attente actuellement._


## Fonctionnalités

- **Version compilée autonome (`NUP Studio.exe`)** : utilisable directement sans installer Python ni ses dépendances (`tools/game_launcher.exe` inclus pour le lanceur de jeu).
- **Recompilateur** : glisser-déposer d'un fichier `.nup`, détection automatique du jeu et du recompileur associé, barre de progression, console temps réel et création de raccourcis (Menu Démarrer et Bureau).
- **Désinstallation intégrée à Windows** : chaque jeu recompilé apparaît dans *Paramètres → Applications installées* de Windows et peut être désinstallé en un clic (supprime le dossier du jeu et ses raccourcis tout en conservant le fichier ROM `.nup` et les sauvegardes).
- **Support des manettes sur tous les jeux** : prise en charge des manettes (Xbox, PlayStation, Switch, génériques via SDL3) sur l'ensemble des jeux recompilés.
- **Gestion centralisée des sauvegardes** : les sauvegardes sont stockées dans un dossier global `Saves/<NomDuJeu>` dans le répertoire parent d'installation (par exemple `Switch2Recomp\Saves\<Jeu>`), ce qui permet de les conserver même après désinstallation ou suppression du dossier du jeu.
- **Jeux supportés** : liste des recompileurs disponibles dans `tools/recompilers/` avec leurs Title IDs et versions compatibles.
- **Extraire (`.nup`)** : extraction du contenu d'une archive `.nup` (ExeFS / RomFS).
- **Packager (`.nup`)** : création et reconditionnement de fichiers `.nup` pour le modding.
- **NUP Explorer** : exploration des fichiers et prévisualisation des médias contenus dans une archive `.nup`.
- **Fenêtre de pré-lancement** : configuration graphique/audio avant démarrage du jeu recompilé (`tools/game_launcher.exe` / `src/game_launcher.py`).



## Prérequis

- **Windows 10 / 11** (64 bits)
- **Version compilée (`NUP Studio.exe`)** : aucun Python requis pour utiliser l'interface et lancer les jeux (les recompileurs C++ utilisent leur propre toolchain ou MSYS2 Clang64 lors de la compilation initiale d'un jeu).
- **Mode sources Python (optionnel)** : Python 3.10+ avec `requirements.txt` (`PySide6 >= 6.6`, `zstandard >= 0.22`, `Pillow >= 10.0`).

## Installation et lancement

Lancez simplement `NUP Studio.exe` à la racine du projet :

```bat
"NUP Studio.exe"
```

Pour reconstruire la version compilée :

```powershell
.\build_dist.ps1
```

Ou manuellement depuis les sources Python :

```bash
pip install -r requirements.txt
python main.py
```


## Crédits

### Contributeurs des recompileurs initiaux

Les personnes listées ci-dessous sont les **contributeurs des recompileurs initiaux** sur lesquels s'appuient les jeux gérés par NUP Studio :

- **The Legend of Zelda: Ocarina of Time** (`TOoT:R`) : Unkn0wnAli4n
- **Super Mario Bros. Wonder** (`SMW PC Recomp`) : BelmanteGu (Belmante / SMW-Maker)
- **Mario Kart World** (`mkw-recomp`) : Adrià (`adriadam10`), Andrade_DEV, Andre Rinas, EdouardSence, Elenedeath Olawir, Flávio Alves, guillo1990, Igor Lomba, innateessence, mitch030504, riyadhHDA, Robert-Hoffman04, SavageCore, tibor-stick, titooo7, Vinicius Stanula
- **Donkey Kong Bananza** (`DKB Recomp / dkb-pc-recomp`) : applezra, arthurhfcardoso, Custerok8814, devadobe11-pixel, dwk001, Esa, Felitendo, Kvinkxerli, lcd1232, Liam Valty, Lucas Daniel Duarte Cabral, Lucas-blip-png, Luis Hansen, lunar-me, MamamaNanana-dot, Marjaperse, Martin Grahn, MatyMeatBoy, monsterlag, mrtink125792, NotShiny, Osama Shoubber, Osohow, Pasha Kagan, philneitz, PorlocK-BR, Seth, shadowlink1174, shenjack, thatbananaman08, tuwary, Valiantsin Dzerakh, Vicente Mediano, Wellington Dias, wrothgaril, zswxp59
- **Pokémon Legends: Z-A** (`PokeZ-ARecomp / LASRecomp`) : aqali1, Atterax, AzleKayn, DieMitchell, dvilela, Felipe Dias, gabrielsem16-bot, German Torres, gitarre1234rr5, Hexveil404, huangjianqin, Krijn kok, ky1vstar, lucabravi, Maganra, Man Sarip, NevesHenry, Oscar Andrén, Peiikai, Primož Ocepek, Tensorlong, Tristan, we11adam, wimw85
- **Mario Tennis Fever** (`MTF Recomp`) : Kayo Chiaradia et les contributeurs des projets de base utilisés (Valiantsin Dzerakh / TotK Recomp, Peiikai / LASRecomp, MacNativeGames, jhaizhou / d2r-mobile, seedds / nxnative, a55uka / nup, Revivedx / SavageWindRecomp, NotRexed / Hookshot)
- **Pokémon Pokopia** (`Recompia / pokopia-recomp`) : Angel Toloza, AngelXex, Carson Kompon, Chaos192, deviann877, drako (`drakolordx7`), Exonot, featureJosh (`Josh` / `Josh Q.`), Fernando Brito, Jeff Harrison, jerban, Jones, Julio Andrade, kevobato, Krijn kok, mishap, Piktrip, tinfoil-chewer, xFractals (`pokopia-native`)
- **Hyrule Warriors: Age of Imprisonment** (`HWAoI Recomp`) : Alano6678, LibertyPrime27, fgabe (basé sur DKB Recomp / Lucas-blip-png)
- **Splatoon Raiders** (`SPR Recomp / SPR-Recomp-Project`) : Elie-0066 (Lyriiie), Ruben Ripalda (basé sur DKB Recomp / Lucas-blip-png et TotK Recomp / Valiantsin Dzerakh)
- **Star Fox** (`SpaceAnimalsRecomp — StarFox Remake [recompiled]`) : SerenityG4K, Elenedeath (Elenedeath Olawir), sKuhLight, razzamatazm
- **Yoshi and the Mysterious Book** (`SteelTemple YATMB`) : STS78721 (basé sur TotK Recomp / Valiantsin Dzerakh, DKB Recomp / Lucas-blip-png, LASRecomp / Peiikai et Eden / Franseven)
- **Fire Emblem: Fortune's Weave** (`EmblemWeave / fefw-recomp`) : XiØN (`XiONDiGiTaL`), Goldoire (`fefw-recomp`), Obersteinn, moistman7, ranbinrang-rgb, Mi-Kel, metrist38, xinthefreefallxai

### Contributeurs des outils NUP (Packager & Extractor)

Les outils d'extraction et de packaging `.nup` intégrés à NUP Studio s'appuient sur le projet indépendant [a55uka/nup](https://github.com/a55uka/nup) (distinct des recompileurs de jeux) :

- **`nup` (`tools/packagers` & `tools/extractors`)** : a55uka, CoolCat467, Kabosune


## Avertissement

Ce projet ne contient aucun jeu, firmware, clé de chiffrement ni contenu protégé par le droit d'auteur. Vous devez fournir vos propres fichiers `.nup`.
