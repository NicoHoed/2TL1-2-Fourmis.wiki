# Diagramme de classe UML

![UML img](https://github.com/NicoHoed/2TL1-2-Fourmis/blob/main/UML_1.png)

# Choix de modélisations

## Outil

Nous avons utilisé le logiciel **LucidChart** pour modéliser notre diagramme.

## Modélisation du diagramme UML

Nous avons commencé par représenter la classe `Ant`. Celle-ci hérite des types de fourmis. Il y a donc trois relations d'héritage liées à `Ant` :

- **`Queen`**  
    La reine **pond les œufs**.

- **`Soldier`**  
    La colonie les utilise pour **défendre le nid**.

- **`Worker`**  
    Les ouvrières **cherchent la nourriture** et **l'apportent au nid**.


Ensuite, nous avons ajouté la classe `Colony`. Nous avons utilisé une relation de composition. La classe `Colony` est reliée à la classe `Ant` par composition : une colonie de fourmis est composée d'une ou plusieurs fourmis. Au début, la reine est la seule fourmi de la colonie, puis elle peuple sa colonie d'autres fourmis. Une fourmi fait partie d'une seule colonie. Les cardinalités sont donc `1..n` (côté `Ant`) et `1..1` (côté `Colony`).

Cette colonie occupe un nid. Il y a donc une association entre `Colony` et `Nest` : une colonie occupe un seul nid, et un nid est occupé par une seule colonie, avec une cardinalité `1..1`.

La colonie peut subir des attaques, et sa survie est donc menacée. Pour modéliser cela, `Colony` est reliée à `Threat` par dépendance. Le mot `attacks` et sa flèche indiquent qu'une colonie peut être attaquée par des menaces potentielles.

La classe `Food` est reliée a `Ant` par dépendance. Les fourmis ramassent de la nourriture et la ramene au nid.

Enfin, la classe `Pheromone` est associée à `Ant` par dépendance. En effet, les fourmis dépendent des phéromones qu'elles détectent et suivent pour trouver de la nourriture ou défendre le nid.