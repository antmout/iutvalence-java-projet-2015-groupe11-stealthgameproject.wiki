<br>
# PROJET STEALTH GAME PROJECT 1ère année 2nd trimestre
<br>
<br>

## Jalon 0 : Stealth Game Project (groupe 11) – Description du projet

Dans le but de notre projet du deuxième semestre, nous souhaitons réaliser un jeu vidéo 2D, vu de dessus, afin de mettre en pratique le langage java et les méthodes de conception orientée objet que nous étudions. 

Concept :
Le joueur devra entrer dans un bâtiment, récupérer un ou plusieurs objets, et ressortir avec les objets récupérés sans se faire repérer.

Le joueur perd lorsque : 

-Il se fait repérer par un garde

-Il se fait détecter par une caméra ou autre dispositif de surveillance

Résultat final attendu :
Nous voulons avoir à la fin du projet un jeu abouti, où le joueur pourra mettre en œuvre des stratégies différentes pour atteindre la fin d’un niveau. Nous pourrions également inclure différents objets pour apporter différentes solutions à un même niveau.

Nous souhaitons aussi si possible permettre au joueur de créer son propre niveau afin d’augmenter l’expérience de jeu et de pouvoir offrir plus de niveau.

La carte se présentera sous la forme d’une grille de nombres qui représenteront les différentes cases qui composeront les niveaux (principe du tiles-mapping). On pourrait de plus par la suite ajouter des étages dans les niveaux.

De plus, nous allons essayer de rajouter un chronomètre afin de pouvoir comparer les performances des joueurs et de pouvoir établir un classement par niveaux.

Composition du groupe :
Pour réaliser notre projet, notre groupe sera composé de Sébastien Bergese, Corentin Chay, Nicolas Kelemen, Antoine Mouton, Maxime Vanbossel. 
<br>
<br>
<br>
## Jalon 1 : Stealth Game Project (groupe 11) – Description des cas (remastered)

Suite au jalon 0, nous allons décrire ici les différents cas d’utilisation composant le jeu, et les diagrammes de séquences correspondant.

Notre projet consiste à développer un jeu vidéo 2D, où le joueur incarne un personnage qui doit entrer dans un bâtiment, récupérer un objet, et ressortir. Tout cela sans se faire repérer.

# Diagramme des cas :
 
![Cas J1](https://github.com/antmout/iutvalence-java-projet-2015-groupe11-stealthgameproject/blob/master/Compte-rendu%20final/Jalon1/Cas%20J1.png)


# Description des cas:
<br>
## Menu principal

### Paramètres :


Début :
Le joueur lance le jeu.

Fin :
Une partie est lancée, ou l’éditeur de niveaux est lancé, ou l’application est fermée.

<br>
### Scénario :

![Séquence éditeur](https://github.com/antmout/iutvalence-java-projet-2015-groupe11-stealthgameproject/blob/master/Compte-rendu%20final/Jalon1/S%C3%A9quence%20J1%20Editeur.png) 
 
<br>
## Jouer

### Paramètres :

Début :
Une partie est lancée avec un niveau ouvert.

Fin :
Le joueur a terminé le niveau (il a récupéré l’objet et est parti avec) ou il a quitté le jeu ou il ferme l’application.

<br>
### Scénario :

![Séquence Jouer](https://github.com/antmout/iutvalence-java-projet-2015-groupe11-stealthgameproject/blob/master/Compte-rendu%20final/Jalon1/S%C3%A9quence%20J1%20Jouer.png) 


<br>
## Editeur

### Paramètres :

Début :
L’éditeur de niveaux est ouvert.

Fin :
Le joueur quitte l’éditeur ou il ferme l’application.

<br>
### Scénario :  

![Séquence Menu Principal](https://github.com/antmout/iutvalence-java-projet-2015-groupe11-stealthgameproject/blob/master/Compte-rendu%20final/Jalon1/S%C3%A9quence%20J1%20Menu%20principal.png)

<br>
## Jalon 2: Stealth Game Project (groupe 11)Document d’analyse et conception complet
<br>
Introduction :

Nous vous présentons l’analyse et la conception complète de Stealth Game Project : diagramme de cas, diagramme de séquence, diagramme de classe.

# Diagramme de cas 

![Cas](https://github.com/antmout/iutvalence-java-projet-2015-groupe11-stealthgameproject/blob/master/Compte-rendu%20final/Jalon2/Cas%20J2.png)

# Diagramme de classe :
 
 ![Diagramme de classe](https://github.com/antmout/iutvalence-java-projet-2015-groupe11-stealthgameproject/blob/master/Compte-rendu%20final/Jalon2/Diagramme%20classe.png)

# Diagramme de collaboration :

## Menu Principal :

![Collabo menu](https://github.com/antmout/iutvalence-java-projet-2015-groupe11-stealthgameproject/blob/master/Compte-rendu%20final/Jalon2/Collabo%20menu%20principal.png)

## Création de terrain :

![Collabo éditeur](https://github.com/antmout/iutvalence-java-projet-2015-groupe11-stealthgameproject/blob/master/Compte-rendu%20final/Jalon2/Collabo%20editeur.png)

## Jouer : 

![Collabo jouer](https://github.com/antmout/iutvalence-java-projet-2015-groupe11-stealthgameproject/blob/master/Compte-rendu%20final/Jalon2/Collabo%20menu%20jouer.png)