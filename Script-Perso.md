Carmo Silveirinha Tiago 2TL1

Ce travail a été réalisé à l'aide d'une IA

[Lien vers le dossier du code ](https://github.com/Yolino/DEV-2-T201-SCRIPT-PERSO)

[Lien vers la vidéo ](https://ephec-my.sharepoint.com/:v:/g/personal/he202353_students_ephec_be/EeqGoaoSyJxBnnWTPx7YJIEBDjDvVt9vXXvZtip26jujhw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7hE3IK)

# Fonctionnalités SMART (Générées par Chat GPT 4.0)

## Spécifiques :

### Création et gestion des fichiers CSV :
* Ajouter des produits avec des détails (nom, quantité, prix, catégorie) dans des fichiers CSV avec vérification de leur existence​
* Fusionner plusieurs fichiers CSV en un seul fichier consolidé​

### Recherche ciblée :
* Rechercher des produits par catégorie ou par plage de prix​

### Génération de rapports :
* Générer des rapports détaillés (en TXT ou CSV) sur les données consolidées, triées ou filtrées, avec des métriques comme la quantité totale et la valeur des stocks​

## Mesurables :
* Les métriques telles que le total des produits, la quantité totale et la valeur totale des stocks permettent de mesurer directement les résultats des opérations sur les données​

## Accessibles :
* Les utilisateurs peuvent interagir avec les données via un menu dans le programme principal, permettant des actions comme la recherche, le tri, et la génération de rapports sans manipulation directe des fichiers​

## Pertinentes :
* L'accent est mis sur la gestion efficace des données d'inventaire, ce qui est essentiel pour des applications commerciales ou logistiques.

## Temporellement définies :
* Bien que non explicite, les fonctionnalités peuvent être programmées pour des mises à jour régulières des rapports ou des opérations en fonction des besoins.


# Rapport sur l'utilisation des outils d'IA

## IA utilisé:
* J'ai uniquement utilisé ChatGPT 4.0. J'ai commencé par établir un plan d'attaque du projet en lui soumettant les consignes du projet. Comme on peut le voir dans le screen ci-dessous, il m'a proposé 4 fichiers Python afin de séparer les différents outils nécessaires et de les utiliser dans le main.py, qui sera le point d'entrée de mon projet.

![Capture d’écran 2024-12-15 205651](https://github.com/user-attachments/assets/d7e4032e-4de5-40fb-949e-f2e9e7485cdf)

* Afin de construire un code fonctionnel, j'ai construit mon code par petits bouts afin de bien comprendre ce que je faisais et aussi pour l'aiguiller sur les points qui me semblaient nécessaires. En effet, quand on en demande trop à l'IA, le résultat n'est pas souvent celui qu'on voulait.

## Les pours et contres:

### Pours:

* Au début, quand je lui demandais quelque chose, il créait le code dans le fichier qui lui appartenait, ce qui était très agréable, car je devais juste lui dire dans quel fichier je travaillais et je pouvais lui demander d'ajouter des fonctionnalités à ma guise.

![Capture d’écran 2024-12-15 211317](https://github.com/user-attachments/assets/77340d2a-868f-46fd-a591-141245db4066)

* Lors de la création des fichiers CSV, il a réussi à les créer rapidement. Il a aussi trouvé des idées de catégories ainsi que de produits et de leurs prix, ce qui a été un très gros gain de temps.


### Contres:
* Après un certain temps dans la même conversation, j’ai remarqué que l’IA commençait à se perdre dans les fichiers du projet. Par exemple, comme on peut voir dans le screenshot ci-dessous, elle écrivait le code destiné à main.py dans report_generator.py.

![Capture d’écran 2024-12-15 212006](https://github.com/user-attachments/assets/0af694bf-0c9e-408b-a2b7-c720b54fc08c)

* À plusieurs reprises, lorsque je demandais à l'IA d'implémenter deux fonctionnalités en même temps, elle n’en traitait qu’une seule.

### Conclusion des pour et contre :

Bien que l’IA ait montré une grande efficacité pour certaines tâches comme la structuration initiale et les ajouts simples, elle présente des limites dans le suivi des demandes multiples ou dans des projets complexes.



