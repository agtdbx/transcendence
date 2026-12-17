[English](README.md) · **Français**

# 🏓 Transcendence — Pong Multiplayer Platform

**Projet final du tronc commun de l'école 42 | Plateforme web de jeu en multijoueur temps réel**

---

## 📖 Vue d'ensemble

**Transcendence** est le projet de validation final du tronc commun de l'école 42. L'objectif de ce projet est de concevoir et déployer une plateforme web complète permettant aux utilisateurs de s'affronter sur le jeu classique **Pong** en multijoueur et en ligne.

Le projet intègre une dimension sociale complète (chat, amis, statistiques) et un moteur de jeu en temps réel.

---

## 🖼️ Aperçus

![Partie Classique](readme-data/game-simple.png)
*Partie de Pong classique en multijoueur temps réel*

![Partie Customisée](readme-data/game-custom.png)
*Mode de jeu personnalisé avec gestion d'obstacles et modificateurs de gameplay*

![Configuration de la partie](readme-data/room-custom.png)
*Salon d'attente et configuration détaillée des règles de la partie*

![Arbre de Tournoi](readme-data/tournament.png)
*Génération et suivi de l'arbre de tournoi multijoueur*

![Lobby et Chat](readme-data/lobby-chat.png)
*Lobby principal intégrant un système de messagerie instantanée*

![Profil Joueur](readme-data/profile.png)
*Profil utilisateur affichant les statistiques globales et l'historique des matchs*

---

## ✨ Fonctionnalités

### 🎮 Le Jeu (Pong)
- ✅ **Multijoueur en ligne** — Affrontement en temps réel entre joueurs sur des machines différentes (cross-computer gameplay).
- ✅ **Mode 2v2** — Des parties par équipes pour des affrontements plus dynamiques.
- ✅ **Joueurs IA** — Possibilité d'affronter l'intelligence artificielle ou de jouer avec des bots dans son équipe.
- ✅ **Personnalisation** — Sélection de multiples cartes (maps) et apparition de power-ups pendant les parties pour modifier le gameplay.

### 🌐 La Plateforme Web
- 💬 **Chat en temps réel** — Système de messagerie instantanée intégré au site.
- 👥 **Gestion sociale** — Système d'ajout d'amis, blocage d'utilisateurs et messagerie privée.
- 🏆 **Statistiques & Succès** — Suivi des performances des joueurs et déblocage de succès (achievements) selon les actions en jeu.
- ⚙️ **Stack technique** — Backend Django, interface utilisant la bibliothèque Bootstrap, et persistance des données via une base PostgreSQL.

---

## 🚀 Installation & Utilisation

Le projet est entièrement conteneurisé pour faciliter son déploiement local.

### Prérequis
- **Docker** & **Docker Compose**
- **Bash**

### Lancement

1. Exécutez le script de configuration pour générer votre environnement :
```bash
./create_env.sh
# (Renseignez les différents champs demandés de manière interactive lors de l'exécution du script).
```

2. Lancez les conteneurs en arrière-plan avec Docker :
```bash
docker compose up -d
```

3. Accédez à la plateforme depuis votre navigateur web :
👉 https://localhost:4200

## 👥 Auteurs

**Auguste Deroubaix** (agtdbx) 🔗 [GitHub](https://github.com/agtdbx) • 🎓 Étudiant 42</br>
**Hugo De Min** (Bonchour) 🔗 [GitHub](https://github.com/Bonchour) • 🎓 Étudiant 42</br>
**Liam Flandrinck** (LekaUila) 🔗 [GitHub](https://github.com/LekaUila) • 🎓 Étudiant 42
