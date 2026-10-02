# Flow Node-RED

Flow exporté dans [`flow-node-red.json`](https://github.com/<votre-compte>/<votre-depot>/blob/main/flow-node-red.json) (menu *Import* de Node-RED).

![Flow Node-RED](images/flow-node-red.png)

## Principe

1. **`mqtt in`** reçoit `heart/sensor/raw`.
2. Le nœud **`function` « décoder le JSON »** (6 sorties) :
   - valide les valeurs avec les mêmes seuils que la carte,
   - garde l'historique des **5 dernières mesures valides** et en calcule la moyenne,
   - produit les messages pour les graphes, jauges et textes d'état.
3. Le **Dashboard 2.0** affiche : graphes BPM / SpO2 / température (5 dernières minutes), trois jauges, et deux textes d'état (« Capteur », « Rythme »).
4. Le **BPM lissé** est renvoyé à la carte par **`mqtt out`** sur `heart/display/bpm`.

```javascript
// lissage sur les 5 dernières mesures valides
let hist = flow.get('hist_bpm') ?? [];
if (valide) { hist.push(bpm); if (hist.length > 5) hist.shift(); }
else        { hist = []; }
flow.set('hist_bpm', hist);
const lisse = hist.length ? Math.round(hist.reduce((a, b) => a + b, 0) / hist.length) : null;
```

## Tester sans Arduino

Trois nœuds `inject` publient de fausses mesures : **mesure normale** (72 bpm / 98 %), **rythme anormal** (120 bpm / 93 %) et **pas de mesure** (`-1`).

## Dashboard

Accessible sur `http://localhost:1880/dashboard/heart`.

![Dashboard Node-RED](images/dashboard.png)

⬅️ [Code Arduino](Code-Arduino) · ➡️ [Utilisation et dépannage](Utilisation-et-Depannage)
