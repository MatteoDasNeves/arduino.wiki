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

![Vue d'ensemble](images/photo-2.jpg)

![Vue de côté avec le capteur](images/photo-3.jpg)

⬅️ [Composants](Parts-Required) · ➡️ [Code Arduino](Code-Arduino)
