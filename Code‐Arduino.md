# Code Arduino / PlatformIO

Le code complet est dans [`src/main.cpp`](https://github.com/<votre-compte>/<votre-depot>/blob/main/src/main.cpp). Seuls les points essentiels sont expliqués ici.

## 1. Programmation non bloquante

Aucun `delay()` dans la `loop` : tout repose sur `millis()`, ce qui permet au battement, au moteur, aux LED, au WiFi et à MQTT de fonctionner en parallèle.

```cpp
void loop() {
  // reconnexion WiFi / MQTT non bloquante + mqttClient.loop()
  gererBouton();
  gererBattements();
  if (millis() - derniereMesure >= intervalleMesure) {   // toutes les 4 s
    derniereMesure = millis();
    lireCapteurCardiaque();
  }
}
```

## 2. Validité d'une mesure et seuils

```cpp
bool mesureEstValide() { return bpm >= 30 && bpm <= 220 && spo2 > 0 && spo2 <= 100; }
bool rythmeNormal()    { return bpm >= 60 && bpm <= 100 && spo2 >= 95; }
```

Le capteur renvoie `-1` quand le doigt est mal placé : la mesure est alors invalide.

## 3. Rejouer le battement

```cpp
unsigned long intervalleBattement = 60000UL / bpm;
if (millis() - dernierBattement >= intervalleBattement) {
  dernierBattement = millis();
  declencherBattement();   // bip + flash LED + impulsion moteur (150 ms, PWM 200/255)
}
```

## 4. Alarme de perte de signal

`rythmeDejaDetecte` mémorise qu'une mesure valide a déjà eu lieu. Si les mesures deviennent ensuite invalides, `alarmeActive = true` : buzzer continu, LED rouge clignotante, moteur coupé. L'alarme s'arrête dès le retour d'une mesure valide.

## 5. MQTT

- **Publication** sur `heart/sensor/raw` toutes les 4 s :
  ```cpp
  snprintf(payload, sizeof(payload), "{\"bpm\":%d,\"spo2\":%d,\"temp\":%.1f}", bpm, spo2, (double)temperature);
  ```
- **Abonnement** à `heart/display/bpm` : `onMQTTMessage()` lit le BPM lissé renvoyé par Node-RED (entre 1 et 220).
- **Ping** sur `heart/debug/ping` toutes les 10 s pour tester la liaison.
- **Diagnostic réseau** (WiFi → DNS → TCP → MQTT) dans le moniteur série, avec les préfixes `[OK]`, `[INFO]`, `[ERREUR]`.
- `clientId` aléatoire pour éviter les conflits sur un broker public.
- `#define MQTT_ACTIF 0` désactive tout le WiFi/MQTT.

## 6. Affichage OLED

`afficherOLED()` affiche `HEART MONITOR`, le BPM, la SpO2 et un état (`Moteur : ON/OFF`, `Rythme ANORMAL`, `!!! ALARME !!!`).

![Affichage OLED](images/oled.jpg)

## Configuration à adapter

```cpp
#define WIFI_SSID     "VotreReseau"
#define WIFI_PASSWORD "VotreMotDePasse"
#define MQTT_BROKER   "broker.emqx.io"
```

> 🔐 Ne publiez jamais votre vrai mot de passe WiFi sur GitHub (valeurs factices, ou `secrets.h` dans le `.gitignore`). Sur un broker public, préfixez vos topics (ex. `monnom/heart/...`) : n'importe qui peut s'y abonner.

⬅️ [Câblage](Cablage) · ➡️ [Flow Node-RED](Flow-Node-RED)
