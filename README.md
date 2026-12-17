**English** · [Français](README.fr.md)

# 🏓 Transcendence — Pong Multiplayer Platform

**Final project of the 42 School common core | Real-time multiplayer web game platform**

---

## 📖 Overview

**Transcendence** is the final project of the 42 School common core. Its goal is to design and deploy a complete web platform where users can play the classic game **Pong** against each other online.

The project includes a full social side (chat, friends, statistics) and a real-time game engine.

---

## 🖼️ Previews

![Classic game](readme-data/game-simple.png)
*Classic real-time multiplayer Pong game*

![Custom game](readme-data/game-custom.png)
*Custom game mode with obstacles and gameplay modifiers*

![Game setup](readme-data/room-custom.png)
*Waiting room with detailed game rule settings*

![Tournament bracket](readme-data/tournament.png)
*Generation and tracking of the multiplayer tournament bracket*

![Lobby and chat](readme-data/lobby-chat.png)
*Main lobby with instant messaging*

![Player profile](readme-data/profile.png)
*User profile showing overall statistics and match history*

---

## ✨ Features

### 🎮 The Game (Pong)
- ✅ **Online multiplayer** — Real-time matches between players on different computers.
- ✅ **2v2 mode** — Team games for more dynamic matches.
- ✅ **AI players** — Play against the AI or have bots on your team.
- ✅ **Customization** — Multiple maps, and power-ups that appear during games to change the gameplay.

### 🌐 The Web Platform
- 💬 **Real-time chat** — Instant messaging built into the site.
- 👥 **Social features** — Add friends, block users and send private messages.
- 🏆 **Statistics & Achievements** — Player performance tracking and achievements unlocked by in-game actions.
- ⚙️ **Tech stack** — Django backend, Bootstrap interface and PostgreSQL database.

---

## 🚀 Installation & Usage

The project is fully containerized to make local deployment easy.

### Requirements
- **Docker** & **Docker Compose**
- **Bash**

### Launch

1. Run the setup script to generate your environment:
```bash
./create_env.sh
# (The script asks you to fill in the required fields interactively.)
```

2. Start the containers in the background with Docker:
```bash
docker compose up -d
```

3. Open the platform in your web browser:
👉 https://localhost:4200

## 👥 Authors

**Auguste Deroubaix** (agtdbx) 🔗 [GitHub](https://github.com/agtdbx) • 🎓 42 Student</br>
**Hugo De Min** (Bonchour) 🔗 [GitHub](https://github.com/Bonchour) • 🎓 42 Student</br>
**Liam Flandrinck** (LekaUila) 🔗 [GitHub](https://github.com/LekaUila) • 🎓 42 Student
