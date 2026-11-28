# XBOX-OS : ta NumWorks devient une console de jeux

**XBOX-OS remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par un tableau de bord de console** : fond sombre, grande
affiche de l'appli choisie, carrousel de tuiles, Guide qui glisse depuis la
gauche et **des succès à débloquer en utilisant ta calculatrice**.

![Aperçu de XBOX-OS](docs/accueil.png)

<p align="center"><img src="docs/bureau.gif" alt="Navigation dans le tableau de bord de XBOX-OS" width="480"></p>

> Au démarrage, l'orbe verte s'allume dans le noir, « XBOX-OS » apparaît et
> la console te dit « Bienvenue, NumGamer ». Premier succès : 10G.

## Ce que fait XBOX-OS

### Le tableau de bord (touche 1)

- **L'affiche** : l'appli choisie prend tout le haut de l'écran, à sa
  couleur, avec son nom en grand, sa description et des bandes de lumière
  qui défilent.
- **Le carrousel** : toutes les applis épinglées puis **tes jeux `.nwa`**
  (▼ saute directement aux jeux), la tuile choisie s'entoure de blanc.
- **OK** : la tuile s'agrandit jusqu'à remplir l'écran, avec les trois
  points de chargement, puis l'appli démarre.
- En haut : ton profil **NumGamer**, ton **Gamerscore**, l'heure et la
  batterie.

### Les succès (touche 3)

16 succès à débloquer en vrai : ouvrir Calculs (« Premier calcul »), le
Grapheur (« Artiste des courbes »), Python (« Pythoniste »), lancer un jeu,
ouvrir 5 applis différentes, envoyer un GG à un ami… Chaque succès s'affiche
dans une **notification qui sort du bas de l'écran** avec son trophée et ses
points, et ton Gamerscore monte. Débloque-en 12 pour « Complétiste » (100G).

| | | |
| --- | --- | --- |
| ![Succès débloqué](docs/succes_toast.png) | ![Les succès](docs/trophees.png) | ![Un succès](docs/trophee_python.png) |

### Le Guide (touche 2)

Le Guide glisse depuis la gauche par-dessus le tableau de bord : ta carte de
joueur (avatar, Gamerscore, succès), l'accès aux succès et **tes amis en
ligne** avec ce qu'ils font (« Code en Python », « Cherche x »…). OK sur un
ami : tu lui envoies un **GG**.

<p align="center"><img src="docs/guide.gif" alt="Le Guide de XBOX-OS" width="480"></p>

## Images

| | | |
| --- | --- | --- |
| ![Démarrage](docs/boot_orbe.png) | ![Logo](docs/demarrage.png) | ![Tableau de bord](docs/selection.png) |
| ![Jeux](docs/jeux.png) | ![Ouverture d'une appli](docs/ouverture.png) | ![Guide](docs/guide_gg.png) |

## Touches

| Touche | Action |
| --- | --- |
| ◀ ▶ | parcourir le carrousel |
| ▼ ▲ | sauter aux jeux / revenir aux applis |
| OK ou EXE | lancer l'appli ou le jeu, choisir dans le Guide |
| 1, 2, 3 | Tableau de bord, Guide, Succès |
| Retour | fermer le Guide ou les succès (sur l'accueil : première appli) |

## Installation

### 1. Obtenir XBOX-OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. XBOX-OS ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/xbox-os-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Chaque jeu apparaît sur
   l'accueil.
3. Dans ta copie : onglet **Actions** > **Build XBOX-OS** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **XBOX-OS-Mac** ou **XBOX-OS-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/xbox-os.git && cd xbox-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer XBOX-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8785).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **XBOX-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer XBOX-OS.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer XBOX-OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : XBOX-OS remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (XBOX-OS utilise le port 8785).
- **Succès et heure** : la NumWorks n'a pas d'horloge interne ni de mémoire pour l'accueil ; les succès, le Gamerscore et l'heure restent tant que la calculatrice ne redémarre pas.
- **Mode examen** : les jeux sont refusés, et Python, Éléments ou Équations
  suivent les règles de l'examen comme d'habitude.
- **Accents** : la police de la NumWorks n'a pas de lettres accentuées ; les
  textes s'affichent sans accents.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours à l'accueil.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | tout le tableau de bord : démarrage, affiche, carrousel, succès et notifications, Guide et amis, animations |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | dessine les tuiles des applis, l'orbe, les trophées et l'avatar dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de XBOX-OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux. XBOX-OS est un projet de fan non officiel, sans lien avec Microsoft ni avec NumWorks : il imite seulement le style d'un tableau de bord de console, sans aucun logo ni image officiels.
