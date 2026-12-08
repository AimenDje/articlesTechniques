# Titre de l’Article : Notions de base - React Native.

![Figure 1](images/article2-figure-1.png)

Spécialisé dans le développement d'applications mobiles pour Android et iOS, React Native est basé sur un concept appelé "JSX" (JavaScript XML), qui permet de décrire l'apparence des composants de l'interface utilisateur. En React Native, le composant (ou "component" en anglais) est un concept fondamental pour la création de l'interface utilisateur. Il est indépendant et réutilisable. Il existe deux types de composants : les composants de base et les composants personnalisables.

## Les vues (View)

Les vues sont des composants fondamentaux utilisés pour structurer l'interface utilisateur d'une application mobile. Elles représentent des éléments de base capables de contenir d'autres vues ou composants. Comme mentionné sur le site de React Native (lien) : « un petit élément rectangulaire sur l'écran qui peut être utilisé pour afficher du texte, des images ou répondre aux entrées de l'utilisateur », la vue constitue une partie incontournable de l'écran dans le développement d'applications mobiles. L'image suivante explique très bien ce processus :

![Une image contenant texte, capture d’écran, nombre, Police Description générée automatiquement](images/article2-figure-2.png)

## Les composants de base

Les composants de base sont des éléments pré-construits fournis par le framework lui-même. Ces composants simplifient la création d'interfaces utilisateur en offrant des fonctionnalités prêtes à l'emploi, permettant aux développeurs de se concentrer sur la logique métier de leur application. Les composants de base les plus courants incluent View, Text, Image, TextInput, Button, et ScrollView. Le tableau suivant illustre différents composants ainsi que leur équivalent sur Android, iOS et le Web :

![Une image contenant texte, capture d’écran, Police, nombre Description générée automatiquement](images/article2-figure-3.png)

## Les composants personnalisés

React Native est réputé pour sa capacité à concevoir des composants personnalisés. Ces derniers offrent aux développeurs la possibilité de créer des interfaces utilisateur remarquablement complexes pour leurs applications mobiles. Voici quelques étapes permettant de générer un composant personnalisé.

Tout d'abord, la première étape consiste à créer une classe en la nommant MyCustomComponent qui hérite de React.Component. Dans cette classe, il faut implémenter une méthode appelée render() qui se charge de renvoyer un élément React représentant le composant en question. De plus, il est possible de gérer l'état du composant en utilisant la méthode useState().

```jsx
import React, { useState } from 'react';

class MyCustomComponent extends React.Component {
  const [name, setName] = useState("John Doe");

  render() {
    return (
      <View>
        <Text>Name: {name}</Text>
        <Button onPress={() => setName('Jane Doe')} title="Change Name" />
      </View>
    )
  }
}
```

Ensuite, après avoir initialisé le composant personnalisé, on peut l'importer dans notre application React Native. Ce framework permet de passer des propriétés (ou "props") aux composants personnalisés. Pour cette réalisation, la balise \<MyCustomComponent uneValeur="uneValeur" /\> s'en sort très bien. Elle favorise la personnalisation du comportement du composant en lui transmettant des valeurs spécifiques.

```jsx
import React from 'react';
import { View } from 'react-native';

import MyCustomComponent from './MyCustomComponent';

export default class App extends React.Component {
  render() {
    return (
      <View style={styles.container}>
        <MyCustomComponent name="John Doe" age={25} />
      </View>
    );
  }
}
```

## Interface utilisateur

Pour créer des interfaces utilisateur attrayantes et modernes, React Native met en place l'API StyleSheet, qui facilite la personnalisation des applications pour les développeurs. Elle leur permet de personnaliser les composants en modifiant des éléments tels que la couleur du texte, de l'arrière-plan, la largeur, la hauteur, la taille de la police, etc. De manière similaire au développement web, les développeurs disposent du Flexbox pour optimiser la disposition des composants.

En ce qui concerne les images, ce framework met à disposition une API permettant de substituer les paramètres par défaut de mise en cache des images de React Native. Il est nécessaire d'appeler cette API directement depuis le code de votre AppDelegate natif, idéalement dans la méthode didFinishLaunchingWithOptions.

## Références

1\) <https://reactnative.dev/docs/intro-react-native-components>

2\) <https://devbrite.io/react-native-custom-components>

3\) <https://reactnative.dev/docs/style>

4\) <https://azzarroukanis.medium.com/les-composants-en-react-native-c633817d70f3>
