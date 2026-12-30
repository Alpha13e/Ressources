> Ce document contiendra à terme ce que j'estime nécessaire pour programmer confortablement, ou utiliser un ordinateur. Cela restera élémentaire et possiblement inexact.

# Installer Windows sans la merde
> Via windows passer par Rufus, je sais pas faire

J'utilise l'outil de [schneegans.de](https://schneegans.de/windows/unattend-generator/). Il permet de générer un fichier `.xml` pour une instalation automatique et sans le bloatware qui rend windows 11 horrible, ou les conditions hardware.
[Voici ma configuration](https://schneegans.de/windows/unattend-generator/?LanguageMode=Unattended&UILanguage=fr-FR&Locale=fr-FR&Keyboard=0000040c&UseKeyboard2=true&Locale2=en-GB&Keyboard2=0001040c&GeoLocation=84&PEMode=Generated&Disable8Dot3Names=true&DisableDefender=true&InstallFromMode=Edition&InstallFromEdition=pro&PartitionMode=Unattended&TargetDiskMode=Interactive&PartitionLayout=Automatic&SystemSize=300&RecoveryMode=Partition&RecoverySize=1000&PagingFileMode=Automatic&ProcessorArchitecture=amd64&BypassRequirementsCheck=true&BypassNetworkCheck=true&ComputerNameMode=Custom&ComputerName=Hydrosharks-1&TimeZoneMode=Implicit&UserAccountMode=Unattended&AccountName0=Admin&AccountDisplayName0=&AccountPassword0=&AccountGroup0=Administrators&AccountName1=User&AccountDisplayName1=&AccountPassword1=&AccountGroup1=Users&AutoLogonMode=Own&PasswordExpirationMode=Unlimited&LockoutMode=Default&HideFiles=None&ShowFileExtensions=true&ClassicContextMenu=true&LaunchToThisPC=true&ShowEndTask=true&TaskbarSearch=Hide&TaskbarIconsMode=Default&DisableWidgets=true&LeftTaskbar=true&HideTaskViewButton=true&ShowAllTrayIcons=true&DisableBingResults=true&StartTilesMode=Default&StartPinsMode=Empty&DisableSac=true&DisableFastStartup=true&EnableLongPaths=true&DeleteJunctions=true&AllowPowerShellScripts=true&PreventAutomaticReboot=true&DisableAppSuggestions=true&HideEdgeFre=true&DisableEdgeStartupBoost=true&DeleteWindowsOld=true&DisableAutomaticRestartSignOn=true&PreventDeviceApps=true&ProcessAudit=true&ProcessAuditCommandLine=true&EffectsMode=Default&DeleteEdgeDesktopIcon=true&DesktopIconsMode=Default&StartFoldersMode=Default&CoreIsolationMode=Enabled&WifiMode=Interactive&ExpressSettings=DisableAll&LockKeysMode=Skip&StickyKeysMode=Default&ColorMode=Default&WallpaperMode=Default&LockScreenMode=Default&Remove3DViewer=true&RemoveBingSearch=true&RemoveClipchamp=true&RemoveCopilot=true&RemoveCortana=true&RemoveDevHome=true&RemoveWindowsHello=true&RemoveFamily=true&RemoveInternetExplorer=true&RemoveMixedReality=true&RemoveZuneVideo=true&RemoveNews=true&RemoveOneDrive=true&RemoveOneSync=true&RemovePeople=true&RemovePowerAutomate=true&RemoveQuickAssist=true&RemoveRecall=true&RemoveSolitaire=true&RemoveStepsRecorder=true&RemoveStickyNotes=true&RemoveGetStarted=true&RemoveToDo=true&RemoveWallet=true&RemoveWeather=true&RemoveWindowsMediaPlayer=true&RemoveZuneMusic=true&RemoveWordPad=true&RemoveXboxApps=true&RemoveYourPhone=true&AppLockerMode=Skip).
Attention je vous conseille de regarder par vous-même, j'ai des partis-pris certains pour une utilisation spécifique ! Rien n'est irréversible cependant. 

Pour l'utiliser, il suffit de le mettre à la racine d'une clé bootable avec l'iso officiel de windows 10/11. Cependant, les outils classiques empêchent l'ajout de fichier après écriture ! Je crois que Rufus a des options pour ca, c'est le meilleur d'ailleurs, mais est disponible uniquement sous windows. Voilà donc la version de linux la plus fiable et simple (oui au terminal !) (merci Gemini !):

Certaines clés usb sout trop vielles et refusent les fichiers les plus volumineux donc on utilise 2 outils, `rsync` pour écrire l'iso et `wimsplit` pour diviser le fichier volumineux. Le guide de l'IA (ca a marché):

1. **Monter l'ISO virtuellement:** 
On va créer un dossier temporaire et y "attacher" votre fichier ISO pour que Linux le lise comme un vrai DVD :
`sudo mkdir -p /mnt/iso`
`sudo mount -o loop /chemin/vers/votre_fichier_windows.iso /mnt/iso`
*Verification:* Si vous tapez `ls /mnt/iso`, vous verrez apparaître les dossiers d'installation de Windows (boot, efi, sources...). L'ISO est prêt à être lu.

1. **Copier le contenu en ignorant le WIM:** 
Remplacez `NOM_DE_LA_CLE` par le nom de votre clé (visible dans Dolphin, sous `/run/media/alpha/`) :

`rsync -avP --exclude="sources/install.wim" /mnt/iso/ /run/media/alpha/NOM_DE_LA_CLE/`

*Verification:* Ne pas oublier le `/` à la fin de `/mnt/iso/`. À la fin du processus, la clé contiendra tous les fichiers d'installation, sauf le gros fichier WIM.

1. **Découper le fichier WIM directement vers la clé:** 
Maintenant, on utilise l'outil `wimsplit` (du paquet `wimlib-utils` à installer) pour découper le fichier source et l'envoyer sur la clé sous forme de morceaux de 3,8 Go (`.swm`):

`wimsplit /mnt/iso/sources/install.wim /run/media/alpha/NOM_DE_LA_CLE/sources/install.swm 3800`

*Verification:* Allez dans le dossier `sources` de votre clé USB via Dolphin. Vous devriez y voir des fichiers nommés `install.swm`, `install2.swm`, etc.

1. **Nettoyer et démonter l'ISO:** 
Une fois l'opération terminée, détachez l'ISO du système :
`sudo umount /mnt/iso`

Glissez enfin votre fichier `autounattend.xml` à la racine de la clé via le gestionnaire de fichier. 

> N'hésitez pas à entrer les commandes bêtement, mais n'oubliez pas d'installer les outils !

# Markdown
> Pour l'instant fourre-tout.

```markdown
# Ceci est un titre
## Et voilà un sous-titre degré 2
### etc...
On peut écrire du code pur `ainsi`, entre apostrophes inversées.

Pour retourner à la ligne, il faut une ligne vide.

|  ceci  |      est | un       | tableau    |
| :----: | -------: | :------- | ---------- |
| centré | à droite | à gauche | par défaut |

On peut mettre en **gras**, en *italique*;

- faire
  - des
    - listes
      - de différents degrés

1. ou numérotées
1. dynamiques
  1. échelonnées.

[ceci est le nom d'un lien](avec_le-lien.jpeg "et une description facultative")
```

Voici le résultat compilé sans les titres:

On peut écrire du code pur `ainsi`, entre apostrophes inversées.

Pour retourner à la ligne, il faut une ligne vide.

|  ceci  |      est | un       | tableau    |
| :----: | -------: | :------- | ---------- |
| centré | à droite | à gauche | par défaut |

On peut mettre en **gras**, en *italique*;

- faire
  - des
    - listes
      - de différents degrés

1. ou numérotées
1. dynamiques
  1. échelonnées. Oui j'ai écrit 3 1s !

[ceci est le nom d'un lien](avec_le-lien.jpeg "et une description facultative (hover the mouse (; )")

En fonction de l'environnement (sensible), on peut injecter des bornes html simples. La syntaxe est `<commande arguments> texte </commande>`. Il faut parfois les isoler par une ligne entière, et ils désactivent souvent la coloration syntaxique de l'éditeur.

- <u>On peut souligner avec</u> `<u>`;

<center>

Centrer avec `<center>`

</center>

<div class="alert alert-info">

Faire des boites avec `<div class="alert alert-info">`. `info` *(bleu)* est remplacable par `success` *(vert)*, `alert`, *(rouge)*, et peut-être d'autres, mais ca fonctionne rarement.

</div>

<span style="color:green">

Changer de couleur avec `<span style="color:green">`, la couleur étant changeable, à tester.

</span>

Notez que vous ne voyez pas nécessairement le résultat ici, en fonction du moteur.

## Formules MathJax/Ketex

[Ce fil stack exchange](https://math.meta.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference)
contient le plus gros de Mathjax.

- $\propto$: `\propto`, proportionnel
# Environnement VsCode
Dans la programmation/numérique il y a 2 écoles d'environnement: Un éditeur par language ou un seul pour tous. C'est ce deuxième choix que j'ai fait, ce qui m'amène vers **VScode** *(l'alternative, Vim/Neovim a une courbe de progression énorme)*. Voici un guide basique:

L'idéal est d'ouvrir un dossier: cela permet de tout avoir dans l'exploreur du panneau de gauche. Vous pouvez alors cliquer-déposer les fichiers dans l'éditeur, en fenêtres de votre choix. Vous avez aussi accès à outline, l'architecture dynamique du document. Explorez ce panneau gauche il peut être intéressant.

Il contient, entre autres, les extensions: C'est la force de l'environnement: la communauté complète les fonctionnalités de VScode. Si vous voulez faire un truc en plus, c'est là qu'il faut regarder. Mes extensions:

- `vscode-pdf` permet d'ouvrir des PDF.
- `Code Runner` est en or: il crée l'interface pour faire tourner tout fichier dans le terminal (le bouton Run est lié à une commande personnalisable). L'essentiel des languages vient du terminal: on peut donc les intégrer très facilement.
- `Markdown All in One` pour visionner/éditer des fichiers comme celui-ci *(.md)*.
- `Markdown Table` permet un formatage simple des tableaux markdown. Une fois initié, utilisez tab pour vous y déplacer.
- `Markdown Preview Enhanced` est un package qui pousse markdown à l'extrème (voir la docu). Seul moyen fiable de convertir les markdown en pdf selon moi, nécessite d'installer pandoc.
- `C/C++ Extension Pack`, package de Microsoft pour ce language
- `Jupyter`, package de Microsoft pour un environnement mixte python et markdown. Très pratique !
- `LaTeX Workshop` pour le language de balisage. Vous aurez potentiellement besoin de télécharger texlive-full manuellement.
- `Octave Debugger` pour remplacer Matlab, excessivement lourd. On utilise Octave via Code Runner pour fair tourner le code.
- `HTML Preview` transparent, pour visionner des pages internet via vscode.
- `Github Pull Request` Transparent. Voir plus bas.

### Code Runner
Voici un extrait de mon fichier `settings.json` (paramètres de vscode) pour l'extension Code Runner (je suis sous Linux Mint).

```json
"code-runner.executorMap": {
  "matlab":"cd $dir && octave  -q --traditional --eval \"$fileNameWithoutExt; quit;\"",
  "c": "cd $dir && gcc $fileName -lm -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
  "cpp": "cd $dir && g++ $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
  "python": "/usr/bin/python3",
}
```

### Markdown Prevew Enhanced
J'ai eu de gros problèmes pour convertir un fichier Markdown en PDF, toutes les solutions immédiates sont imparfaites: ils ne peuvent pas compiler les formules, ou les images, ou sont sensibles à la casse.

La solution: **pandoc**, LE convertisseur général. Il peut tout faire donc est complexe: installez-le (il y a potentiellement des dépendances à installer manuellement, même "obsolètes"). Pour l'interface, installez l'extension, ouvrez le preview, clic droit, export, pandoc. Vous retrouverez le pdf dans le dossier parent. Ne supprimez pas les icônes en haut de la fenêtre, vous risquez de les perdre étrangement. J'allais oublier, vous avez besoin d'un préfixe à vôtre document:

```md
---
title: Titre
subtitle: Soustitre
author: Auteur
output: pdf_document
toc: true
geometry:
- top=20mm
- left=35mm
- right=35mm
- bottom=20mm
header-includes:
  - \usepackage{float}
  - \makeatletter\def\fps@figure{H}\makeatother
  - \usepackage{pgfplots}
  - \pgfplotsset{compat=1.18}
  - \usepackage{float}
  - \makeatletter\def\fps@figure{H}\makeatother
---
```

Seul output est nécessaire, le reste est bonus. `toc` est Table of Contents, `geometry` réduit les marges à ma préférence, et `header-includes` empêche les images d'être déplacées (ai).

<span style="color:green">
<center>

**Bref, comme toujours, expérimentez !**

</center>
</span>

# Git/GitHub
> **Git** est un système de sauvegarde de fichier avec contrôle de version, toutes les modifications sont sauvegardées afin d'être capable de les annuler au besoin.

> *GitHub* est le réseau social, ou l'interface internet de Git. Il permet d'utiliser un navigateur comme interface, et de découvir facilement les projets du monde entier.

Git est très **complet**, et complexe, mais il est relativement **simple** de commencer, surtout en utilisant Github et VsCode en conjonction.

**Le principe est simple**: On utilise un **répertoire**, un super-dossier contenant des dossiers de fichiers et leur histoire ! au fil des modifications de son contenu, une **branche** se crée **(main)**. 
*Il est alors possible de s'en séparer, créer une nouvelle branche, et faire quelque chose de différent, puis, si possible, les refusionner. Utile pour la collaboration, mais on ne s'y intéressera pas.* 

1. **Se créer un compte sur GitHub**. Vous l'avez déjà fait des milliers de fois, rien de compliqué. *C'est nécessaire car toutes les entreprises y sont (ou presque, dans la tech), et y mettent des infos sensibles.*
2. Dans VsCode aller dans Source Control *(symbole de branches, 3è dans le panneau de gauche)*, et cliquer sur un bouton vous proposant de **télécharger Git** *(moyen simple de ne pas se tromper, passer par internet fonctionne)*.
3. **Créer un premier répertoire via GitHub**. Un plus est environ en haut à droite, et la page d'accueil devrait le proposer. Ajouter `readme` et `gitignore` pour la suite.
4. Recharger le panneau *source control* dans VsCode, qui détecte alors Git, et tentez de **cloner le répertoire test.** Vous devrez alors vous **connecter** à git avant de sélectionner vôtre répertoire test. Sélectionner un endroit pour le mettre sur l'ordinateur, et voilà !
5. Tentons un **commit**. Créer un fichier dans le répertoire, ou le modifier si ce n'est pas déjà fait. En le sauvegardant, sa couleur devrait changer. Toujours dans source control, il devrait apparaître comme changé. En le survolant, cliquer sur le plus (**stage** en anglais). Il est alors prêt à partir. Entrer un message de votre choix et appuyer sur le gros bouton bleu, **commit** *(on peut, dans les paramètres, le changer en Commit & sync)*. 
   
   En bas, dans la barre de statut bleue, des symboles sont visibles: le nom du répertoire et de la branche (main) suivi d'un symbole de double flèches en cercle. Il s'agit de sync, cliquer dessus. Cela synchronise l'ordinateur au cloud et est vital si un autre ordinateur participe à ce répertoire (des conflits pénibles peuvent apparaître).

Bravo, vous avez maintenant les bases pour utiliser Git seul ou peu nombreux, on a seulement effleuré la surface mais elle vous emmènera loin.

<span style="color:green">

<u>TL,DR:</u>

- **Sauvegarde** les changements:
- **Stage** (prépare à envoyer) les fichiers voulus ($+$)
- Ecrire un **message** de description
- **Commit & sync**

<center>

C'est par l'erreur qu'on apprend, surtout en informatique. 

**Soyez curieux** !

</center>

</span>

# Outils du terminal
## Conversion
fichiers libreoffice en pdf (sous fedora):

```bash
libreoffice --headless --convert-to pdf *.docx
```
# Venvs

# Raccourcis clavier