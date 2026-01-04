# Validation individuelle

---

## Nom de l’étudiant
*Baptiste Grolaux*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

*Quelles parties du cahier des charges avez-vous rédigées ?*  

le cahier des charges a été crée lors d'une réunion durant lesquelles chacun à partager ses idées.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

*À quelles parties du diagramme de classes avez-vous collaboré ?*  

Nous avons également créé le diagramme UML durant des réunions collaboratives pour réunir les idées de chacun

<img width="721" height="520" alt="image" src="https://github.com/user-attachments/assets/7f4baa76-c206-4dea-9509-f2cafa425a9a" />

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
[*→ lien du commit.*](https://github.com/bpatureau/Projet-Dev-2/commit/3b5ccd985a25c702b2f44a6d02670f7379b0bf12)


### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
[*→ lien du commit.*](https://github.com/bpatureau/Projet-Dev-2/commit/0675e443450596ca16c2d2f154165b06b06ca4da)
ligne 36, 40

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
ici pnjs permet de stocker le nom des pnj et leur affinites ainsi que de les trier pour l'afficahge
[*→ lien du commit.*](https://github.com/bpatureau/Projet-Dev-2/commit/6e07a03427a071a86dfc11f1de5bbb1ee68c280f)
ligne 14

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
permet de verifier que le pnj existe
[*→ lien du commit.*](https://github.com/bpatureau/Projet-Dev-2/commit/c29d2395ad2121995855b792761f7505d96f67f4)
ligne 5 et 26

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  

[*→ lien du commit.*](https://github.com/bpatureau/Projet-Dev-2/commit/6e07a03427a071a86dfc11f1de5bbb1ee68c280f)
ligne 14(expressions régulières),28(filtres et maps),29(fonctions lambda)

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

pre/post:
Fonction 1 : ajouter_pnj
```
Pre:
nom_pnj doit être une chaîne non vide
nom_pnj doit contenir uniquement des lettres (A-Z / a-z)
affinite_initiale doit être un entier (idéalement entre 0 et 100)
Post:
Si le nom est valide :
nom_pnj est ajouté à self.pnj
Son affinité est bornée entre 0 et 100
Si le nom est invalide :
Aucun PNJ n’est ajouté
Un message d’erreur est affiché
```
Fonction 2 : faire_choix
```
Pre:
self.node_courant n’est pas None
choix_index est un entier valide
Le node courant possède des propositions disponibles
Le héros et les PNJ existent
Post:
Si le choix est valide :
La conséquence du choix est retournée
Le node courant peut changer
L’aventure peut se terminer :
win = True si victoire
lose = True si défaite
Si le choix est invalide :
Aucun changement d’état
Un message d’erreur est retourné
```

***
test :
[*→ lien du commit.*](https://github.com/bpatureau/Projet-Dev-2/commit/c9a23e3ed82ebe83029d41b6dca8528b5b163e9b)

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- creation de la classe aventure
- aide lor du brainstorming du diagramme

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
bien qu'il y a un manque de commit de ma part dans ce projet. les commits que j'ai fais utilise un nom descriptif.
j'ai aussi travailler dans une branche personnelle. bien que j'ai oublier de faire des merges.
---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle*  
- *Qualité du travail remarquable*  
- *Concepts avancés bien utilisés*  
- *Réalisation particulièrement intéressante* → *ajouter lien GitHub*  
- *Explications claires et structurées*  
- *Description sous forme de User Story*

### *Exemples supplémentaires possibles :*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*  
- *Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones*  
- *Programmation concurrente*  
- *Packaging complet d’une application (exécutable autonome)*  
- *Mise en place d’un système de logs adéquat*  
- *Workflow collaboratif Git (branches parallèles)*  
- *Automatisation d’étapes DevOps (CI/CD)*  
- *Pipeline avec GitHub Actions*  
- *Script automatisant des tâches système*
- *...*

---

*Dernière mise à jour : 25/12/2025*