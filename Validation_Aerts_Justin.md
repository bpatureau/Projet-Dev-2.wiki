# Validation individuelle
### Nom de l’étudiant:
Aerts Justin

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

*Quelles parties du cahier des charges avez-vous rédigées ?* 

    J'ai créé les diagrammes dans draw.io et j'ai rédigé la totalité des critères avec mon équipe en appel vocal pour recueillir leur avis.
    Les discutions avec le chatbot/client on été faites par Bastien.

*Les avez-vous relues, complétées et corrigées ?* 

    J'ai eu l'aide des autres membres de mon groupe pour la correction du brouillon du cahier des charges et
    J'ai revus la discussions avec le chatbot/client.
---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?*

    J'ai créer l'UML ainsi que la représentation théorique d'un évènement de jeu.
    (première image: représentation théorique d'un évènement de jeu, deuxième image: UML)

<img width="703" height="504" alt="evenement1 drawio" src="https://github.com/user-attachments/assets/504a999b-e0e2-49ca-a0f5-bded3b8170e2" />

---

<img width="721" height="520" alt="UML_DEV2 drawio (2)" src="https://github.com/user-attachments/assets/4ab2d0de-1a29-4086-a156-34a05b959e74" />

---
UML correspondant au projet final:

<img width="731" height="992" alt="UMLfinal drawio" src="https://github.com/user-attachments/assets/c0171b41-8e2f-4543-82b4-f1d7d50f5d6b" />

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté objet : définir, instancier et utiliser.*  
**Les principes sont connu et comprit.**

    Ici la classe Hero utilise la classe Inventaire (ligne 1) dans son __init__ (ligne 38 à 48), la fonction creationhero (ligne 21) instancie la classe Hero avec un nom.
[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/b452b10078db3628de795de0eb2b3b101b6eac07)

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.* 

    @property est utilisé pour mes getter de la classe Hero, ligne 44 à 55 :
[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/d4b581628d6ab91f03b13184de0e71ea7d318fda)

    @get_argent.setter dans inventaire.py, ligne 25 à 27 :
[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/67f84997c1bf204d61633da442c72a3a80409fe3)

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*

    Le dictionnaire nomhero = {} stocke l'instance de Hero sous le nom du hero choisis, ligne 5 et 24 : 
[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/67f84997c1bf204d61633da442c72a3a80409fe3)

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
- *expressions régulières*  
- *filtres et maps*  
- *fonctions lambda*  
- *générateurs (hors property)*  
- *décorateurs*

    1) @property ajouté en getter pour la classe Hero dans hero.py, ligne 50, 53, 59 :
[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/73f41cc8eb32ec539d57c036a888b1dbb6215030)

    2) @patch dans la classe dans test_hero.py, c'est un décorateur qui simule un appel de fonction dans le code, ligne 47, 52, 57 et 62 :
[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/d6bebe8c362eef0320f5ce818564ed9a7b43caea)

    3) regex de la librairies re sert a vérifier l'intégrité d'un string, ligne 2 et 11 à 14 de hero.py :
[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/b0de8fdb8a3043efdb5b622d357eef640193ba26)
---

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*

    - PRE POST de __init__ de hero.py ligne 43-70:
 
[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/e8f42766c5aa548b6a1ca8dae26eec59173a6a72)

    - PREPOST de modif_competance de hero.py ligne 104-119:
 
[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/e8f42766c5aa548b6a1ca8dae26eec59173a6a72)

*Deux tests unitaires pertinents.*
 
    Le fichier test_hero.py contient 12 test et a un code coverage de 73%

[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/6a340077f41c8a217e380d30d1b9f572f2db331b)

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *en pratique*

    - J'ai fait le module hero.py, ses tests unitaire test_hero.py et corrigé inventaire.py.
    - J'ai fait quelques test non concluant sur le GUI
    - J'ai corrigé certain appel d'attributs dans aventure et main, ainsi que renommé l'ensemble des get_or_ (et code affilié)
      en get_argent dans l'ensemble des fichier JSON
    - Bastien et moi avons fait les deux versions UML et le cahier des charges ensemble.

- *dans l’organisation*

    - Au départ, c'est moi qui est pris contact avec tout les membres du groupe,
      créez un serveur discord pour que l'on puisse s'organiser et travailler ensemble.

    - J'ai programmé des réunions en ligne au début du projet pour que l'on puisse se répartir le travail
      et avoir une vision commune du projet final.
 
### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commit* 

    Nous n'avons pas de convention stricte, il faut juste que la description soit clair et synthétique. Mais, j'ais essayé de garder un structure qui décrit le nom de ce que j'ajoute et dans quel fichier.
 
    (ex : déplacement de testglobal.py dans test_unitaire et ajout de test_hero.py)

- *nombre de commit*

    Mon pseudonyme GitHub est Caribouspatial et le nbr de commit comptabilisé sur le master est de 63.
    Pycharm me comptabilise sans compter les Merge 71 commit et 77 en comptant les Merge.
    La raison de cette différence, selon moi, est que Pycharm compte les commit sur toute les branches et GitHub compte uniquement sur la branche master.

https://github.com/bpatureau/Projet-Dev-2/graphs/contributors 

- *utilisation de branches*  

    Une master qui contient le code final et fonctionnel et qui demande un pull request avec approbation du groupe,
    une dev qui contient le code à valider mit en commun pour tous et des branches dev pour chacun.

- *autres éléments pertinents*
    Les Merge de Baptiste et Yonas ont du être fait par Bastien et moi , pour que leur travail soit implémenté dans la branche dev.
---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle*
 
    Les deux seules personne ayant travaillé de manière conséquente sur le travail sont Bastien et moi, voir les contributeurs:
    https://github.com/bpatureau/Projet-Dev-2/graphs/contributors 

- *Qualité du travail remarquable*
    
    Le test unitaire test_hero.py est le test unitaire le plus complet du projet et utilise à bon escient des décorateurs avancé.

    [lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/d6bebe8c362eef0320f5ce818564ed9a7b43caea)
  
- *Concepts avancés bien utilisés*

    1) Les mock_input (de la librairies pytest) est un objet qui sert à inspecter les appel fait par @patch
    2) Les side_effect est une liste de valeurs simulée d'input, dans mon utilisation, au premier appel de patch, la valeur est "5", et au deuxième "1."

[lien de commit](https://github.com/bpatureau/Projet-Dev-2/commit/d6bebe8c362eef0320f5ce818564ed9a7b43caea)


test unitaire exhaustif:

    code coverage de test_hero.py est de 73 % :
    commande utilisée :  pytest script/test_unitaire --cov=classes --cov-report=term

<img width="631" height="270" alt="image" src="https://github.com/user-attachments/assets/5020df71-d534-43a8-8304-0d0006b2170f" />

- *Réalisation particulièrement intéressante* → *ajouter lien GitHub*  
- *Explications claires et structurées*
- *Description sous forme de User Story*

### *Exemples supplémentaires:*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*

    Il n'y a pas de DB, mais des fichiers JSON qui contiennent des aventures pré faites.
 
- *Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones*  
- *Programmation concurrente*  
- *Packaging complet d’une application (exécutable autonome)*  
- *Mise en place d’un système de logs adéquat*  
- *Workflow collaboratif Git (branches parallèles)*

    J'ai du réécrire certain chemin et appel d'attributs suite à une mise en commun,
    notamment le passage du nom de l'attribut de or (mot réservé) à argent.
---

*Dernière mise à jour : [20 décembre 2025]*