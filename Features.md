# 🔥 Fonctionnalités & Défis

## 1. Goli-Chat : L'IA de l'Empire 🤖
Un chatbot satirique qui incarne la mauvaise foi des Big Tech.
* **Comportement :** Il ne répond jamais utilement. Il détourne la conversation pour promouvoir la surveillance ou l'achat de matériel neuf.
* **Interaction :**
    * Cliquez sur son avatar pour le faire "Rager" (effets de secousse).
    * Au bout de 5 clics... 💥 (Surprise).
* **Technique :** Géré par `ChatBruti.tsx`. Les réponses sont piochées aléatoirement dans une liste de "Punchlines Maléfiques".

![Screenshot montrant le ChatBot](https://github.com/Sneyko/village-numerique-resistant/blob/main/public/img/chatbot.png)

## 2. L'Arsenal de la Résistance 🛡️
Une présentation interactive des outils du Libre sous forme de "Cartes RPG".
* **Concept :** Chaque logiciel (Linux, Firefox, VLC) est présenté comme un héros avec :
    * Son **Ennemi Juré** (ex: Windows 11).
    * Son **Pouvoir Spécial** (ex: Immunité aux virus).
* **Usage :** Cliquez sur une carte pour déployer les détails tactiques

![Screenshot montrant l'arsenal de résistance](https://github.com/Sneyko/village-numerique-resistant/blob/main/public/img/arsenal.png)

## 3. Easter Egg : Le Câble Libre (Snake) 🐍
Un mini-jeu caché dans le site pour les initiés.
* **Activation :** Le joueur doit entrer le **Konami Code** sur son clavier :
  `↑ ↑ ↓ ↓ ← → ← →`
* **Gameplay :** Un serpent néon qui doit "manger" les bugs propriétaires pour nettoyer le système.
* **Game Over :** Un écran "Kernel Panic" s'affiche si vous échouez.

![Screenshot montrant le snake](https://github.com/Sneyko/village-numerique-resistant/blob/main/public/img/snake.png)

## 4. Design "Glitch" & Cyberpunk 👾
L'identité visuelle reflète le combat numérique.
* **Hero Section :** Titre "Typewriter" (machine à écrire) et effets de distorsion sur les mots-clés de l'Empire.
* **Animations :** Tout le site utilise `Framer Motion` pour des apparitions fluides et dynamiques.

## 5. Le simulateur NIRD

Un véritable jeu de gestion et de stratégie codé en React, où le joueur incarne le responsable numérique d'un lycée.

* **Hero Section :** Titre "Typewriter" (machine à écrire) et effets de distorsion sur les mots-clés de l'Empire.
* **Gameplay Complexe :** Le joueur doit gérer son établissement sur plusieurs années virtuelles.
* **Mécaniques :**
    * **Diagnostic :** Analyser le parc informatique existant.
    * **Actions :** Choisir des investissements (Achat PC, Migration Linux, Formation...) qui impactent les jauges.
    * **Indicateurs :** Gérer l'équilibre entre **Budget**, **Obsolescence** et **Satisfaction**.
    * **Événements Aléatoires :** Réagir aux imprévus (Panne serveur, Fin de support Windows) via un système de dialogue narratif.
* **Tech :** Moteur de jeu maison basé sur un *State Manager* complexe (`game/core/state.ts`) et des composants UI dynamiques.

![Screenshot montrant le jeu](https://github.com/Sneyko/village-numerique-resistant/blob/main/public/img/games.png)