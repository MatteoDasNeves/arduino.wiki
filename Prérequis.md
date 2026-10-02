# Prérequis

Les outils suivants doivent être installés au préalable (tutoriels officiels) :

| Outil | Rôle | Lien |
|---|---|---|
| **PlatformIO** | Compilation et téléversement du code | <https://docs.platformio.org/en/latest/> |
| **Node-RED** | Traitement des données et dashboard | <https://nodered.org/docs/getting-started/> |
| **Node-RED Dashboard 2.0** | Palette `@flowfuse/node-red-dashboard` (v1.32.0 utilisée) | <https://dashboard.flowfuse.com/getting-started.html> |
| **Broker MQTT** | Ici le broker public `broker.emqx.io:1883` | <https://www.emqx.com/en/mqtt/public-mqtt5-broker> |
| Broker local (optionnel) | Mosquitto | <https://mosquitto.org/> |

Il faut aussi un **réseau WiFi 2.4 GHz** avec accès Internet (l'UNO R4 WiFi ne gère pas le 5 GHz).

## Bibliothèques à inclure dans PlatformIO

À déclarer dans `lib_deps` du fichier `platformio.ini` :

```ini
[env:uno_r4_wifi]
platform  = renesas-ra
board     = uno_r4_wifi
framework = arduino
monitor_speed = 115200

lib_deps =
    olikraus/U8g2
    knolleary/PubSubClient
    dfrobot/DFRobot_BloodOxygen_S
```

| Bibliothèque | Rôle |
|---|---|
| `U8g2` | Écran OLED |
| `PubSubClient` | Client MQTT |
| `DFRobot_BloodOxygen_S` | Capteur MAX30102 (SEN0344) |
| `WiFiS3` | WiFi de la carte (fournie avec le framework, rien à déclarer) |

⬅️ [Project Overview](Project-Overview) · ➡️ [Composants](Parts-Required)
