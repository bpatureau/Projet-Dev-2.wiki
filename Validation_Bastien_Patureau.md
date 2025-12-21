# Validation individuelle

---

## Nom de l’étudiant
Patureau Bastien

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
Nous avons tous créé le cahier des charges lors de réunion durant lesquelles chacun à partager ses idées. Je me suis chargé de la discussion avec le chatbot tout en écoutant le reste de mon groupe qui était dans un salon vocal avec moi. Nous nous sommes basé dessus pour faire le cahier des charges.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
Nous avons également créé le diagramme UML durant des réunions collaboratives pour réunir les idées de chacun.


<img width="721" height="520" alt="Diagramme sans nom drawio" src="https://github.com/user-attachments/assets/7bd28151-ccab-4b57-9f11-3d1a4fccf489" />
---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
[Commit](https://github.com/bpatureau/Projet-Dev-2/commit/19e38b2fdaba8b0eaaabcd21239999577959c4fc)

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
[Commit getter](https://github.com/bpatureau/Projet-Dev-2/commit/ace268f7a7c7e29b80bf752e094097b72d79798a)
[Commit Setter](https://github.com/bpatureau/Projet-Dev-2/commit/b98bc61406d311597766dbbe9527f104d17e4938)
### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
[Commit](https://github.com/bpatureau/Projet-Dev-2/commit/10f6d39af325956cf404d0372151d04b0b087654)

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
[Commit](https://github.com/bpatureau/Projet-Dev-2/commit/d6143a22dc9d589ded5b3038752727f2af387262)

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
- *expressions régulières*  
[Commit](https://github.com/bpatureau/Projet-Dev-2/commit/3f0eebecd4e7838a7bf9989ee3c38ce84e8e10b9)
- *filtres et maps*  
[Commit](https://github.com/bpatureau/Projet-Dev-2/commit/897694bce17bad844a7dbc4fab14b8c641850833)
- *fonctions lambda*  
[Commit](https://github.com/bpatureau/Projet-Dev-2/commit/897694bce17bad844a7dbc4fab14b8c641850833)
- *générateurs (hors property)*  
- *décorateurs*  
*→ Ajouter trois liens GitHub correspondant.*

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

#### Test init de la classe Liste_de_choix

# Tableau des situations de test - ListeDeChoix

## Méthode: `__init__(id_node, description)`

[Commit du test](https://github.com/bpatureau/Projet-Dev-2/commit/c04346f3c6834e480fcdeb6f11b87546b1c0cb12)
[Commit pre/post](https://github.com/bpatureau/Projet-Dev-2/commit/6c333f23a4a4d15acad1c710519a19c6688f8dec)

| # | Situation de test | Valeur(s) d'entrée | Valeur(s) de sortie / Résultat attendu |
|---|-------------------|--------------------|-----------------------------------------|
| 1 | Création valide | `id_node="debut"`<br>`description="Vous êtes à l'entrée"` | **Objet créé avec :**<br>- `node.id = "debut"`<br>- `node.propositions = []`<br>- Description accessible |
| 2 | ID vide | `id_node=""`<br>`description="Test"` | **Exception levée :**<br>`ValueError("L'id_node ne peut pas être vide")` |
| 3 | ID avec espaces | `id_node="node avec espaces"`<br>`description="Test"` | **Exception levée :**<br>`ValueError("...espaces...")` |
| 4 | ID avec quote simple | `id_node="node'test"`<br>`description="Test"` | **Exception levée :**<br>`ValueError("...quotes...")` |
| 5 | ID avec quote double | `id_node='node"test'`<br>`description="Test"` | **Exception levée :**<br>`ValueError("...quotes...")` |
| 6 | ID avec backslash | `id_node="node\\test"`<br>`description="Test"` | **Exception levée :**<br>`ValueError("...backslashes...")` |
| 7 | Description non-string | `id_node="test"`<br>`description=123` | **Exception levée :**<br>`TypeError("...chaîne de caractères...")` |
| 8 | ID avec tiret (valide) | `id_node="node-1"`<br>`description="Test"` | **Objet créé avec :**<br>- `node.id = "node-1"`<br>- Pas d'exception |
| 9 | ID avec underscore (valide) | `id_node="node_2"`<br>`description="Test"` | **Objet créé avec :**<br>- `node.id = "node_2"`<br>- Pas d'exception |
| 10 | ID alphanumérique (valide) | `id_node="Node123"`<br>`description="Test"` | **Objet créé avec :**<br>- `node.id = "Node123"`<br>- Pas d'exception |

---

## Méthode 2 : `_verifier_prerequis(prerequis, hero, affinites)`

[Commit du test](https://github.com/bpatureau/Projet-Dev-2/commit/d5e622fee32c416aed2cff3696bd719bc9c64324)
[Commit pre/post](https://github.com/bpatureau/Projet-Dev-2/commit/6c333f23a4a4d15acad1c710519a19c6688f8dec)

| # | Situation de test | Valeur(s) d'entrée | Valeur(s) de sortie / Résultat attendu |
|---|-------------------|--------------------|-----------------------------------------|
| 1 | Sans prérequis | `prerequis=None`<br>`hero=HeroTest()`<br>`affinites={}` | **Retour :**<br>`True` |
| 2 | Objet présent dans inventaire | `prerequis={"objet": "épée"}`<br>`hero=HeroTest(objets=["épée"])`<br>`affinites={}` | **Retour :**<br>`True` |
| 3 | Objet absent de l'inventaire | `prerequis={"objet": "bouclier"}`<br>`hero=HeroTest(objets=["épée"])`<br>`affinites={}` | **Retour :**<br>`False` |
| 4 | Caractéristique suffisante | `prerequis={"caracteristique": "force", "valeur_min": 10}`<br>`hero=HeroTest(caracteristiques={"force": 15})`<br>`affinites={}` | **Retour :**<br>`True` |
| 5 | Caractéristique insuffisante | `prerequis={"caracteristique": "force", "valeur_min": 20}`<br>`hero=HeroTest(caracteristiques={"force": 10})`<br>`affinites={}` | **Retour :**<br>`False` |
| 6 | Caractéristique exactement au minimum | `prerequis={"caracteristique": "force", "valeur_min": 15}`<br>`hero=HeroTest(caracteristiques={"force": 15})`<br>`affinites={}` | **Retour :**<br>`True` |
| 7 | Caractéristique inexistante | `prerequis={"caracteristique": "agilite", "valeur_min": 5}`<br>`hero=HeroTest(caracteristiques={"force": 10})`<br>`affinites={}` | **Retour :**<br>`False`<br>(considérée comme 0) |
| 8 | Or suffisant | `prerequis={"or_min": 100}`<br>`hero=HeroTest(or_=500)`<br>`affinites={}` | **Retour :**<br>`True` |
| 9 | Or insuffisant | `prerequis={"or_min": 100}`<br>`hero=HeroTest(or_=50)`<br>`affinites={}` | **Retour :**<br>`False` |
| 10 | Or exactement au minimum | `prerequis={"or_min": 100}`<br>`hero=HeroTest(or_=100)`<br>`affinites={}` | **Retour :**<br>`True` |
| 11 | Affinité suffisante | `prerequis={"pnj": "marchand", "affinite_min": 50}`<br>`hero=HeroTest()`<br>`affinites={"marchand": 60}` | **Retour :**<br>`True` |
| 12 | Affinité insuffisante | `prerequis={"pnj": "roi", "affinite_min": 50}`<br>`hero=HeroTest()`<br>`affinites={"roi": 10}` | **Retour :**<br>`False` |
| 13 | PNJ inexistant dans affinités | `prerequis={"pnj": "dragon", "affinite_min": 10}`<br>`hero=HeroTest()`<br>`affinites={"garde": 30}` | **Retour :**<br>`False`<br>(considérée comme 0) |
| 14 | Tous prérequis remplis (multiples) | `prerequis={"objet": "épée", "caracteristique": "force", "valeur_min": 15, "or_min": 100}`<br>`hero=HeroTest(objets=["épée"], or_=500, caracteristiques={"force": 20})`<br>`affinites={}` | **Retour :**<br>`True` |
| 15 | Un prérequis manquant (multiples) | `prerequis={"objet": "épée", "or_min": 200}`<br>`hero=HeroTest(objets=["épée"], or_=50)`<br>`affinites={}` | **Retour :**<br>`False`<br>(or insuffisant) |
| 16 | Prérequis non-dict (string) | `prerequis="pas un dict"`<br>`hero=HeroTest()`<br>`affinites={}` | **Exception levée :**<br>`PrerequisInvalideError("...dictionnaire")` |
| 17 | Prérequis non-dict (liste) | `prerequis=["épée", "bouclier"]`<br>`hero=HeroTest()`<br>`affinites={}` | **Exception levée :**<br>`PrerequisInvalideError("...dictionnaire")` |
| 18 | Hero sans inventaire | `prerequis={"objet": "épée"}`<br>`hero=HeroSansInventaire()`<br>`affinites={}` | **Retour :**<br>`False`<br>(gestion d'erreur) |
| 19 | Hero sans caracteristiques | `prerequis={"caracteristique": "force", "valeur_min": 10}`<br>`hero=HeroSansCarac()`<br>`affinites={}` | **Retour :**<br>`False`<br>(gestion d'erreur) |

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *en pratique*  

J'ai codé l'entièreté du fichier liste_de_choix ainsi que son fichier de test. J'ai également servi de conseillier aux autres membres du groupe en tant que peronne qui à déja eu le cours l'an dernier.

- *dans l’organisation*

J'ai pris en main l'organisation avec la création du git et j'en ai profité pour donner un cours particulier concernant l'utilisation de git car les autres membres du groupe n'étaient pas à l'aise avec l'utilisation de l'outil. J'ai assisté les autres membres du projet quand ils me le demandait tout en évitant de m'imposer.

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commits*  

`Action NomDeFichier Détail`

- *Nombre de commit*

J'ai 42 Commits au total. A noté que j'ai fait la vaste majorité des pull request entre dev et master ce qui gonfle mon nombre de commit.

- *utilisation de branches* 

Nous avons utilisé Master comme branche pour nos versions jouables, dev comme branche buffer sur laquelle faire tous nos merges et chacun d'entre nous a une branche personnelle à son nom. 

- *autres éléments pertinents
/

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

*Dernière mise à jour : [21/12/2025 10:40]*