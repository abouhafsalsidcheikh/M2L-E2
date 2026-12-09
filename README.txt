SITE DE LA MAISON DES LIGUES DE LORRAINE (M2L)
==============================================

Projet PPE1 « WEB-M2L », BTS SIO 1re année, Limayrac.

Site statique en HTML5 et CSS3 pour la Maison des Ligues de Lorraine.
Il comprend une page d'accueil qui présente la M2L et une page pour
chaque ligue de notre plot : le 2e étage du bâtiment A.


OUVRIR LE SITE
--------------

Le fichier d'entrée est index.html. On l'ouvre dans un navigateur, et
toutes les autres pages sont accessibles depuis le menu.

Les polices (Barlow) sont chargées depuis Google Fonts. Sans connexion
Internet, le site s'affiche quand même, avec Arial.


LES PAGES
---------

  index.html       Accueil de la M2L
                   Mission, financement, services proposés, tableau des
                   bureaux et des ligues, contact du directeur
                   (M. Lucien Sapin).

  volley.html      Ligue de Volley - bureau A201, ligue n°10
                   Les 9 rubriques d'une page sport.

  badminton.html   Ligue de Badminton - bureau A210, ligue n°02
                   Les 9 rubriques d'une page sport.

Chaque page sport contient les rubriques suivantes : historique, règles
du jeu, entraîneurs, catégories, lieu d'entraînement, jours
d'entraînement, calendrier des matchs, vidéos et contact.

Un sommaire en haut de la page mène à chaque rubrique grâce à des
ancres, et chaque rubrique a un lien « Retour aux rubriques ».

La ligue d'escrime (bureau A207) fait aussi partie du 2e étage, mais
elle n'a pas de page sur le site. Elle apparaît seulement dans le
tableau des bureaux de l'accueil.


ORGANISATION DES FICHIERS
-------------------------

M2L-E2/
├── index.html              page d'accueil (fichier d'entrée)
├── volley.html             page de la Ligue de Volley
├── badminton.html          page de la Ligue de Badminton
├── README.txt              présentation du projet (ce fichier)
├── qui_a_fait_quoi.txt     qui a fait quoi et fichier d'entrée (consignes de dépôt)
├── css/
│   └── main.css            feuille de style unique, commune à tout le site
└── images/
    ├── logo-m2l.png        logo de la Maison des Ligues
    ├── logo-volley.svg     logo de la Ligue de Volley
    ├── logo-badminton.svg  logo de la Ligue de Badminton
    └── terrain-volley.svg  schéma du terrain de volley


QUI A FAIT QUOI
---------------

  Aymane EL MOUSSAOUI BAKKALI   Mise en page du site (css/main.css)
                                et page d'accueil (index.html)

  Abouhafs Alsidcheikh          Page volley (volley.html), logo du
                                volley et schéma du terrain

  Adam Chiboub                  Page badminton (badminton.html) et
                                logo du badminton


RÈGLES DE CONSTRUCTION
----------------------

Pour que toutes les pages se ressemblent :

  - Une seule feuille de style : toute la mise en forme est dans
    css/main.css, et aucun style n'est écrit dans le HTML.

  - Même squelette pour chaque page sport : bandeau avec le menu,
    en-tête de page, sommaire (nav#rubriques), rubriques
    (section.rubrique) puis pied de page. Pour créer une nouvelle page
    sport, on part de volley.html.

  - Une couleur par sport : on la choisit avec une classe sur <body>,
    sport-volley (bleu) ou sport-badminton (vert). L'accueil garde le
    rouge de la M2L.

  - Code commenté : chaque fichier commence par un commentaire qui
    donne l'auteur et la version.

  - Adapté au téléphone : la mise en page s'ajuste aux tablettes et aux
    téléphones.


À SAVOIR
--------

Ce site est un projet scolaire. Les entraîneurs, les horaires, les
matchs et les adresses e-mail des ligues sont fictifs. L'adresse du
lieu d'entraînement du volley est inventée ; le Gymnase Clémenceau
(page badminton) existe vraiment, mais les entraînements de la ligue
qui y ont lieu sont inventés.
