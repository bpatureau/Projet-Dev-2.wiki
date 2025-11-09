## Demande de Mr. Ludo - 6 novembre 2025

***

## Clients
Mr Ludo est une IA de discussions interactive, « Entrepreneur passionné, développeur de jeux narratifs » créée par Xavier Dubruille.

## Présentation projet
Mr. Ludo veut la création d'un jeu narratif basé exclusivement sur du texte. Il aimerait un jeu aux embranchements multiples donnant au joueur une sensation de liberté et de mystère. Ce jeu serait donc un jeu de rôle (RPG) dans lequel le personnage incarné par le joueur rencontrerait événement sur événement pour le mener jusqu'à la fin de l'histoire. De multiples choix doivent être proposés au joueur pour chaque événement afin de garder une sensation de liberté. Un système d'inventaire et de conséquences par rapport aux choix du joueur doit donner l'impression d'un monde vivant.

## Objectifs client 
-Immerger le joueur dans une histoire ou les choix entraînent des conséquences.
-Jeu accessible (rampe pour personne à mobilité réduite)
-Rendre hommage aux jeux d’aventure classique (ex : ZORK)

## Intervenants
Le client est Maxime Ludo
Les membres de l’équipe A sont :
AERTS	Justin
BERHART	Yonas
GROLAUX	Baptiste
PATUREAU Bastien

## Cibles
-Les amateurs de jeux d’aventure narratifs, ceux qui aiment s’immerger dans un univers riche sans forcément avoir besoin de graphisme spectaculaires.
-Les fans de jeux textuels classiques qui recherche cette ambiance un peu rétro, où chaque mot compte.
-Les joueurs « casual », qui veulent s détendre avec une expérience simple, accessible et intuitive, où ils peuvent faire des choix et voir l’histoire évoluer selon leurs décisions
 
## Fonctionnalités attendues
       Principal:
	1 : des évènements avec des choix multiples : 
            - proposition des choix
            - enregistrement de la réponse pour une réutilisation ultérieure
            - pourcentage de chance de réussite par action
            - résolution de l'évènement (fin ou passage à l'évènement suivant)

	2 : passage à un autre évènement :
            - départ influencé par les choix enregistrés de l'évènement précédent
            - proposition de choix en conséquence
            
	3 :  fiche de fin
            - affiche la fin
            - ensemble des résultats / action effectuée

        4 : personnage
            - unique à chaque partie
            - nom
            - (caractéristique -> roster de personnage)
            - inventaire

        4.1 : inventaire 
            - array / objet
            - objet(s) utile(s) (permettent d'ajouter des choix lors d'évènement)

        5 : interface graphique
            - voir charte graphique
        Secondaire:
        

         2 : sauvegarde(s)
            - instance de classe AVENTURE
            - créée en départ de jeu (unique à chaque partie)
            - crée un fichier qui contient les données de AVENTURE en quittant le programme

         3 : roster
            - sélection de personnage avec des caractéristiques de départ différentes

## Contraintes
- voir budget
- obligatoirement en python
- 2 interface (textuelle et graphique)
- des choix important
- inventaire
## Charte graphique/ ergonomie
- (Textuel)2 zones, une de texte qui explique la situation de l’évènement et donne les options à taper (taper uniquement le n° de l’option ex : A, B ,C,… ) et la zone où l’on peut écrire.
- (Graphique) 2 zones, une de texte qui explique la situation de l’évènement et une zone avec les options cliquables.

## Budget
Fauché ☹

## Planification
Le projet est prévu sur une période d’un mois, par itérations de chaque weekend plus les TP. Le projet est dû pour le 19 décembre.

## Prototype (Minimum fonctionnel)
Minimum 2 évènements avec l’un qui mènent à l’autre, avec des choix variables sur le deuxième évènement en fonction des choix fait lors du premier. Deux mauvaise fin et une bonne résolution.

## UML
<img width="721" height="520" alt="UML_DEV2 drawio (2)" src="https://github.com/user-attachments/assets/3e753eae-5f81-45b0-bb9a-2dc144d42c12" />
