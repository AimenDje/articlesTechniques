# Les patrons de conception

![Couverture de l'article sur les patrons de
conception](images/couverture-patrons-de-conception.webp)

## Introduction

Lorsqu'on développe un logiciel, faire fonctionner le programme n'est généralement que la première étape. Au début d'un projet, l'architecture
peut sembler relativement simple, avec quelques classes, quelques fonctionnalités et un nombre limité de dépendances. Cependant, à mesure
que l'application évolue, de nouvelles fonctionnalités sont ajoutées, les classes deviennent plus nombreuses et les relations entre les
différents composants se complexifient. Une modification qui semblait simple au départ peut alors nécessiter des changements dans plusieurs
parties du programme et parfois même provoquer de nouveaux problèmes.

Les développeurs sont ainsi régulièrement confrontés à des problèmes de conception qui, malgré des contextes différents, présentent souvent des
caractéristiques similaires. Comment créer des objets sans rendre le reste de l'application dépendant de leurs classes concrètes ? Comment
ajouter un nouveau comportement sans devoir modifier continuellement du code existant ? Comment faire communiquer plusieurs objets tout en
évitant de créer un réseau complexe de dépendances ? Ou encore, comment faire fonctionner ensemble deux composants dont les interfaces sont incompatibles ?

Ces problèmes ne sont pas nouveaux. Au fil du temps, la communauté du développement logiciel a identifié des solutions générales permettant de
répondre à de nombreux problèmes de conception récurrents. Ces solutions ont été regroupées et formalisées sous la forme de patrons de conception, également appelés Design Patterns.

Un patron de conception peut être défini comme une solution générale et réutilisable à un problème courant de conception logicielle. Il est
important de comprendre qu'un patron n'est pas un morceau de code que l'on peut simplement copier et coller dans n'importe quel projet. Il
représente plutôt une manière d'organiser les classes, les objets et leurs interactions afin de répondre à un problème particulier. Le patron
décrit donc principalement une idée de conception, que le développeur peut ensuite adapter à son propre contexte et à son langage de programmation.

Prenons par exemple une application qui doit envoyer des notifications à ses utilisateurs. Elle pourrait initialement prendre en charge trois
moyens de communication : le courriel, le SMS et les notifications mobiles. Une approche simple serait de placer toute cette logique dans
une seule classe et d'utiliser plusieurs conditions pour déterminer le type de notification à envoyer. Cette solution peut fonctionner pour une
petite application, mais elle devient rapidement difficile à maintenir lorsque de nouveaux moyens de communication doivent être ajoutés. Si
l'application doit également prendre en charge Slack, WhatsApp ou un autre service, la même classe devra être modifiée à chaque ajout. Une
meilleure conception permettrait de séparer les différents comportements afin de rendre le système plus facile à faire évoluer. C'est précisément
dans ce type de situation que les patrons de conception peuvent être utiles.

Les patrons de conception peuvent également contribuer à réduire le couplage entre les composants d'une application. Un système fortement
couplé possède de nombreuses dépendances directes entre ses classes, ce qui peut rendre les modifications difficiles et risquées. Une conception
mieux structurée peut au contraire permettre de modifier, remplacer ou étendre certaines parties du logiciel avec un impact limité sur les
autres composants. Les patrons peuvent donc contribuer à améliorer la maintenabilité, la flexibilité et la réutilisabilité d'un logiciel.

Il faut toutefois éviter de considérer les patrons de conception comme des recettes qu'il faudrait appliquer systématiquement. Utiliser un
patron simplement parce qu'il est connu peut parfois rendre une application inutilement complexe. Le développeur doit d'abord comprendre
le problème rencontré, puis déterminer si l'utilisation d'un patron apporte réellement une amélioration. C'est dans cet esprit de rigueur et
de recul critique que les patrons de conception ont été formalisés et rendus accessibles à l'ensemble de la communauté du développement logiciel.

L'une des références les plus importantes dans le domaine des patrons de conception est le livre *Design Patterns: Elements of Reusable
Object-Oriented Software*, publié en 1994 par Erich Gamma, Richard Helm, Ralph Johnson et John Vlissides. Ces quatre auteurs sont souvent
désignés sous le nom de Gang of Four, ou simplement GoF. Leur ouvrage présente 23 patrons de conception destinés principalement à la programmation orientée objet.

Ces 23 patrons sont répartis en trois grandes catégories : les patrons créationnels, les patrons structurels et les patrons comportementaux. Les patrons créationnels s'intéressent principalement à la manière dont les objets sont créés. Ils comprennent Singleton, Factory Method,
Abstract Factory, Builder et Prototype. Les patrons structurels concernent la manière dont les classes et les objets peuvent être
assemblés afin de former des structures plus flexibles. Cette catégorie comprend Adapter, Bridge, Composite, Decorator, Facade, Flyweight et
Proxy. Enfin, les patrons comportementaux se concentrent sur la communication entre les objets ainsi que sur la répartition des
responsabilités. On y retrouve Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method et Visitor.

Il est également important de distinguer un patron de conception d'un framework ou d'une bibliothèque. Un framework fournit une structure et
des fonctionnalités concrètes permettant de développer une application, tandis qu'un patron décrit une manière générale de résoudre un problème
de conception. Il ne fournit donc pas de code prêt à l'emploi et peut être implémenté de différentes façons selon le contexte et le langage utilisé.

Dans cet article, nous allons parcourir les 23 patrons de conception du GoF afin de comprendre les problèmes auxquels ils répondent, leur
principe de fonctionnement et les situations dans lesquelles ils peuvent être utilisés. Pour chacun d'entre eux, nous présenterons un exemple
concret ainsi qu'une implémentation simplifiée en Java, tout en abordantleurs principaux avantages et limites.

## Les patrons créationnels
### Patron singleton

## Patron Singleton (Singleton)

Dans le développement logiciel, certaines classes nécessitent qu'une seule instance soit créée et partagée par les différents composants d'une application. C'est notamment le cas d'un gestionnaire de configuration, d'un système de journalisation (*Logger*) ou encore d'un gestionnaire de ressources partagées. Dans ces situations, permettre la création de plusieurs instances pourrait entraîner des incohérences, une duplication inutile des ressources ou des difficultés à centraliser certaines opérations.

Prenons l'exemple d'une application qui possède plusieurs composants, notamment un système d'authentification, un service de paiement et un gestionnaire de commandes. Chacun de ces composants doit pouvoir enregistrer les événements importants dans un journal d'activité. Une première approche consisterait à créer une nouvelle instance de la classe `Logger` dans chacun de ces composants. Cependant, cette solution pourrait rapidement devenir problématique si chaque instance possède son propre état ou tente de gérer indépendamment l'accès au même fichier.

Il serait donc préférable que tous les composants puissent utiliser un seul et même objet pour effectuer leurs opérations de journalisation. Une variable globale pourrait sembler répondre à ce besoin, mais elle ne garantirait pas à elle seule qu'aucune autre instance ne puisse être créée directement à partir de la classe.

Le problème consiste donc à contrôler la création des instances d'une classe tout en fournissant un point d'accès commun permettant aux différents composants de récupérer et d'utiliser la même instance.

Le patron Singleton est un patron de conception créationnel dont l'objectif est de garantir qu'une classe ne possède qu'une seule instance, tout en fournissant un point d'accès global à celle-ci.

Contrairement à une classe traditionnelle, dont le constructeur permet généralement de créer autant d'objets que nécessaire, une classe implémentant le patron Singleton contrôle elle-même son processus d'instanciation. Pour y parvenir, elle repose principalement sur trois éléments :

1. **Un constructeur privé :** empêche les autres classes de créer directement des instances à l'aide du mot-clé `new`.
2. **Une référence statique privée :** permet à la classe de conserver une référence vers son unique instance.
3. **Une méthode statique publique :** permet aux autres composants d'obtenir cette instance, en la créant si elle n'existe pas encore.

Cette approche permet notamment d'utiliser une initialisation paresseuse (*Lazy Initialization*), c'est-à-dire que l'objet est créé uniquement lorsqu'il est demandé pour la première fois.

### Exemple concret : un journal d'événements

Reprenons notre application composée de plusieurs services. Le système d'authentification, le service de paiement et le gestionnaire de commandes doivent tous pouvoir enregistrer des événements dans un même journal.

Plutôt que de créer une instance distincte de `Logger` dans chaque composant, nous allons utiliser le patron Singleton afin de centraliser cette responsabilité. Ainsi, peu importe le composant qui souhaite enregistrer un événement, il utilisera toujours la même instance de la classe.

**Implémentation en Java :**

```java
public class Logger {

    private static volatile Logger instance;

    private Logger() {
    }

    public static Logger getInstance() {

        if (instance == null) {
            synchronized (Logger.class) {

                if (instance == null) {
                    instance = new Logger();
                }
            }
        }

        return instance;
    }

    public void log(String message) {
        System.out.println("[LOG] " + message);
    }
}
```

Dans cette implémentation, le constructeur de la classe `Logger` est privé, ce qui empêche la création directe d'instances depuis l'extérieur de la classe. La variable statique `instance` conserve une référence vers l'objet unique.

La méthode `getInstance()` vérifie d'abord si une instance existe déjà. Si ce n'est pas le cas, elle procède à sa création. Les appels suivants retournent directement la référence existante.

On remarque également l'utilisation des mots-clés `synchronized` et `volatile`. Ils permettent de rendre cette implémentation adaptée à un environnement multithread. Le mécanisme utilisé est appelé *Double-Checked Locking*. La vérification est effectuée deux fois afin d'éviter de verrouiller inutilement la méthode à chaque appel, tout en garantissant que deux threads ne créent pas simultanément plusieurs instances.

**Utilisation :**

Le diagramme suivant illustre la structure du patron Singleton à travers sa modélisation UML, ainsi que son utilisation par plusieurs composants d'une application. Il permet de visualiser comment différents objets peuvent accéder à une même instance de la classe `Logger`.

![Diagramme UML illustrant le patron Singleton et son utilisation par plusieurs composants](images/patron-singleton-uml.webp)

*Figure 1 — Modélisation UML et utilisation du patron Singleton.*

```java
public class Main {

    public static void main(String[] args) {

        Logger logger1 = Logger.getInstance();
        Logger logger2 = Logger.getInstance();

        logger1.log("Envoi d'un courriel");
        logger2.log("Envoi d'un SMS");

        System.out.println(logger1 == logger2);
    }
}

### Avantages

Le patron Singleton présente plusieurs avantages :

- **Instance unique :** garantit qu'une seule instance de la classe est utilisée par les différents composants de l'application.
- **Accès centralisé :** fournit un point d'accès commun permettant de récupérer l'instance sans devoir la transmettre explicitement entre les différents composants.
- **Gestion des ressources :** peut éviter la création répétée d'objets coûteux lorsque leur partage est réellement nécessaire.
- **Contrôle de l'instanciation :** permet à la classe de gérer elle-même son cycle de création.

### Limites

Malgré ses avantages, le patron Singleton présente également certaines limites qu'il est important de considérer :

- **Couplage global :** le fait de pouvoir accéder directement à l'instance depuis différentes parties du programme peut créer des dépendances difficiles à identifier et à gérer.
- **Tests unitaires plus complexes :** il peut être difficile de remplacer l'instance par un objet simulé (*Mock*) lors des tests. De plus, un état conservé entre plusieurs tests peut entraîner des résultats inattendus.
- **Concurrence entre les threads :** une implémentation incorrecte peut permettre la création de plusieurs instances lorsque plusieurs threads tentent d'accéder simultanément à l'objet.
- **Responsabilités supplémentaires :** la classe doit gérer à la fois ses propres fonctionnalités et le contrôle de son instanciation.

Dans les applications modernes, il est également fréquent de rencontrer des mécanismes d'injection de dépendances qui permettent de gérer le cycle de vie des objets à l'extérieur des classes elles-mêmes. Par exemple, le framework Spring permet de définir des composants dont la portée (*scope*) est Singleton par défaut. Cette approche permet de bénéficier d'une instance partagée sans nécessairement imposer à la classe de contrôler elle-même sa création.



## Les patrons structurels
## Les patrons comportementaux

### Patron itérateur

### Patron Observateur

### Patron Stratégie

### Patron Composite


## Références

1. « Singleton en Java », Refactoring Guru, <[https://developer.mozilla.org/fr/docs/Learn/JavaScript/Objects/Object-oriented_programming](https://refactoring.guru/fr/design-patterns/singleton/java/example)>, (page consultée le 10 décembre 2026).

