### Tutoriel:
[Tuto oui are makers](https://ouiaremakers.com/posts/tutoriel-diy-fabriquer-son-capteur-de-co2-et-de-particules-fines-moduleair) (pour la version 1)

[Tuto sur le site de Module Air](http://moduleair.fr/tutoriel/) (pour la version 2)

[Video Maif](https://youtu.be/fhV-me2HjsI)

### Reportage:
[M6](https://youtu.be/zdaf3fr1FqU)
[France 3](https://youtu.be/8wd1IAu5uNE)
[BFM] (https://youtu.be/ndjrrFaR5Bc)
[Bleu Tomate](https://youtu.be/U3aNawgRlq8)

## Identification Capteurs

Chaque capteur possède un nom et un identifiant. Le nom est court, il correspond à des séries de fabrication chez AirCarto. L'identifiant est long et correspond au numéro unique de l'ESP32. On utilise le couple nom + identifiant pour accéder à l'interface "mon Module Air" et pour télécharger les données avec l'API.

* Le nom (device ID): E10
* Le token: 88D89E9EF0C8

### Esp32

Le Module Air V2 est basé sur la board "ESP32 DevKit C" avec 38 pins de chez Espressif. Il s'agit d'une devkit basée sur le module "ESP-WROOM-32".

Lien vers la page du kit sur [Espressif](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-devkitc.html).

Lien vers la page de la footprint du kit (à tester sur Kikad) sur [SnapEda](https://www.snapeda.com/parts/ESP32-DEVKITC/Espressif%20Systems/view-part/?ref=search&t=ESP32%20devkitc)

### Ecrans LED

Il est possible d'installer deux écrans pour le ModuleAir. A noter que la version la plus récente du capteur utilise l'écran P.5

|Pixels| taille led | taille module |
|---|---|---|
|64x32|P3|192x96mm|
|64x32|P2.5|160x80mm|

Attention: avec certains écran il faut changer la fonction suivante:

	display.setColorOrder(RRBBGG);