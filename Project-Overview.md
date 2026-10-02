# Project Overview

## Fonctionnement général

1. Le capteur MAX30102 (I2C) est lu **toutes les 4 secondes** : BPM, SpO2, température.
2. Entre deux lectures, la carte **rejoue le battement** à la fréquence mesurée (`60000 / BPM` ms) : impulsion moteur + bip + flash LED.
3. Les mesures sont envoyées en JSON au broker MQTT (`heart/sensor/raw`).
4. Node-RED décode le message, trace les courbes, calcule la **moyenne des 5 dernières mesures valides** et la renvoie sur `heart/display/bpm`.
5. Un **bouton** active/désactive le moteur ; l'**OLED** affiche BPM, SpO2 et l'état du système.

## Diagramme général

```mermaid
flowchart LR
    subgraph Arduino["Arduino UNO R4 WiFi"]
        S["Capteur MAX30102<br/>(I2C 0x57)"] --> MCU(("Microcontrôleur"))
        B["Bouton D2"] --> MCU
        MCU --> OLED["OLED SSD1306<br/>(I2C)"]
        MCU --> M["Moteur D9 (PWM)"]
        MCU --> BZ["Haut-parleur D8"]
        MCU --> L1["LED rouge D10"]
        MCU --> L2["LED verte D11"]
    end
    MCU -- "WiFi 2.4 GHz<br/>heart/sensor/raw (JSON)" --> BR[("Broker MQTT")]
    BR -- "heart/display/bpm<br/>(BPM lissé)" --> MCU
    BR <--> NR["Node-RED<br/>Dashboard 2.0"]
```

## Logique d'alerte

| Situation | LED | Son | Moteur | OLED |
|---|---|---|---|---|
| Aucun signal encore détecté | Verte clignote (1 s) | – | Arrêté | `Moteur : ON/OFF` |
| BPM 60–100 **et** SpO2 ≥ 95 % | Verte (flash à chaque battement) | Bip | Impulsion | `Moteur : ON/OFF` |
| Mesure valide hors seuils | Rouge (flash à chaque battement) | Bip | Impulsion | `Rythme ANORMAL` |
| Signal perdu après une première détection | Rouge clignote vite | Alarme continue (2 kHz) | Arrêté | `!!! ALARME !!!` |

## Topics MQTT

| Topic | Sens | Contenu |
|---|---|---|
| `heart/sensor/raw` | Carte → Node-RED | JSON `{"bpm":72,"spo2":98,"temp":31.5}` toutes les 4 s (`-1` si pas de mesure) |
| `heart/display/bpm` | Node-RED → carte | BPM lissé (entier) |
| `heart/debug/ping` | Carte → broker | `{"uptime_s":N}` toutes les 10 s |

⬅️ [Accueil](Home) · ➡️ [Prérequis](Prerequis)
