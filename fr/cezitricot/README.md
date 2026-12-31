# CéZiTricot

Carnet de tricot pour Grist, en français (madeXcé) : laines, modèles, matériel, dessins et calculs.

Menu : Je tricote (compteur, projets), Modèles (catalogue, partir d'une laine), Mon stock (laines, matériel), En magasin, Atelier (sur mesure, dessins, convertir, glossaire), et les réglages.

- Accueil : le tricot en cours et son avancement, des idées à tricoter, le panier de laines et le geste du jour.
- Modèles : catalogue avec filtres (taille, aiguilles, épaisseur, matière) et tri, photos, patrons PDF, instructions par taille, laine d'origine et besoins par taille.
- Je tricote : un gros bouton compte les rangs, morceau par morceau (dos, manche 1, manche 2…), avec l'étape d'instructions en face.
- Glossaire : 47 termes de départ, à compléter et corriger. Les mots connus des instructions ouvrent leur définition.
- Panneau de gauche : recherche, tri et filtres. Sur téléphone, il s'ouvre avec « Filtrer » et la recherche reste en haut.
- Laines : marque, composition, bain, métrage et prix par pelote, photo, mètres disponibles une fois les projets réservés. La laine prévue par un modèle a aussi sa fiche ici, même à 0 pelote : ses caractéristiques remplissent le modèle. Filtres cumulables par nom, couleur, épaisseur, matière, marque, taille d'aiguilles et stock, dans un panneau à gauche. Une laine par ligne, avec ses couleurs, ses pelotes et les modèles faisables ; tri par marque, nom, épaisseur ou nombre de pelotes.
- Partir d'une laine : ce qu'une laine du stock permet de tricoter, en une ou plusieurs couleurs.
- En magasin : « ai-je cette aiguille ? » et le coût d'un modèle avant de l'enregistrer.
- Dessins : 27 grilles de base, un alphabet, un éditeur, et le calcul en centimètres sur un modèle.
- Sur mesure : longueurs et taille de départ calculées d'après des mensurations.
- Réglages : types, tailles, marques et autres listes modifiables sans code.

## Installer

Adresse à coller dans Grist : `https://cezionlyone.github.io/grist-widgets/fr/cezitricot/`

Dans le panneau de droite de la vue personnalisée, rubrique « Accès », choisissez « Accès complet au document ». Au premier affichage, un bouton crée les tables et les champs manquants. Les données déjà saisies sont conservées.

## Une page Grist par vue

Ajoutez `?vue=` à l'adresse pour n'afficher qu'une vue, par exemple `https://cezionlyone.github.io/grist-widgets/fr/cezitricot/?vue=laines`. Sans ce paramètre, l'appli complète s'affiche avec son menu.

Vues : `accueil`, `modeles`, `laines`, `materiel`, `projets`, `instructions`, `compteur`, `glossaire`, `dessins`, `calcul`, `mensurations`, `mesure`, `magasin`, `magique`, `convertir`, `reglages`.

La table Grist d'origine peut rester sur la page, réduite dans la barre du haut.

## Illustrations

Sans photo, l'appli dessine l'ouvrage, la pelote ou l'outil. La couleur vient de la teinte de la laine, ou du nom de sa couleur (colonne formule « Teinte affichée »). Une photo ajoutée remplace le dessin.

## Où sont les calculs

Les calculs sont des colonnes formules de Grist (métrages, faisabilité, prix, placement des dessins, sur mesure). Le rang en cours, l'avancement et les mots du glossaire présents dans une étape sont aussi calculés par Grist. Sans le widget, l'interrupteur « Rang fini » de la page Compteur de rangs ajoute un rang à chaque clic. Le widget envoie la saisie et affiche les résultats : sans lui, les tables et leurs formules continuent de fonctionner. L'éditeur de grilles, les aperçus en couleur et les actions groupées (réserver la laine d'un projet, dupliquer un modèle) demandent le widget.

Les textes du glossaire sont rédigés pour ce widget. Les liens mènent aux vidéos DROPS Design et aux pages du Craft Yarn Council.

Ce dossier ne contient que du code : ni patron, ni photo, ni mensurations.

La police des titres est Fraunces, sous licence SIL Open Font License 1.1 (© The Fraunces Project Authors).

Licence MIT. made X Cé
