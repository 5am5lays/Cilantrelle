# Projet ESP32 : lumières Govee + PC par claps — Résumé et mission de recherche

> Fichier à donner à une session Claude Code **sur mon ordinateur**, qui a accès à Chrome.
> Il résume une conversation précédente et décrit la mission : comparer les prix et les délais sur **Amazon.ca** et **AliExpress**.

---

## 1. Le projet

Quand j'entre dans ma chambre, un ESP32 détecte ma présence, puis écoute pendant ~10 secondes. Selon le nombre de claps (mains ou **claquements de doigts**) :

| Claps | Action |
|---|---|
| 👏 1 | Allumer toutes mes lumières **Govee** |
| 👏👏 2 | Ambiance (ex. violet tamisé, mode chill) |
| 👏👏👏 3 | Allumer mon PC par **Wake on LAN** (déjà configuré sur le PC, actuellement utilisé avec Alexa) |

Les claps ne sont pris en compte qu'après une détection de présence, pour éviter les faux déclenchements (porte, musique, film).

### Choix techniques retenus
- **Carte** : Seeed Studio **XIAO ESP32-S3 Sense** (ESP32-S3 + caméra + micro intégré + slot microSD). La caméra n'est pas nécessaire pour ce projet mais pourra servir plus tard.
- **Détection de présence** : radar mmWave **HLK-LD2410C**, plutôt que la caméra. Il fonctionne dans le noir, détecte même une personne immobile et ne filme rien.
- **Détection des claps** : micro I2S **INMP441**, plus sensible que le micro intégré. C'est important pour les claquements de doigts, beaucoup plus faibles qu'un clap de mains.
- **Govee** : API **LAN locale** (UDP, à activer dans l'app Govee Home → réglages de la lampe → « LAN Control »). Elle permet on/off, luminosité, couleur et température de blanc. Les scènes intégrées de Govee passent par l'API cloud (clé gratuite).
- **Wake on LAN** : l'ESP32 envoie lui-même le « magic packet » (il faut l'adresse MAC du PC). Pas besoin d'Alexa.
- **Code** : PlatformIO (C++) dans VS Code. Calibrage du seuil du micro, et page web embarquée pour modifier les ambiances.

### Logique (aperçu)
```cpp
if (radar.presence() && !armed) { armed = true; armedUntil = millis() + 10000; }
if (armed) {
  if (micPeak() > SEUIL && millis() - lastClap > 150) { claps++; lastClap = millis(); }
  if (claps > 0 && millis() - lastClap > 1200) {
    switch (claps) {
      case 1: govee.allOn(); break;
      case 2: govee.ambiance(128, 0, 255, 30); break;
      case 3: wol.send(PC_MAC); break;
    }
    claps = 0; armed = false;
  }
  if (millis() > armedUntil) armed = false;
}
```

---

## 2. Liste de matériel à acheter

### Indispensable
| # | Article | Mots-clés de recherche | Qté | Prix estimé (CAD) |
|---|---|---|---|---|
| 1 | Seeed Studio XIAO ESP32-S3 **Sense** | `XIAO ESP32S3 Sense` | 1 | 20-25 $ |
| 2 | Radar de présence HLK-**LD2410C** | `HLK-LD2410C` | 2 | 5-7 $ chacun |
| 3 | Micro I2S **INMP441** | `INMP441 I2S microphone` | 2 | 3-4 $ chacun |
| 4 | Câble USB-C **data** (pas « charge seulement »), 1-2 m | `USB C data cable` | 1 | 3-5 $ |
| 5 | Chargeur USB 5 V / 2 A | `5V 2A USB charger` | 1 | 5 $ |
| 6 | Breadboard 400 points | `breadboard 400` | 1 | 2-3 $ |
| 7 | Câbles Dupont (kit F-F, M-F, M-M, 120 pcs) | `dupont jumper wire 120` | 1 | 3 $ |

### Fortement conseillé
| # | Article | Mots-clés de recherche | Prix estimé |
|---|---|---|---|
| 8 | Fer à souder réglable + kit (étain, support, panne fine) | `soldering iron kit 60W adjustable` (ou Pinecil) | 15-30 $ |
| 9 | Barrettes de broches mâles 2,54 mm | `pin header 2.54mm` | 2 $ |
| 10 | Carte microSD 16-32 Go | `microSD 32GB` | 6-8 $ |
| 11 | Petit boîtier de projet | `ABS project box small` | 3-5 $ |
| 12 | Ruban double-face 3M / Velcro | `3M double sided tape` | 2 $ |

### Optionnel
- Mini dissipateur thermique 10x10 mm (`heatsink 10x10mm`), ~2 $
- LED WS2812B ou petit buzzer, pour un retour visuel ou sonore pendant le réglage, ~2 $
- 2e XIAO ESP32-S3 Sense (rechange, ou une autre pièce)

### Points d'attention à l'achat
- XIAO : acheter chez **Seeed Studio Official Store** (AliExpress), RobotShop.ca ou DigiKey.ca, **pas un clone**. Bien prendre la version **« Sense »** : la XIAO ESP32-S3 simple n'a ni caméra ni micro. Selon le lot, la caméra est une OV2640 ou une OV3660, les deux conviennent.
- Radar : bien prendre le **LD2410C** (pas le LD2410 ni le LD2410B), il a des broches au pas standard 2,54 mm.
- 2 radars et 2 micros, parce que les modules pas chers arrivent parfois défectueux.
- MicroSD : éviter les marques inconnues sur AliExpress (fausses capacités).

---

## 3. Recherches déjà faites (session cloud, sans accès aux vraies pages)

Les recherches web n'ont pas sorti les fiches Amazon.ca ni AliExpress. Voici ce qui a été trouvé ailleurs :
- XIAO ESP32-S3 Sense : **DigiKey.ca 21,55 $ CAD** (livraison gratuite dès 100 $, sinon 8 $), **RobotShop.ca ~16,99-19,99 $**. Sur Amazon.ca, rarement en stock, ou via des vendeurs tiers plus chers.
- LD2410C : Tayda ~4,19 $ US, Newegg ~16,66 $ le lot de 2 (expédié de Chine).
- INMP441 : Universal Solder (Canada) 1,99 $ CAD (en rupture, sur commande).

Recommandation provisoire (**à confirmer avec les vrais prix**) :
- XIAO → RobotShop.ca ou DigiKey.ca (vraie carte, livraison rapide au Canada)
- Radars, micros, breadboard, câbles Dupont, broches → AliExpress (beaucoup moins cher)
- Fer à souder, microSD, chargeur → Amazon.ca (fiabilité, retours faciles, prise nord-américaine)

---

## 4. 🎯 MISSION pour la session Claude Code locale

1. Dans le profil Chrome **« Samuel »**, aller sur **amazon.ca**. Dans le profil Chrome **« ShortFacts »**, aller sur **aliexpress.com**.
2. Pour **chaque article** de la section 2 (au minimum les n° 1 à 10), ouvrir **un onglet par produit** sur chaque site.
3. Pour chaque article et chaque site, relever :
   - le prix (en CAD, avec la livraison et les taxes si elles sont affichées)
   - le délai de livraison estimé à mon adresse
   - le vendeur (officiel ou tiers, expédié du Canada ou de Chine), la note et le nombre d'avis
   - la quantité par lot (ex. 2 ou 3 modules par paquet)
   - **si le produit est disponible ou non**
4. Vérifier si **tout** est disponible sur Amazon.ca, ou seulement sur AliExpress.
5. Me faire un **tableau comparatif** (article / prix Amazon / délai Amazon / prix AliExpress / délai AliExpress / recommandation), avec :
   - le total « tout Amazon », le total « tout AliExpress » et le total d'un mix optimal
   - une recommandation claire de ce que je dois commander, et où
6. **Ne rien acheter, ne rien ajouter au panier et ne passer aucune commande** sans ma confirmation.

---

## 5. Après l'achat (pour plus tard)
À fournir pour le code :
- Les **modèles exacts de mes lumières Govee** (ex. H6008, H6199, H61A0… indiqués dans l'app), pour vérifier le support du LAN Control
- L'**adresse MAC** de mon PC (Wake on LAN)
- Les ambiances souhaitées pour 1, 2 et 3 claps, et d'autres actions éventuelles (tout éteindre en sortant, mode nuit…)

Ensuite : projet PlatformIO complet, schéma de câblage et guide pour flasher.
