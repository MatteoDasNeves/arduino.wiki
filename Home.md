# ❤️ Heart Monitor – Moniteur cardiaque tactile et sonore

![Prototype Heart Monitor](images/photo-1.jpg)

**Heart Monitor** mesure le **rythme cardiaque (BPM)**, la **saturation en oxygène (SpO2)** et la **température** avec un capteur MAX30102, puis rend **chaque battement perceptible sans regarder l'écran** :

- 📳 un **moteur** pulse à chaque battement (boîtier imprimé en 3D **BLINDFORCE**, étiqueté en braille),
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

*Projet réalisé par **\<Prénom Nom\>** – **\<cours / école\>***
