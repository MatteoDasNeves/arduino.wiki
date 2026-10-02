# Schéma de câblage

> 📌 Schéma à réaliser avec [Wokwi](https://wokwi.com/) ou [Cirkit Designer](https://app.cirkitdesigner.com/project), à enregistrer dans `images/schema-cablage.png`.

![Schéma électrique simplifié](images/schema-cablage.png)

## Table de connexions

| Élément | Broche Arduino | Remarque |
|---|---|---|
| Capteur MAX30102 – SDA / SCL | `SDA` / `SCL` | Bus I2C partagé avec l'OLED (100 kHz) |
| Capteur MAX30102 – VCC / GND | `3.3V` / `GND` | |
| OLED – SDA / SCL | `SDA` / `SCL` | Même bus I2C |
| OLED – VCC / GND | `5V` ou `3.3V` / `GND` | |
| Moteur (via transistor) | `D9` (PWM) | Alimenté par la pile 9 V |
| Haut-parleur | `D8` | `tone()` |
| LED rouge (+ résistance) | `D10` | |
| LED verte (+ résistance) | `D11` | |
| Bouton | `D2` | Pull-down externe |
| Pile 9 V | + → moteur, − → GND commun | **Masses reliées** |

> ⚠️ Ne jamais alimenter le moteur directement depuis une broche : passer par un transistor (et idéalement une diode de roue libre).

## Photos du montage

<img width="4000" height="3000" alt="20261002_083103" src="https://github.com/user-attachments/assets/220325b6-5b8d-4045-982e-63408e4be813" />

<img width="4000" height="3000" alt="20261002_083049" src="https://github.com/user-attachments/assets/1fd595ed-9373-4bfc-b820-49975944a6e4" />

⬅️ [Composants](Parts-Required) · ➡️ [Code Arduino](Code-Arduino)
