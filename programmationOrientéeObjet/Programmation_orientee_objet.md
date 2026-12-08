![Illustration : programmation orientée objet](illustration-poo.jpg)

# La programmation orientée objet

## Introduction

Dans le monde du développement logiciel, il est essentiel d'explorer plusieurs paradigmes de programmation afin de répondre aux besoins croissants de complexité et de performance des systèmes informatiques. Parmi ces paradigmes, la programmation orientée objet (POO) s'impose comme une solution incontournable.

Omniprésente dans divers domaines, des systèmes d'exploitation aux applications web, en passant par les systèmes embarqués et les réseaux de neurones artificiels, cette approche permet aux développeurs de créer des programmes modulaires, réutilisables et faciles à maintenir.

Contrairement à d'autres paradigmes comme la programmation procédurale ou fonctionnelle, la POO offre une structure qui reflète souvent plus naturellement les problèmes du monde réel. Des langages comme Java, C++, Python ou C# ont popularisé la POO, la rendant essentielle dans de nombreux projets de développement.

Dans les lignes qui suivent, nous allons décrire ce paradigme, expliquer ses principaux concepts tels que les classes et objets, les attributs, les mutateurs et les accesseurs, les méthodes, ainsi que l'héritage, le polymorphisme, l'encapsulation et l'abstraction, et illustrer le tout avec quelques exemples en Java.

## Les Concepts fondamentaux de la POO

### Les objets et les attributs

En Java, un objet est une entité qui incarne une instance d'une classe, regroupant des attributs (représentant les données) et des méthodes (définissant les comportements), qui ensemble décrivent son état et les actions qu'il peut accomplir. Les attributs d'un objet se matérialisent sous la forme de variables, servant à stocker ses données internes.

Par exemple, si l'on considère une voiture comme notre objet, ses attributs pourraient inclure la couleur, la marque, le modèle, l'année, entre autres. Ces attributs permettent de caractériser l'objet, tandis que ses méthodes définissent ce qu'il est capable de faire.

```java
public class Voiture {
    // Attributs de l'objet
    private String marque;
    private String modèle;
    private String couleur;
    private int année;

    // Constructeur
    public Voiture(String marque, String modèle, String couleur, int année) {
        this.marque = marque;
        this.modèle = modèle;
        this.couleur = couleur;
        this.année = année;
    }

    // Méthodes
    public void démarrer() {
        System.out.println("La voiture démarre !");
    }

    // Méthodes
    public void arrêter() {
        System.out.println("La voiture s'arrête !");
    }
}
```

### Les classes

Une classe est une structure fondamentale en programmation orientée objet qui définit les propriétés et les comportements associés à un objet. Plus précisément, il s'agit d'un modèle ou d'un schéma qui encapsule les données (appelées attributs) et les méthodes qui agissent sur ces données.

Par exemple, dans l'exemple précédent, notre classe serait `Voiture`, et elle comprendrait des attributs tels que la marque, le modèle, l'année et la couleur. En plus de ces attributs, la classe dispose d'un constructeur, permettant d'instancier des objets, ainsi que de méthodes pour manipuler ces données. De plus, elle pourrait inclure une méthode `toString()` redéfinie, qui nous permettrait de personnaliser l'affichage de notre objet en fournissant une représentation plus lisible et adaptée des informations qu'il contient.

### Les constructeurs

En Java, un constructeur est une méthode spéciale qui est automatiquement appelée lors de la création d'un objet. Son rôle principal est d'initialiser les attributs de l'objet avec des valeurs appropriées, qu'elles soient par défaut ou spécifiées lors de l'instanciation. Le constructeur permet d'établir l'état initial de l'objet et d'exécuter les opérations d'initialisation nécessaires afin qu'il soit prêt à être utilisé.

Le constructeur se distingue par plusieurs caractéristiques : son nom doit être identique à celui de la classe, il ne retourne aucune valeur (pas même `void`), et il peut accepter des arguments qui servent à personnaliser l'initialisation des attributs de l'objet lors de sa création. Cela offre une flexibilité permettant de créer des objets avec des configurations variées en fonction des besoins.

Il est également important de noter qu'une classe peut avoir plusieurs constructeurs, ce que l'on appelle la surcharge de constructeur. Cela inclut la possibilité d'avoir un constructeur sans argument, connu sous le nom de constructeur par défaut, qui initialise les attributs avec des valeurs par défaut définies dans la classe. En offrant cette fonctionnalité, le constructeur joue un rôle essentiel en garantissant que chaque objet est correctement configuré dès sa création, facilitant ainsi son utilisation dans le programme et contribuant à une meilleure organisation du code.

```java
public class Voiture {
    // Attributs de l'objet
    private String marque;
    private String modèle;
    private String couleur;
    private int année;

    // Constructeur
    public Voiture() {
        this.marque = "Audi";
        this.modèle = "RS6";
        this.couleur = "Jaune";
        this.année = 2024;
    }
}
```

### Les méthodes (fonctions)

En programmation orientée objet (POO), une méthode est une fonction associée à un objet ou à une classe. Elle permet de définir les actions spécifiques que l'objet peut effectuer et d'interagir directement avec ses attributs.

Prenons l'exemple de la classe `CompteBancaire`, qui possède les attributs suivants : `numeroDeCompte`, `titulaire`, `solde` et `typeDeCompte`. Cette classe pourrait inclure des méthodes telles que `retirer(double montant)` et `deposer(double montant)` pour permettre des opérations bancaires courantes, comme retirer ou déposer de l'argent.

```java
// méthode permettant de déposer un certain montant dans le compte
public boolean deposer(double montant) {
    if (montant > 0) {
        solde += montant;
        return true;
    }
    return false;
}

// méthode permettant de retirer un certain montant du compte
public boolean retirer(double montant) {
    if (montant <= 0 || montant > solde) {
        return false;
    }
    solde -= montant;
    return true;
}
```

### Les accesseurs et les mutateurs

D'une part, les accesseurs, communément appelés *getters* en anglais, sont des méthodes permettant d'accéder aux attributs d'une classe, comme leur nom l'indique. Il est à noter que, selon les bonnes pratiques, ces méthodes suivent une convention de nommage qui consiste à utiliser le préfixe « get » suivi du nom de l'attribut avec une majuscule initiale.

Par exemple, pour un attribut tel que `solde`, l'accesseur correspondant serait nommé `getSolde()` et retournerait une valeur de type `double`.

D'autre part, les mutateurs, appelés *setters* en anglais, sont des méthodes utilisées pour modifier la valeur des attributs d'une classe. Selon les bonnes pratiques en programmation orientée objet, ces méthodes suivent une convention similaire à celle des accesseurs, consistant à utiliser le préfixe « set » suivi du nom de l'attribut avec une majuscule initiale.

Par exemple, pour un attribut `solde`, le mutateur correspondant serait nommé `setSolde(double nouveauSolde)`. Cette méthode permet de définir une nouvelle valeur pour l'attribut, tout en offrant un contrôle supplémentaire, tel que la validation du nouveau solde avant de l'attribuer.

```java
public double getSolde() {
    return solde;
}

public void setSolde(double solde) {
    this.solde = solde;
}
```

Ces méthodes peuvent être écrites manuellement, mais, tout comme les constructeurs et la méthode `toString()`, elles peuvent également être générées automatiquement. Pour ce faire, il suffit de suivre les étapes suivantes : un clic droit dans la classe, puis sélectionner **Generate... > Getter and Setter**. Ensuite, on choisit les attributs souhaités et on valide en cliquant sur **OK**.

### Encapsulation

L'encapsulation est un concept fondamental de la programmation orientée objet en Java, garantissant la sécurité et l'intégrité des données. Elle joue un rôle crucial dans la protection des attributs d'une classe, en préservant leur confidentialité et en évitant les manipulations indésirables. En d'autres termes, l'encapsulation consiste à regrouper les attributs et les méthodes qui les manipulent au sein d'une même classe, tout en contrôlant l'accès à ces données depuis l'extérieur.

Pour mettre en œuvre ce principe, il suffit d'indiquer le modificateur d'accès `private` devant la déclaration des attributs. Cela limite leur visibilité uniquement à la classe elle-même, empêchant ainsi toute tentative d'accès direct depuis l'extérieur. Les accesseurs (*getters*) et mutateurs (*setters*) permettent alors de gérer l'accès à ces attributs de manière sécurisée, en offrant un moyen contrôlé d'obtenir et de modifier leur valeur.

Cette approche favorise une architecture plus robuste et maintenable, réduisant les risques d'erreurs et de comportements inattendus dans le programme. En tant que développeur, nous avons la responsabilité d'appliquer des règles de validation au sein des mutateurs, garantissant ainsi que les attributs ne prennent que des valeurs conformes aux exigences définies.

### Agrégation/Composition

L'agrégation, également appelée composition, est un autre concept clé de la programmation orientée objet en Java qui illustre une relation entre deux classes. Cette relation permet à une classe, souvent qualifiée de classe conteneur, de contenir une référence à une ou plusieurs instances d'une autre classe, appelée classe contenue. Contrairement à une relation de dépendance forte, comme celle observée dans une composition stricte, l'agrégation établit une association plus souple, où l'objet contenu peut exister indépendamment de l'objet conteneur.

Dans le cadre de l'agrégation, un objet contenu peut être partagé entre plusieurs objets conteneurs, ce qui favorise la réutilisabilité du code et la modularité. Par exemple, dans un système de gestion d'une bibliothèque, une classe `Livre` peut être agrégée dans plusieurs instances d'une classe `Bibliothèque`, permettant ainsi à un même livre d'appartenir à plusieurs bibliothèques sans duplication des données.

Il est essentiel de distinguer l'agrégation de la composition, qui impose une relation plus forte et où la durée de vie de l'objet contenu est étroitement liée à celle de l'objet conteneur. En effet, dans une composition, la destruction de l'objet conteneur entraîne automatiquement celle de ses objets contenus.

Pour mieux illustrer ce principe, prenons l'exemple d'une classe `Etudiant` ayant comme attributs `nom`, `prenom`, `codePermanent` et `adresse`. Cette dernière pourrait avoir une relation avec la classe `Adresse`, qui représente l'adresse de l'étudiant. La classe `Adresse` peut inclure des attributs tels que `numero`, `rue`, `codePostal`, `ville`, entre autres.

```java
// classe Adresse
public class Adresse {
    private String numero;
    private String rue;
    private String codePostal;
    private String ville;

    /*
     * Constructeur, accesseurs et mutateur, etc.
     */
}

// classe Etudiant
public class Etudiant {
    private String nom;
    private String prenom;
    private String codePermament;
    private String courriel;
    private Adresse adresse; // relation avec la classe Adresse
}
```

### Héritage

L'héritage constitue l'un des fondements essentiels de la programmation orientée objet (POO). Il permet à une classe dérivée — appelée classe fille — d'hériter des attributs et des méthodes d'une classe existante — dite classe mère — favorisant ainsi la réutilisation du code et une organisation hiérarchique plus structurée.

En Java, cette relation d'héritage s'établit au moyen du mot-clé `extends`. Toutefois, à la différence du C++, Java repose sur un modèle d'héritage simple, où une classe fille ne peut hériter que d'une seule classe mère. Par exemple, si l'on définit une classe `Animal` comme classe de base, une classe `Chien` pourrait en hériter, tout en ajoutant ses propres comportements spécifiques, tels que la méthode `aboyer()`.

La classe fille a également la capacité de redéfinir une méthode héritée afin d'en modifier le comportement. Cette opération, connue sous le nom de *surcharge* (*override*), se signale grâce à l'annotation `@Override`, garantissant ainsi la cohérence et la lisibilité du code. De plus, le mot-clé `super` permet d'accéder aux membres de la classe mère — qu'il s'agisse de méthodes ou d'attributs — et d'invoquer explicitement son constructeur via `super()`, car les constructeurs ne sont pas transmis par l'héritage.

L'exemple ci-dessous illustre bien ce concept.

```java
public class Animal { // classe mère
    private String nom;

    public Animal(String nom) {
        this.nom = nom;
    }

    public void parler() {
        System.out.println("L'animal fait un bruit.");
    }

    public void manger() {
        System.out.println("L'animal mange.");
    }
}
```

```java
public class Chien extends Animal {
    private String race;

    // Constructeur
    public Chien(String nom, String race) {
        super(nom); // Appelle le constructeur de la classe mère
        this.race = race;
    }

    // Redéfinition de la méthode parler (override)
    @Override
    public void parler() {
        System.out.println("Le chien aboie : Woof Woof !");
    }

    // Méthode propre à la classe Chien
    public void courir() {
        System.out.println("Le chien court !");
    }
}
```

Bien que l'héritage soit un puissant levier de réutilisabilité et de modélisation, il doit être manié avec prudence. Un usage excessif ou inadapté peut conduire à une hiérarchie trop rigide et à une complexité difficile à maintenir, rendant le code moins flexible face aux évolutions futures.

### Polymorphisme

Le **polymorphisme** est un concept fondamental de la programmation orientée objet (POO) qui permet à une même interface — ou méthode — de se comporter différemment selon l'objet qui l'utilise. En Java, on distingue principalement deux types de polymorphisme : **le polymorphisme à compilation** (surcharge de méthode, *method overloading*) et **le polymorphisme à exécution** (redéfinition de méthode, *method overriding*).

Le polymorphisme à compilation permet de définir plusieurs méthodes portant le même nom mais avec des paramètres différents (types ou nombre). Java sélectionne automatiquement la version appropriée en fonction des arguments fournis.

Le polymorphisme à exécution, quant à lui, repose sur l'héritage et la redéfinition de méthodes. Il permet d'appeler une méthode via une référence de la classe mère, tout en exécutant la version spécifique à la sous-classe. Ce mécanisme est rendu possible grâce au **liage dynamique** (ou **liaison tardive**), où la méthode réelle appelée est déterminée au moment de l'exécution.

Par exemple, une classe `Animal` pourrait avoir une méthode `parler()`, redéfinie différemment dans des sous-classes comme `Chien` (qui aboie) ou `Chat` (qui miaule). Si on crée une liste d'`Animal` contenant à la fois des chiens et des chats, on pourra appeler `parler()` sur chaque élément, et chacun adoptera son comportement propre — sans avoir à tester le type de l'animal.

### Abstraction

L'abstraction en programmation orientée objet permet de cacher les détails d'implémentation pour ne montrer que les fonctionnalités essentielles. En Java, elle se réalise avec des classes abstraites et des interfaces. Une classe abstraite, définie avec le mot-clé `abstract`, ne peut pas être instanciée directement et sert de modèle aux sous-classes. Elle peut contenir des méthodes abstraites (sans implémentation, à redéfinir dans les sous-classes) et des méthodes concrètes (avec implémentation). Ce mécanisme favorise la réutilisation du code tout en imposant une structure claire aux classes dérivées.

Exemple :

```java
abstract class Animal {
    // Méthode abstraite (pas de corps)
    public abstract void emettreSon();

    // Méthode concrète
    public void dormir() {
        System.out.println("Zzz");
    }
}
```

```java
Animal monAnimal = new Animal(); // ❌ Erreur ! (une classe abstraite ne peut pas être instanciée)
```

```java
class Chien extends Animal {
    // Implémentation de la méthode abstraite
    public void emettreSon() {
        System.out.println("Le chien aboie");
    }
}
```

### Interface

Une interface en Java est une structure qui définit un contrat de méthodes qu'une classe doit implémenter. Contrairement aux classes abstraites, une interface ne peut contenir que des méthodes abstraites (sans implémentation), des méthodes par défaut (avec implémentation depuis Java 8), des méthodes statiques, et des constantes (variables `public static final`). Les interfaces permettent de spécifier ce qu'une classe doit faire sans imposer comment elle le fait, favorisant ainsi l'abstraction et la flexibilité. Contrairement à l'héritage simple en Java, une classe peut implémenter plusieurs interfaces.

Une interface se déclare avec le mot-clé `interface`. Une classe l'implémente via le mot-clé `implements` et doit fournir une implémentation concrète de toutes ses méthodes abstraites.

#### Interface VS classe abstraite

| Interface | Classe abstraite |
| --- | --- |
| Pas de constructeurs. | Peut avoir un constructeur. |
| Variables `public static final` uniquement. | Variables diverses (`public`, `private`, etc.). |
| Implémentation multiple. | Héritage simple uniquement. |
| Définit un contrat pur (sans état). | Partage du code entre classes liées. |

```java
public interface Domesticable {
    void caresser(); // Méthode abstraite (implicite public abstract)

    // Méthode par défaut (Java 8+)
    default void identifier() {
        System.out.println("Je suis un animal domestique !");
    }

    // Méthode statique (Java 8+)
    static void info() {
        System.out.println("Interface pour les animaux domestiques");
    }
}
```

```java
public interface Nageur {
    void nager();
}
```

```java
public class Poisson extends Animal implements Nageur, Domesticable {
    @Override
    public void nager() {
        System.out.println("Le poisson glisse dans l'eau !");
    }

    @Override
    public void caresser() {
        System.out.println("Le poisson esquive la main !");
    }
}
```

## Conclusion

La programmation orientée objet repose sur des concepts solides qui imitent la façon dont nous percevons le monde réel. Les classes et objets permettent de modéliser des entités, tandis que l'héritage facilite la réutilisation du code. Le polymorphisme introduit une flexibilité en autorisant différents comportements pour une même méthode, et l'encapsulation garantit la sécurité des données. Enfin, l'abstraction épure la conception en cachant les détails non essentiels, rendant le code plus lisible et évolutif. En combinant ces concepts, la POO en Java permet de concevoir des systèmes robustes, modulaires et faciles à maintenir. Cependant, il est crucial de bien équilibrer l'utilisation de chaque concept pour éviter une complexité excessive et conserver un code clair et performant.

## Références

1. « Programmation orientée objet », MDN Web Docs, <https://developer.mozilla.org/fr/docs/Learn/JavaScript/Objects/Object-oriented_programming>, (page consultée le 05 septembre 2024).
2. « Programmation orientée objet : qu'est-ce que c'est ? », FUTURA, <https://www.futura-sciences.com/tech/definitions/informatique-programmation-orientee-objet-19301/>, (page consultée le 05 septembre 2024).
3. Ibrahim Cisse, « Qu'est-ce que la Programmation Orientée Objet ? », Ibraci Links, <https://ibracilinks.com/blog/quest-ce-que-la-programmation-oriente-objet>, (page consultée le 05 septembre 2024).
4. Thiso Thach, « Programmation Orientée Objet (POO) : qu'est-ce que c'est ? », HubSpot, <https://blog.hubspot.fr/website/programmation-orientee-objet>, 2023, (page consultée le 05 septembre 2024).
5. « Programmation orientée objet », Wikipédia, <https://fr.wikipedia.org/wiki/Programmation_orient%C3%A9e_objet>, 2024, (page consultée le 05 septembre 2024).
6. « Qu'est-ce que la POO », DOCSTRING, <https://www.docstring.fr/glossaire/poo/>, (page consultée le 20 septembre 2024).
7. Pavlo Plynko, « Accesseurs et mutateurs en Java », CODEGYM, <https://codegym.cc/fr/groups/posts/fr.755.accesseurs-et-mutateurs-en-java>, 2023, (page consultée le 10 octobre 2024).
8. « Java Encapsulation », W3Schools, <https://www.w3schools.com/java/java_encapsulation.asp>, (page consultée le 10 octobre 2024).
9. « Aggregation in Java », Free Learning Platform For Better Future, <https://www.javatpoint.com/aggregation-in-java>, (page consultée le 10 octobre 2024).
10. « Programmation Java/Héritage », Wikilivres, <https://fr.wikibooks.org/wiki/Programmation_Java/H%C3%A9ritage>, (page consultée le 5 mars 2025).
11. « Abstraction Java », W3Schools, <https://www.w3schools.com/java/java_abstract.asp>, (page consultée le 5 mars 2025).
12. « Interface », Gayerie.dev, <https://gayerie.dev/docs/java/langage_java/interface.html>, (page consultée le 5 mars 2025).
13. Image : <https://fr.freepik.com/vecteurs-premium/illustration-programmation-orientee%20objet-isometrique_9827297.htm>
