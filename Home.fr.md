[English](Home) | [Español](Home.es) | **Français** | [Deutsch](Home.de) | [Українська](Home.uk) | [हिन्दी](Home.hi) | [日本語](Home.ja) | [中文](Home.zh)

# Accueil

Bienvenue sur le wiki d'Orcshot — une documentation de référence complémentaire, liée depuis la boîte de dialogue d'aide de l'application (menu Édition → Aide).

## Installation

**Depuis le PPA** (Ubuntu 24.04 LTS, Ubuntu 26.04 LTS, et les distributions basées sur Ubuntu comme Linux Mint) :

```
sudo add-apt-repository ppa:artificialorctelligence/orcshot
sudo apt update
sudo apt install orcshot
```

Consultez le [README principal](https://github.com/artificialorctelligence/orcshot#installing) pour compiler depuis les sources à la place.

## Réaliser une capture d'écran

Orcshot capture depuis le menu de l'icône de la zone de notification ou à l'aide de raccourcis clavier globaux — configurables dans Préférences → Général → Configurer les raccourcis clavier, et proposés automatiquement au premier lancement d'Orcshot (seul Cinnamon configure les raccourcis à votre place ; les autres environnements de bureau demandent de les associer manuellement dans leurs propres paramètres de clavier).

| Mode | Raccourci par défaut | Description |
|---|---|---|
| Capturer une zone | <kbd>Print</kbd> | Faites glisser pour sélectionner une zone rectangulaire de l'écran. |
| Capturer tout l'écran | <kbd>Ctrl</kbd>+<kbd>Print</kbd> | Capture tout, sur l'ensemble des écrans. |
| Capturer la fenêtre active | <kbd>Alt</kbd>+<kbd>Print</kbd> | Capture la fenêtre qui a le focus à cet instant. |
| Capturer une fenêtre... | *(aucun raccourci par défaut)* | Choisissez une fenêtre précise de façon interactive, même si elle n'a pas le focus. |
| Répéter la dernière zone | <kbd>Shift</kbd>+<kbd>Print</kbd> | Recapture exactement la même zone de l'écran que votre dernière capture de zone, sans avoir à la resélectionner. |

Chaque capture ouvre ensuite le sélecteur de destination (décrit [ci-dessous](#destinations)) — aucun mode ne passe directement à une destination unique de façon automatique.

## Les outils et leurs sous-modes

La plupart des outils de la barre d'outils ne font qu'une seule chose. Trois d'entre eux — Surligner, Masquer et Rogner — regroupent en réalité une famille de sous-modes apparentés qui partagent un même bouton de la barre d'outils et une même touche de raccourci ; le sous-mode que vous avez utilisé en dernier est celui que le bouton (ou sa touche) rappelle. Pour passer d'un sous-mode à l'autre, utilisez la liste déroulante située à côté du panneau de style de l'outil.

### Tous les outils en un coup d'œil

| | Outil | Description |
|---|---|---|
| ![Sélectionner](icons/select.png) | Sélectionner | Cliquez sur une forme pour la sélectionner, faites-la glisser pour la déplacer, ou faites glisser sur une zone vide du canevas pour sélectionner plusieurs formes à la fois par lasso rectangulaire. |
| ![Rectangle](icons/rectangle.png) | Rectangle | Dessine un rectangle (maintenez Shift pour un carré). |
| ![Ellipse](icons/ellipse.png) | Ellipse | Dessine une ellipse (maintenez Shift pour un cercle). |
| ![Ligne](icons/line.png) | Ligne | Dessine une ligne droite. |
| ![Main levée](icons/freehand.png) | Main levée | Dessine une ligne à main levée qui suit votre curseur, comme un stylo. |
| ![Flèche](icons/arrow.png) | Flèche | Dessine une flèche droite allant du point où vous commencez à faire glisser jusqu'au point où vous relâchez. |
| ![Texte](icons/text.png) | Texte | Ajoute une zone de texte modifiable. |
| ![Bulle de dialogue](icons/speech_bubble.png) | Bulle de dialogue | Une zone de texte à l'intérieur d'une bulle de dialogue — comme dans les bandes dessinées. La queue de la bulle part de l'endroit où vous commencez à faire glisser. |
| ![Numéro d'étape](icons/step_label.png) | Numéro d'étape | Dépose un cercle numéroté, dont le numéro s'incrémente automatiquement à chaque nouvel ajout — pour numéroter les étapes d'une séquence. |
| ![Émoji](icons/emoji.png) | Émoji | Insère un émoji en tant que forme modifiable et redimensionnable — double-cliquez dessus, puis utilisez le sélecteur ou le clavier d'émojis de votre système pour en changer. |
| ![Surligner](icons/highlight_group.png) | Surligner (H) | Un seul bouton, quatre sous-modes — [voir ci-dessous](#highlight-h). |
| ![Masquer](icons/obfuscate_group.png) | Masquer (O) | Un seul bouton, quatre sous-modes — [voir ci-dessous](#obfuscate-o). |
| ![Rogner](icons/crop_group.png) | Rogner (C) | Un seul bouton, trois sous-modes — [voir ci-dessous](#crop-c). |
| ![Redimensionner](icons/resize.png) | Redimensionner (Z) | Un effet appliqué à l'image entière, et non une forme dessinée — redimensionne tout le canevas. |

<a id="highlight-h"></a>
### ![Surligner](icons/highlight_group.png) Surligner (H)

La liste déroulante des modes, à côté du panneau de style, permet de choisir entre ces modes par leur nom uniquement - il n'y a pas d'icône distincte par mode, seulement le bouton Surligner présenté ci-dessus.

#### Sous-modes

| Mode | Description |
|---|---|
| Surligner | Applique une couleur de surligneur unie sur la zone sélectionnée, comme un marqueur — le reste de l'image demeure intact. |
| Éclairage ciblé | L'effet inverse : éclaircit et floute tout ce qui se trouve *à l'extérieur* de la sélection, attirant l'attention sur son contenu en atténuant tout le reste. |
| Coloration ciblée | Même principe « extérieur » que l'Éclairage ciblé, mais désature en niveaux de gris tout ce qui se trouve à l'extérieur de la sélection. |
| Agrandissement | Agrandit la zone sélectionnée sur place, comme une loupe. |

<a id="obfuscate-o"></a>
### ![Masquer](icons/obfuscate_group.png) Masquer (O)

Caviarde ou masque la zone sélectionnée. Comme pour Surligner ci-dessus, la liste déroulante des modes n'affiche que des noms, sans icône par mode.

#### Sous-modes

Répertoriés ici du plus sécurisé au moins sécurisé, dans l'ordre même de la liste déroulante :

| Mode | Description | Sécurité |
|---|---|---|
| Remplissage uni | Remplace entièrement la zone par une couleur unie (avec, en option, un texte d'étiquette prédéfini, par exemple « CAVIARDÉ »). Rien du contenu d'origine ne peut être récupéré. | **Le plus sécurisé** — recommandé pour tout élément sensible |
| Brouillage des couleurs | Remplace la zone par un bruit synthétique accordé à sa couleur globale. Résiste aux attaques de reconstruction connues (par exemple Depix), mais une teinte dominante peut rester déductible. | Moyennement sécurisé |
| Pixelliser | L'effet mosaïque classique de « pixellisation ». | **Non sécurisé** — reconstructible à l'aide d'outils accessibles à tous (Depix, unredacter), même avec le renforcement par bruit propre à cette application |
| Flou | Flou gaussien. | **Non sécurisé** — reconstructible à l'aide d'outils accessibles à tous |

Pixelliser et Flou sont des effets cosmétiques, pas de véritables caviardages — ne les utilisez pas pour ce que vous devez réellement garder confidentiel. Remplissage uni est le choix recommandé dès que le contenu compte.

<a id="crop-c"></a>
### ![Rogner](icons/crop_group.png) Rogner (C)

Contrairement à Surligner et Masquer, Rogner est une transformation de l'image entière, et non une forme dessinée — il modifie le canevas lui-même. Comme ci-dessus, la liste déroulante des modes n'affiche que des noms, sans icône par mode.

#### Sous-modes

| Mode | Description |
|---|---|
| Par défaut | Ne conserve que les pixels situés à l'intérieur de votre sélection et supprime tout ce qui l'entoure — le comportement habituel de « rogner à ce rectangle ». |
| Vertical | Supprime une bande verticale sur toute la hauteur et raccorde les moitiés gauche et droite restantes — pratique pour retirer une colonne indésirable au milieu d'une image sans toucher à ses bords. |
| Horizontal | Même principe, mais supprime une bande horizontale sur toute la largeur. |

## Préférences

Accessibles depuis le menu de l'icône de la zone de notification ou depuis le menu Édition de l'éditeur, elles sont réparties en cinq onglets :

- **Général** — la langue (voir [Langue](#language) ci-dessous), la taille des icônes, le lancement d'Orcshot au démarrage, l'éditeur d'images externe à utiliser, le fait que l'éditeur demande ou non d'enregistrer avant de fermer, la configuration des raccourcis clavier, ainsi que la fréquence (éventuelle) à laquelle Orcshot recherche des mises à jour en arrière-plan.
- **Capture** — l'inclusion ou non du pointeur de la souris dans les captures, la loupe affichée pendant la sélection d'une zone, ainsi que le son de l'appareil photo et la notification émis après une capture.
- **Sortie** — le modèle de nom de fichier (un mélange de marqueurs `${...}` à la manière de Greenshot et de codes `%` de strftime — cliquez sur le bouton `?` à côté du champ pour la liste complète), le compteur de fichiers, le format d'enregistrement principal, la copie ou non du chemin du fichier dans le presse-papiers après l'enregistrement, l'emplacement d'enregistrement, et les paramètres de qualité JPEG et de réduction des couleurs.
- **Destinations** — voir ci-dessous.
- **Imprimante** — la mise en page (réduire, agrandir, pivoter ou centrer pour ajuster, date et heure en pied de page) et le mode couleur (couleurs complètes, niveaux de gris forcés ou noir et blanc forcé).

<a id="destinations"></a>
### Destinations

Après chaque capture, Orcshot affiche un sélecteur proposant quoi en faire. Cinq destinations sont toujours intégrées :

| Destination | Description |
|---|---|
| Copier dans le presse-papiers | Copie l'image dans le presse-papiers du système. |
| Enregistrer | Enregistre silencieusement dans le dossier de captures d'écran que vous avez configuré (Préférences), sous un nom de fichier horodaté. |
| Enregistrer sous... | Ouvre un sélecteur de fichiers pour enregistrer où vous le souhaitez. |
| Modifier... | Ouvre l'image dans l'éditeur d'Orcshot. |
| Imprimer | Envoie l'image à une imprimante. |

Vous pouvez également ajouter vos propres **commandes externes** — tout programme à exécuter sur l'image capturée, par exemple un éditeur externe, un optimiseur ou un script de téléversement. Gérez-les depuis Préférences → Destinations, qui se divise en deux listes : **Par défaut** (les cinq destinations intégrées ci-dessus, chacune avec une case à cocher pour la masquer du sélecteur) et **Externe** (vos propres commandes, avec Ajouter, Modifier et Supprimer).

#### Ajouter une commande externe

Cliquer sur Ajouter propose deux modes :

- **Trouver une application** recherche parmi vos applications installées - Snap, Flatpak et installations natives - et remplit la commande à votre place : choisissez un résultat, vérifiez les champs pré-remplis, puis enregistrez. C'est la façon la plus simple d'ajouter par exemple GIMP, Krita ou un optimiseur d'images déjà présent sur votre système.
- **Ajouter une commande** est le formulaire simple, pour tout ce que Trouver une application ne couvre pas — un script, ou un programme que la recherche ne détecte pas (saisissez la commande et, si nécessaire, les arguments ; `{0}` dans le champ Arguments est remplacé par le chemin du fichier de l'image capturée).

#### Applications détectées automatiquement

Au tout premier lancement d'Orcshot, celui-ci recherche LibreOffice, OpenOffice, Krita et GIMP (via la même détection que la recherche Trouver une application — installation native, Snap ou Flatpak, la plus récente si plusieurs sont présentes) et ajoute automatiquement comme destinations de commande externe celles qu'il trouve, afin qu'elles soient disponibles d'emblée, sans configuration. Cela ne se produit qu'une seule fois : si vous en supprimez une par la suite, elle ne réapparaîtra pas, et cela n'écrase jamais une commande que vous avez vous-même déjà ajoutée sous le même nom.

## Enregistrer et rouvrir votre travail

L'enregistrement au format `.orcshot` conserve chaque forme que vous avez dessinée comme un calque modifiable à part entière, et non comme une image aplatie — en rouvrant le fichier (Fichier → Ouvrir, ou en double-cliquant dessus dans votre gestionnaire de fichiers), vous reprenez exactement là où vous en étiez. L'enregistrement en PNG, JPEG, etc. aplatit au contraire l'ensemble en une simple image, sans possibilité de modification ultérieure.

<a id="language"></a>
## Langue

Orcshot est disponible en anglais, espagnol, français, allemand, ukrainien, hindi, japonais et chinois. Par défaut, il suit le réglage de langue de votre système - aucune configuration nécessaire.

Pour utiliser une autre langue que celle de votre système par défaut (ou pour forcer l'anglais sur un système non anglophone), choisissez-en une explicitement dans Préférences → Général → Langue. Orcshot vous proposera de redémarrer pour l'appliquer. Sous Wayland, le menu de l'icône de la zone de notification est lui aussi traduit et suit ce même choix des Préférences, indépendamment de la langue de votre système.

Vous souhaitez corriger une traduction ou ajouter une nouvelle langue ? Consultez [TRANSLATING.fr.md](https://github.com/artificialorctelligence/orcshot/blob/main/TRANSLATING.fr.md) dans le dépôt — aucune programmation ni aucun code source requis.

## Pourquoi l'icône de la zone de notification sous Wayland n'a-t-elle qu'une seule action au clic ?

Sous X11, l'icône de la zone de notification d'Orcshot gère des comportements distincts pour le clic gauche et le clic droit : le clic gauche lance immédiatement une capture de zone, le clic droit ouvre le menu complet.

Sous Wayland, l'icône repose sur une implémentation sous-jacente différente, assortie d'une limitation amont réelle et bien connue : dès qu'un menu est attaché à l'icône, chaque clic — gauche ou droit — ouvre ce même menu. Il n'existe aucun moyen de mettre en place une répartition « le clic fait X, le clic droit fait Y » comme le permet X11. C'est documenté en amont : [launchpad.net/bugs/1910521](https://bugs.launchpad.net/bugs/1910521).

Ce n'est pas un bogue d'Orcshot, et ce n'est pas quelque chose que le code de cette application peut corriger — c'est une limitation de la plateforme, propre au protocole des icônes de la zone de notification sous Wayland. Si vous souhaitez une capture de zone en un seul clic, utilisez plutôt le raccourci clavier global (configurable dans les Préférences), dont le comportement est identique quel que soit l'environnement de bureau.
