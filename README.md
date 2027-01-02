# c113-projet-Comment-Julia
# Mes Recettes – Projet C113

Site en ligne : https://munozjulia19-rgb.github.io/c113-projet-Comment-Julia/

## 1. 🎨 Présentation du projet

### Concept

- Thème choisi : les recettes de desserts apprises pendant ma formation en cuisine
- Public cible : toutes les personnes qui souhaitent découvrir et apprendre de nouvelles recettes
- Objectifs du site :
  - centraliser et numériser mes recettes, qui étaient conservées sur papier
  - les retrouver facilement et les conserver durablement
  - partager mes connaissances culinaires

### Fonctionnalités prévues

- Navigation : un menu en haut de chaque page (Accueil, Recettes, Projets, Contact)
- Sections principales :
  - Accueil : mon logo et ma photo
  - Recettes : une galerie de 4 cartes, chaque carte mène à sa recette
  - Projets : l'objectif du site
  - Contact : mes coordonnées
- Contenus proposés : tarte aux pommes, orange et noix ; mousse au chocolat noir ; coulis de fraises ; panna cotta

## 2. 📚 Parcours d'apprentissage

### Ressources utilisées

- Cours : les informations et les vidéos de mon professeur
- Formation : « Créez votre site web avec HTML5 et CSS3 », pas encore terminée
- Vidéo YouTube, au début, pour trouver des idées pour ma page : « Learn HTML and CSS in one easy project! », de Faiz Dev (https://www.youtube.com/watch?v=4VmEk7bnzno). Elle m'a aussi servi pour les transitions, le placement des images et les boutons.
- Site Nuxy :
  - exercices, que j'appliquais ensuite à mon site
  - guide de projet en 9 étapes
  - outil couleurs (https://www.nuxy.ch/outils/couleurs)
  - outil poids des sélecteurs CSS (https://www.nuxy.ch/outils/poids)
- Recettes : mes fiches de cours et mon travail de formation en cuisine

D'où vient mon code :

- Pages de recettes : la base vient de Nuxy, et je l'ai adaptée à mes recettes.
- CSS : des idées et des morceaux viennent de la vidéo YouTube, du cours « HTML5 et CSS3 » et de mon professeur.
- L'aide de l'IA est expliquée dans la partie 5.

### Progression

Avant de coder :

- Je savais dès le début que je voulais faire une page de recettes.
- J'avais déjà mes recettes, faites pendant mon ancienne formation.
- J'ai préparé toutes les recettes que je voulais mettre.
- J'ai cherché mes photos et je les ai ajoutées en JPEG.

Organisation du projet :

- J'ai d'abord créé le dossier des images, `index.html` et `style.css`.
- J'ai ajouté le dossier des polices plus tard, car on ne l'avait pas encore vu en cours.

Couleurs, images et polices :

- J'ai choisi ma palette après avoir regardé une vidéo : beige, blanc et marron.
- J'ai choisi mes polices plus tard.
- J'ai utilisé mes propres photos pour les recettes.
- J'ai créé mon logo avec un outil en ligne trouvé avec Google : j'ai décrit ce que je voulais, puis j'ai choisi celui qui me plaisait.
- J'avais trouvé une image de fond sur internet, mais elle n'était pas libre de droits. Je l'ai enlevée et remplacée par des images de fond créées avec l'IA.

Première page HTML :

- Au début, je n'avais aucune idée de comment faire un site. J'ai compris peu à peu, avec les cours de mon professeur.
- J'ai commencé par une seule page, avec mes recettes. Je ne savais pas encore qu'il fallait une page d'accueil, je l'ai compris après.
- J'ai gardé ma page de recettes et j'ai ajouté les autres pages.
- J'ai écrit le début de la page (doctype, langue, charset, viewport, titre, favicon et lien vers le CSS) avec ce que j'ai appris dans ma formation en ligné.
- J'ai fait ma navigation moi-même. Au début, mon bouton Contact était différent.
- Ensuite, j'ai modifié ma page pour suivre la structure demandée par mon professeur.

CSS de base :

- J'ai d'abord écrit le code d'une seule recette, la tarte. Les autres sont venues après.
- J'ai créé mes variables CSS.
- J'ai fait le header et le footer avec mon professeur.
- J'ai modifié ma navigation et mon CSS tout au long du projet.

Menu des pages :

- Avec mon professeur, on a d'abord marqué la page ouverte avec « active » dans le menu.
- Ensuite, mon professeur nous a demandé d'utiliser `aria-current` à la place. Je l'ai changé à la maison, sur les 4 pages du menu.

Contenu et style des pages :

- Au début, je mettais mes images avec seulement leur taille. Avec Nuxy, j'ai appris à ajouter l'attribut `alt` pour décrire l'image et améliorer le référencement.
- J'ai d'abord mis `:hover` et `:focus` sur mon bouton, avec un style vu dans une vidéo. Ensuite, je l'ai modifié avec mon professeur.
- J'ai fait la mise en page avec Flexbox et Grid.

Grands écrans :

- J'ai fait cette partie à la fin. J'ai vérifié plusieurs fois mes images et mes espacements dans le CSS.
- J'avais écrit moi-même la première media query, à 768 px. Je l'ai corrigée avec l'IA, et celle à 1024 px a été ajoutée avec l'IA.
- Avec mon professeur, on a limité la largeur du contenu et on l'a centré.

Dates de mon travail :

J'ai fait des commits dans WebStorm pendant tout le projet. Mais un commit reste sur mon ordinateur. Pour l'envoyer sur GitHub, il faut aussi faire un push. Après le 30 septembre, mes commits ne sont pas partis sur GitHub. C'est pour ça qu'on ne voit pas tout mon travail d'octobre et de novembre dans l'historique GitHub.

Mes commits dans WebStorm :

- 23 et 30 septembre 2026 : premiers essais de la page d'accueil et du CSS
- 1er et 12 octobre 2026 : révision du code
- 13, 14 et 15 octobre 2026 : mise à jour des images
- 28 octobre et 2 novembre 2026 : mises à jour du site
- 2, 4, 5 et 7 novembre 2026 : travail sur le menu
- 7 et 14 novembre 2026 : menu et images
- 21 et 23 décembre 2026 : descriptions
- 27 décembre 2026 : amélioration des pages Accueil et Contact
- 29 décembre 2026 : correction des descriptions des images

Ce qu'on voit sur GitHub :

- 16 septembre 2026 : création du dépôt
- 23 et 30 septembre 2026 : mes premiers commits
- 23 décembre 2026 : ajout des autres pages, des polices et des images
- 29 décembre 2026 : images en WebP, pages du coulis et de la panna cotta, nouvelle mise en page et corrections
- 31 décembre 2026 : suppression des anciennes images

## 3. 🛠️ Outils et méthodologie

### Environnement de travail

- IDE : WebStorm
- Navigateur utilisé : Microsoft Edge
- Versioning : Git + GitHub, site publié avec GitHub Pages
- Images : Squoosh, pour les réduire et les convertir en WebP
- Validation : validateur W3C, Lighthouse, WAVE

### Méthodologie

- Approche mobile-first : le CSS de base est pour le téléphone, puis des media queries à 48rem (768 px) et 64rem (1024 px) sont prévues pour les écrans plus grands
- Mise en page avec Flexbox et Grid
- Couleurs, polices et espacements définis dans des variables CSS

### Choix de design

- Palette de couleurs :
  - Couleur principale : `#8a4636` – terracotta foncé (logo, titres, page active du menu)
  - Couleur secondaire : `#ffffff` – blanc (cartes)
  - Couleur d'accent : `#1c1410` – brun très foncé (derrière l'image de l'accueil)
  - Couleur de texte : `#603b20` – marron
  - Couleur de fond : `#fef0d3` – crème
- Typographies :
  - Titres principaux : Monsieur La Doulaise (fichier dans `/fonts`)
  - Texte : Poppins (fichiers dans `/fonts`)

## 4. ✅ Tests et validation

Mes tests :

- J'ai contrôlé mon site avec WAVE. Il y avait une alerte, sans gravité.
- J'ai parcouru mon site au clavier avec la touche Tab.
- J'ai regardé mon site en taille téléphone et ordinateur, dans l'outil de simulation du navigateur.

Les résultats détaillés ci-dessous ont été mesurés avec l'aide de l'IA les 29 et 31 décembre 2026.

### Validation technique

- HTML : 0 erreur sur les 8 pages (validateur W3C)
- CSS : 0 erreur (validateur W3C)
- Lighthouse, page Recettes, le 29 décembre 2026 :

| Mesure | Mobile | Ordinateur |
|---|---|---|
| Performance | 99/100 | 100/100 |
| Accessibilité | 100/100 | 100/100 |
| Bonnes pratiques | 100/100 | 100/100 |
| SEO | 100/100 | 100/100 |

- Avant l'optimisation des images, la performance mobile de cette page était de 77/100.

### Compatibilité

- Navigateur : Microsoft Edge
- Tailles d'écran simulées : téléphone (320 et 390 px), tablette (768 px) et ordinateur (1280 px). Rien ne dépasse de l'écran.

### Accessibilité

- Attributs alt : présents sur toutes les images
- Hiérarchie des titres : un seul `h1` par page
- Contraste des couleurs : contrôlé, le texte se lit bien sur les fonds
- Navigation clavier : tous les liens sont accessibles avec Tab, dans le bon ordre, et on voit où on est
- Zoom 200% : le texte reste lisible et rien ne dépasse

## 5. 🤖 Usage de l'IA

### IA utilisée

- Nom et version : Claude (Anthropic)
- Contexte : images de fond, corrections du code, tests, aide à la rédaction et correction de l'orthographe
- Période : à partir du 16 décembre 2026

### Utilisation détaillée

Ce que j'ai fait moi-même :

- le choix du thème, des polices et de la palette
- mes recettes et mes photos
- la première version du site, avec les exercices de Nuxy, ma formation et mon professeur
- le système de cartes pour les recettes, fait avec mon professeur
- les modifications dans WebStorm et la mise en ligne sur GitHub

Ce que j'ai fait avec l'aide de l'IA :

- les images de fond `font.webp` et `fond-contact.webp`, créées par l'IA pour rendre mes pages plus jolies
- trouver et corriger des erreurs dans mon HTML et mon CSS
- des lignes de code proposées par l'IA pendant ces corrections, pour l'accueil, la page Contact, les pages de recettes et les grands écrans. Je les ai ajoutées moi-même dans WebStorm.
- les tests détaillés de la partie 4
- la rédaction de ce README, à partir de mes explications, et la correction de l'orthographe

Je n'ai pas demandé à l'IA de générer mon site. J'avais déjà une première version, et je l'ai améliorée avec ses corrections.

### Proportion

Je ne donne pas de pourcentage. Les deux listes ci-dessus montrent ce que j'ai fait moi-même et ce que j'ai fait avec l'aide de l'IA.

## 6. 🎯 Bilan personnel

### Ce que j'ai appris

- Comprendre les bases du code HTML et CSS, avec les exercices de Nuxy et les cours de mon professeur
- Créer un site avec plusieurs pages HTML et les relier entre elles avec des liens : on clique dans le menu ou sur une carte, et la bonne page s'ouvre
- Construire une page avec un header, un contenu principal et un footer
- Créer des variables CSS pour réutiliser mes couleurs
- Adapter ma page aux grands écrans avec une media query
- Mettre mon site en ligne avec GitHub
- Utiliser WebStorm, Git et GitHub, et les connecter entre eux pour envoyer mon code
- Décrire mes images avec l'attribut `alt`
- Utiliser `aria-current` pour marquer la page ouverte dans le menu
- Donner un style aux liens et aux boutons avec `:hover` et `:focus`
- Faire une mise en page avec Flexbox et Grid
- Ajouter mes propres polices au site
- Choisir le bon format et la bonne taille pour mes images

### Difficultés rencontrées

- Mes commits restaient sur mon ordinateur et ne partaient pas sur GitHub. J'ai compris qu'il faut faire un commit, puis un push.
- Mes polices téléchargées ne s'affichaient pas, et je n'ai pas compris pourquoi presque jusqu'à la fin du projet.
- J'ai demandé de l'aide à mon professeur, qui a vu ce qui manquait : mon site utilisait la police par défaut, pas celles que j'avais ajoutées.
- La mise en page avec Flexbox et Grid m'a pris beaucoup de temps.
- Je ne pouvais pas toujours suivre tout le cours en classe. J'ai donc beaucoup travaillé à la maison, en regardant les vidéos du cours.
- Au début, je ne connaissais pas les bons formats d'image et j'ai mis mes photos en JPEG. Ensuite, je les ai réduites et converties en WebP avec Squoosh.
- J'ai compris qu'une image trouvée sur internet n'est pas toujours libre de droits. J'ai donc changé mon image de fond.

### Réussites et fiertés

- C'est mon premier site, et je suis contente du résultat.
- Je suis fière de mon projet, parce que c'est moi qui ai fait toute l'organisation.
- J'ai pris des idées chez mon professeur et ailleurs, et j'en ai fait mon propre projet.
- J'ai donné beaucoup de temps à ce projet, à la maison et pendant mes vacances. J'ai préféré tout vérifier pour rendre un bon travail.

### Améliorations possibles

- Ajouter plus de recettes. Je veux continuer pendant mon temps libre, même quand le projet sera fini.
