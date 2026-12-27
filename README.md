<!-- Language switch -->
<p align="right">
  <a href="#-offline-chatbot---intelligent-assistant">English</a> | 
  <a href="#-chatbot-offline---assistant-intelligent">Français</a>
</p>

<div align="center">

<img src="robot.png" alt="Logo" width="140" />

# 🤖 Offline Chatbot - Intelligent Assistant

**A fully offline chatbot based on a rule engine, running entirely in the browser with no server and no online AI.**

<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />

</div>

## ✨ Features

- **Rule engine**: Works with a set of rules defined in a JSON file
- **Modern UI**: Interactive chat interface with clean chat bubbles
- **Animations**: Typing animation to simulate natural bot replies
- **Dynamic responses**: Randomized responses to avoid repetition
- **Local history**: Automatic conversation saving in the browser’s local storage
- **Conversation resume**: Continue the conversation where you left off

## 🚀 Getting Started

1. Clone or download the project
2. Open `index.html` in your web browser (Chrome, Firefox, Edge, etc.)
3. Start chatting with the chatbot!

> **Note**: The chatbot runs fully offline. No internet connection is required.

## 📁 Project Structure

```text
Chatbot/
├── index.html          # Main interface
├── styles.css          # CSS styles
├── chatbot.js          # Chatbot engine
├── rules.json          # Chatbot rules and intents
└── README.md           # Documentation
```

## 🎯 How does it work?

### Rule Engine

The chatbot uses a pattern-matching system to identify the user’s intent. Rules are defined in `rules.json` with:

- **Patterns**: Keywords or phrases that trigger an intent
- **Responses**: A list of possible responses (randomly selected)

### Rule Example

```json
{
  "greetings": {
    "patterns": [
      "bonjour",
      "salut",
      "hello"
    ],
    "responses": [
      "Bonjour ! Comment puis-je vous aider ?",
      "Salut ! Que puis-je faire pour vous ?"
    ]
  }
}
```

### Supported Intents

The chatbot recognizes multiple intents:

- **Greetings**: bonjour, salut, hello, etc.
- **Goodbyes**: au revoir, bye, à bientôt, etc.
- **Help**: aide, help, fonctionnalités, etc.
- **Time**: quelle heure, time, etc.
- **Weather**: météo, temps, weather, etc.
- **Thanks**: merci, thanks, etc.
- **Status**: comment allez-vous, ça va, etc.
- **Name**: quel est ton nom, qui es-tu, etc.

### Customization

You can easily add new intents by editing `rules.json`:

1. Open `rules.json`
2. Add a new entry with `patterns` and `responses`
3. Reload the page to apply changes

## 💾 History

Conversations are automatically saved in the browser’s local storage (`localStorage`). You can:

- **Clear**: Removes only the current display (button “Effacer”)
- **Reset**: Permanently removes the saved history (button “Réinitialiser”)

## 🎨 UI Highlights

- Modern and responsive design
- Clean chat bubbles
- Typing animation for bot replies
- Auto-scroll to new messages
- Mobile-friendly interface

## 🔧 Technologies Used

- **HTML5**: UI structure
- **CSS3**: Modern styling with animations
- **JavaScript (ES6+)**: Chatbot engine and logic
- **LocalStorage**: Local history storage

## 📝 License

This project is free to use for personal or educational projects.

## 🤝 Contributing

Feel free to improve the project by:

- Adding new intents in `rules.json`
- Improving the pattern-matching system
- Adding new features

---

# 🤖 Chatbot Offline - Assistant Intelligent

Un chatbot entièrement hors-ligne basé sur un moteur de règles, fonctionnant uniquement dans le navigateur sans serveur ni IA en ligne.

## ✨ Fonctionnalités

- **Moteur de règles** : Fonctionne grâce à un ensemble de règles définies dans un fichier JSON
- **Interface moderne** : Interface de conversation interactive avec bulles de chat élégantes
- **Animations** : Animation de frappe pour simuler une réponse naturelle du bot
- **Réponses dynamiques** : Système aléatoire pour éviter les réponses répétitives
- **Historique local** : Sauvegarde automatique de la conversation dans le stockage local du navigateur
- **Reprise de conversation** : Permet de reprendre la conversation là où vous vous êtes arrêté

## 🚀 Démarrage

1. Clonez ou téléchargez le projet
2. Ouvrez `index.html` dans votre navigateur web (Chrome, Firefox, Edge, etc.)
3. Commencez à discuter avec le chatbot !

> **Note** : Le chatbot fonctionne entièrement hors-ligne. Aucune connexion Internet n'est requise.

## 📁 Structure du projet

```text
Chatbot/
├── index.html          # Interface principale
├── styles.css          # Styles CSS
├── chatbot.js          # Moteur du chatbot
├── rules.json          # Règles et intentions du chatbot
└── README.md           # Documentation
```

## 🎯 Comment ça fonctionne ?

### Moteur de règles

Le chatbot utilise un système de correspondance de patterns pour identifier les intentions de l'utilisateur. Les règles sont définies dans `rules.json` avec :

- **Patterns** : Mots-clés ou phrases qui déclenchent une intention
- **Responses** : Liste de réponses possibles (sélectionnées aléatoirement)

### Exemple de règle

```json
{
  "greetings": {
    "patterns": [
      "bonjour",
      "salut",
      "hello"
    ],
    "responses": [
      "Bonjour ! Comment puis-je vous aider ?",
      "Salut ! Que puis-je faire pour vous ?"
    ]
  }
}
```

### Intentions supportées

Le chatbot reconnaît plusieurs intentions :

- **Salutations** : bonjour, salut, hello, etc.
- **Adieux** : au revoir, bye, à bientôt, etc.
- **Aide** : aide, help, fonctionnalités, etc.
- **Heure** : quelle heure, time, etc.
- **Météo** : météo, temps, weather, etc.
- **Remerciements** : merci, thanks, etc.
- **État** : comment allez-vous, ça va, etc.
- **Nom** : quel est ton nom, qui es-tu, etc.

### Personnalisation

Vous pouvez facilement ajouter de nouvelles intentions en modifiant `rules.json` :

1. Ouvrez `rules.json`
2. Ajoutez une nouvelle entrée avec `patterns` et `responses`
3. Rechargez la page pour appliquer les changements

## 💾 Historique

Les conversations sont automatiquement sauvegardées dans le stockage local du navigateur (localStorage). Vous pouvez :

- **Effacer** : Supprime uniquement l'affichage actuel (bouton "Effacer")
- **Réinitialiser** : Supprime définitivement l'historique sauvegardé (bouton "Réinitialiser")

## 🎨 Caractéristiques de l'interface

- Design moderne et responsive
- Bulles de conversation élégantes
- Animation de frappe pour les réponses du bot
- Défilement automatique vers les nouveaux messages
- Interface adaptée aux appareils mobiles

## 🔧 Technologies utilisées

- **HTML5** : Structure de l'interface
- **CSS3** : Styles modernes avec animations
- **JavaScript (ES6+)** : Moteur du chatbot et logique
- **LocalStorage** : Sauvegarde locale de l'historique

## 📝 Licence

Ce projet est libre d'utilisation pour des projets personnels ou éducatifs.

## 🤝 Contribution

N'hésitez pas à améliorer le projet en :

- Ajoutant de nouvelles intentions dans `rules.json`
- Améliorant le système de correspondance de patterns
- Ajoutant de nouvelles fonctionnalités

---

**Have fun with your offline chatbot!**
