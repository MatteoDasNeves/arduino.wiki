# ❤️ Heart Monitor – Moniteur cardiaque tactile et sonore

<img width="4000" height="1000" alt="20261002_083115" src="https://github.com/user-attachments/assets/3096aec5-c7ce-4f9a-a2de-d883cc55291c" />

**Heart Monitor** mesure le **rythme cardiaque (BPM)**, la **saturation en oxygène (SpO2)** et la **température** avec un capteur MAX30102, puis rend **chaque battement perceptible sans regarder l'écran** :

- 📳 un **moteur** pulse à chaque battement,
- 🔔 un **bip** sur le haut-parleur,
- 🟢🔴 une **LED verte** (rythme normal) ou **rouge** (rythme anormal),
- 🚨 une **alarme sonore** si le signal est perdu après avoir été détecté.

Les mesures sont aussi publiées en **MQTT** vers **Node-RED**, qui affiche un dashboard (graphes + jauges) et renvoie à la carte un BPM lissé.

## Sommaire du wiki

1. [Project Overview](Project-Overview)
2. [Prérequis](Prerequis)
3. [Composants nécessaires](Parts-Required)
4. [Schéma de câblage](Cablage)
5. [Code Arduino / PlatformIO](Code-Arduino)
6. [Flow Node-RED](Flow-Node-RED)
7. [Utilisation et dépannage](Utilisation-et-Depannage)
8. [Code source et références](Code-source-et-References)

---

*Projet réalisé par **LINCK Nicolas** et **DAS NEVES Mattéo** – **ISIS***
