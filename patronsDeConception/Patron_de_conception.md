# Les patrons de conception

![Couverture de l'article sur les patrons de
conception](images/couverture-patrons-de-conception.webp)

## Introduction

Lorsqu'on développe un logiciel, faire fonctionner le programme n'est
généralement que la première étape. Au début d'un projet, l'architecture
peut sembler relativement simple, avec quelques classes, quelques
fonctionnalités et un nombre limité de dépendances. Cependant, à mesure
que l'application évolue, de nouvelles fonctionnalités sont ajoutées,
les classes deviennent plus nombreuses et les relations entre les
différents composants se complexifient. Une modification qui semblait
simple au départ peut alors nécessiter des changements dans plusieurs
parties du programme et parfois même provoquer de nouveaux problèmes.

Les développeurs sont ainsi régulièrement confrontés à des problèmes de
conception qui, malgré des contextes différents, présentent souvent des
caractéristiques similaires. Comment créer des objets sans rendre le
reste de l'application dépendant de leurs classes concrètes ? Comment
ajouter un nouveau comportement sans devoir modifier continuellement du
code existant ? Comment faire communiquer plusieurs objets tout en
évitant de créer un réseau complexe de dépendances ? Ou encore, comment
faire fonctionner ensemble deux composants dont les interfaces sont
incompatibles ?

Ces problèmes ne sont pas nouveaux. Au fil du temps, la communauté du
développement logiciel a identifié des solutions générales permettant de
répondre à de nombreux problèmes de conception récurrents. Ces solutions
ont été regroupées et formalisées sous la forme de patrons de
conception, également appelés Design Patterns.

Un patron de conception peut être défini comme une solution générale et
réutilisable à un problème courant de conception logicielle. Il est
important de comprendre qu'un patron n'est pas un morceau de code que
l'on peut simplement copier et coller dans n'importe quel projet. Il
représente plutôt une manière d'organiser les classes, les objets et
leurs interactions afin de répondre à un problème particulier. Le patron
décrit donc principalement une idée de conception, que le développeur
peut ensuite adapter à son propre contexte et à son langage de
programmation.

Prenons par exemple une application qui doit envoyer des notifications à
ses utilisateurs. Elle pourrait initialement prendre en charge trois
moyens de communication : le courriel, le SMS et les notifications
mobiles. Une approche simple serait de placer toute cette logique dans
une seule classe et d'utiliser plusieurs conditions pour déterminer le
type de notification à envoyer. Cette solution peut fonctionner pour une
petite application, mais elle devient rapidement difficile à maintenir
lorsque de nouveaux moyens de communication doivent être ajoutés. Si
l'application doit également prendre en charge Slack, WhatsApp ou un
autre service, la même classe devra être modifiée à chaque ajout. Une
meilleure conception permettrait de séparer les différents comportements
afin de rendre le système plus facile à faire évoluer. C'est précisément
dans ce type de situation que les patrons de conception peuvent être
utiles.

Les patrons de conception peuvent également contribuer à réduire le
couplage entre les composants d'une application. Un système fortement
couplé possède de nombreuses dépendances directes entre ses classes, ce
qui peut rendre les modifications difficiles et risquées. Une conception
mieux structurée peut au contraire permettre de modifier, remplacer ou
étendre certaines parties du logiciel avec un impact limité sur les
autres composants. Les patrons peuvent donc contribuer à améliorer la
maintenabilité, la flexibilité et la réutilisabilité d'un logiciel.

Il faut toutefois éviter de considérer les patrons de conception comme
des recettes qu'il faudrait appliquer systématiquement. Utiliser un
patron simplement parce qu'il est connu peut parfois rendre une
application inutilement complexe. Le développeur doit d'abord comprendre
le problème rencontré, puis déterminer si l'utilisation d'un patron
apporte réellement une amélioration. C'est dans cet esprit de rigueur et
de recul critique que les patrons de conception ont été formalisés et
rendus accessibles à l'ensemble de la communauté du développement
logiciel.

L'une des références les plus importantes dans le domaine des patrons de
conception est le livre *Design Patterns: Elements of Reusable
Object-Oriented Software*, publié en 1994 par Erich Gamma, Richard Helm,
Ralph Johnson et John Vlissides. Ces quatre auteurs sont souvent
désignés sous le nom de Gang of Four, ou simplement GoF. Leur ouvrage
présente 23 patrons de conception destinés principalement à la
programmation orientée objet.

Ces 23 patrons sont répartis en trois grandes catégories : les patrons
créationnels, les patrons structurels et les patrons comportementaux.
Les patrons créationnels s'intéressent principalement à la manière dont
les objets sont créés. Ils comprennent Singleton, Factory Method,
Abstract Factory, Builder et Prototype. Les patrons structurels
concernent la manière dont les classes et les objets peuvent être
assemblés afin de former des structures plus flexibles. Cette catégorie
comprend Adapter, Bridge, Composite, Decorator, Facade, Flyweight et
Proxy. Enfin, les patrons comportementaux se concentrent sur la
communication entre les objets ainsi que sur la répartition des
responsabilités. On y retrouve Chain of Responsibility, Command,
Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy,
Template Method et Visitor.

Il est également important de distinguer un patron de conception d'un
framework ou d'une bibliothèque. Un framework fournit une structure et
des fonctionnalités concrètes permettant de développer une application,
tandis qu'un patron décrit une manière générale de résoudre un problème
de conception. Il ne fournit donc pas de code prêt à l'emploi et peut
être implémenté de différentes façons selon le contexte et le langage
utilisé.

Dans cet article, nous allons parcourir les 23 patrons de conception du
GoF afin de comprendre les problèmes auxquels ils répondent, leur
principe de fonctionnement et les situations dans lesquelles ils peuvent
être utilisés. Pour chacun d'entre eux, nous présenterons un exemple
concret ainsi qu'une implémentation simplifiée en Java, tout en abordant
leurs principaux avantages et limites.

## Patron itérateur

## Patron Observateur

## Patron Stratégie

## Patron Composite
