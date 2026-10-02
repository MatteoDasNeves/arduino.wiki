# Composants nécessaires (Parts required)

## Modules

| Composant | Référence / remarque | Qté |
|---|---|---|
| Carte microcontrôleur | **Arduino UNO R4 WiFi** | 1 |
| Capteur BPM / SpO2 / température | **DFRobot Gravity MAX30102** (`SEN0344`), I2C, adresse `0x57` | 1 |
| Écran OLED | **Grove OLED 0.96" SSD1306 128×64**, I2C | 1 |
| Haut-parleur / buzzer | Module haut-parleur piloté par `tone()` | 1 |
| Boîtier | **BLINDFORCE**, imprimé en 3D (face avant avec braille) | 1 |

## Composants complémentaires

| Composant | Remarque | Qté |
|---|---|---|
| Moteur DC à vibration (roue jaune excentrée) | Fixé sur le boîtier | 1 |
| Transistor de commande du moteur | *(à compléter : référence)* | 1 |
| Diode de roue libre | *(à compléter si utilisée)* | 1 |
| LED rouge + LED verte | 5 mm | 2 |
| Résistances des LED | *(à compléter, ex. 220 Ω)* | 2 |
| Bouton poussoir + résistance de pull-down | Le code utilise `INPUT` (pas de pull-up interne) | 1 |
| Pile 9 V + connecteur | Alimentation du moteur | 1 |
| Breadboards | | 2 |
| Câble USB-C | Alimentation / programmation | 1 |
| Fils Dupont | | ~30 |

⬅️ [Prérequis](Prerequis) · ➡️ [Câblage](Cablage)
