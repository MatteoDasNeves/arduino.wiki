# Utilisation et dépannage

## Utilisation

1. Renseigner le WiFi et le broker dans `src/main.cpp`.
2. Téléverser avec PlatformIO et ouvrir le moniteur série (**115200 bauds**).
3. Importer `flow-node-red.json` dans Node-RED, puis **Deploy**.
4. Poser le **doigt sur le capteur** : la LED bat, le moteur pulse, le dashboard se remplit.
5. Le **bouton** active/désactive le moteur.

## Dépannage

| Symptôme | Cause probable |
|---|---|
| `SSID INTROUVABLE` | Réseau en 5 GHz uniquement |
| `ECHEC (mauvais mot de passe ?)` | SSID / mot de passe incorrects |
| `DNS : impossible de résoudre` | WiFi sans accès Internet |
| `TCP : port injoignable` | Port 1883 bloqué → autre WiFi ou broker local |
| `Capteur INTROUVABLE` | Vérifier SDA/SCL, alimentation 3.3 V, adresse `0x57` |
| OLED vide | Câblage I2C |
| Moteur sans effet | Transistor, pile 9 V ou masse commune |
| Rien sur le dashboard | Topics différents entre la carte et Node-RED |

⬅️ [Flow Node-RED](Flow-Node-RED) · ➡️ [Code source et références](Code-source-et-References)
