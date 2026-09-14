# MAVLink et ArduPilot

[Accueil](Home.md) · [Utilisation réelle](Utilisation-reelle.md) · [Simulation](Simulation.md) · [Architecture](Architecture.md)

## Responsabilités

AUTOLANDER transmet une position relative de cible. Le contrôleur de vol reste responsable du guidage, des modes, de la descente et des réactions à la perte de cible. Le parcours décrit ici concerne **ArduCopter** ; le dépôt ne fournit pas de configuration validée pour ArduPlane/QuadPlane.

Les classes [série](../src/infrastructure/communication/mavlink/drone_mavlink_serial_connector.py) et [UDP](../src/infrastructure/communication/mavlink/drone_mavlink_udp_connector.py) partagent l’implémentation [DroneMavlinkBase](../src/infrastructure/communication/mavlink/drone_mavlink_base.py).

## Configuration du contrôleur

Pour une source de cible fournie par AUTOLANDER :

| Paramètre ArduCopter | Réglage ou vérification |
| --- | --- |
| `PLND_ENABLED` | `1`, puis redémarrage et relecture des paramètres |
| `PLND_TYPE` | `1` pour la source MAVLink, y compris lorsque les images viennent de Gazebo |
| `PLND_YAW_ALIGN` | Orientation à confronter au montage et à la transformation déjà faite par le code |
| `PLND_CAM_POS_X/Y/Z` | Position du capteur sur l’appareil |
| `PLND_LAND_OFS_X/Y` | Décalage d’atterrissage souhaité |
| `PLND_STRICT`, `PLND_ALT_MIN/MAX` | Comportement de perte ou d’absence de cible à vérifier en simulation |

Engager LAND depuis un moyen de commande externe. Les valeurs géométriques et de repli dépendent du montage ; ce dépôt ne fournit pas un fichier de paramètres qualifié. Référence : [Precision Landing and Loiter](https://ardupilot.org/copter/docs/precision-landing-and-loiter.html).

Pour le port série choisi, `SERIALx_PROTOCOL=2` sélectionne MAVLink 2. Régler `SERIALx_BAUD` pour le débit voulu, puis utiliser ce débit en bauds dans le JSON. Le numéro logique `x` et le codage de la valeur de débit dépendent du contrôleur et des paramètres du firmware : ne pas supposer qu’un connecteur TELEM donné possède toujours le même numéro. Référence : [configuration des ports série ArduPilot](https://ardupilot.org/copter/docs/common-serial-options.html).

Ces paramètres sont configurés dans ArduPilot ; AUTOLANDER ne les écrit pas.

## Sélection du dialecte Python MAVLink 2

L’appel `landing_target_send` du projet fournit les champs de position étendus. Sélectionner MAVLink 2 avant le démarrage Python :

```bash
MAVLINK20=1 poetry run precision_landing docs/examples/raspberry-pi.json
```

Pour vérifier le dialecte sans se connecter :

```bash
MAVLINK20=1 poetry run python -c 'from pymavlink import mavutil; print(mavutil.mavlink.__name__)'
```

Le nom doit contenir `v20`. La valeur `mavlink_version=2` passée au heartbeat dans le code ne remplace pas le choix de dialecte au chargement de Pymavlink. Voir la [sélection du dialecte Pymavlink](https://mavlink.io/en/mavgen_python/#choosing-the-dialectmavlink-version).

## Repères et conversion

Le [suivi](../src/application/tracking_service.py) estime une position dans le repère de la caméra, puis la transforme ainsi :

```text
x_uav = -y_camera
y_uav =  x_camera
z_uav =  z_camera
```

Le code annonce ensuite `MAV_FRAME_BODY_FRD` : X vers l’avant du véhicule, Y vers sa droite, Z vers le bas. L’interprétation caméra usuelle est X vers la droite de l’image, Y vers le bas de l’image et Z dans l’axe optique. Cette transformation correspond donc à une caméra dirigée vers le bas dont le haut de l’image est orienté vers l’avant du véhicule.

Exemple : une pose caméra `(0.20, -0.30, 2.00)` devient `(0.30, 0.20, 2.00)` pour le véhicule, en mètres. Vérifier ce résultat avec des déplacements connus au banc et dans Gazebo.

La transformation ne tient compte ni d’une nacelle mobile, ni d’une rotation quelconque du montage, ni de son décalage en translation. La compensation côté ArduPilot doit être cohérente avec ce que le code applique déjà ; un réglage de yaw ajouté sans vérification peut produire une double rotation.

## Message réellement envoyé

| Champ | Valeur ou calcul du code |
| --- | --- |
| `time_usec` | Horloge Unix de la machine, en microsecondes, au moment de l’envoi |
| `target_num` | `0` ; ce n’est pas l’ID ArUco |
| `frame` | `MAV_FRAME_BODY_FRD` |
| `x`, `y`, `z` | Pose véhicule après sélection de l’altitude |
| `distance` | `sqrt(x² + y² + z²)` |
| `q` | `[1, 0, 0, 0]`, orientation fixe |
| `type` | `LANDING_TARGET_TYPE_VISION_FIDUCIAL` |
| `position_valid` | `1` pour une pose disponible |
| `angle_x`, `angle_y` | Calcul avec constantes de champ de vision et résolution `640 × 480` |
| `size_x`, `size_y` | Longueur métrique du marqueur passée directement |

Le [protocole LANDING_TARGET](https://mavlink.io/en/services/landing_target.html) définit les positions et la distance en mètres, mais les angles et tailles angulaires en radians. Il décrit pour ArduPilot la branche position avec `BODY_FRD`, `position_valid=1` et une distance renseignée.

### Incohérence des champs angulaires

Le connecteur calcule actuellement :

```text
angle_x = (x_uav - 320) × radians(53.5) / 640
angle_y = (y_uav - 240) × radians(41.41) / 480
```

Or `x_uav` et `y_uav` sont des mètres, alors que 320 et 240 sont des coordonnées du centre d’une image en pixels. `size_x` et `size_y` reçoivent également des mètres dans des champs angulaires. **Ces champs ne constituent pas une mesure angulaire cohérente.**

La branche position documentée par MAVLink explique pourquoi il faut inspecter les champs effectivement consommés par le firmware. Ne pas présenter le message entier comme conforme ni changer `position_valid` à zéro sans corriger les calculs angulaires. La méthode `Pose3D.to_angle()` existe dans le domaine mais n’est pas utilisée par ce connecteur.

### Sélection de l’altitude

Le [service d’atterrissage](../src/application/drone_autolanding_service.py) applique une règle codée en dur :

```text
si relative_altitude > 4.5 m : z envoyé = relative_altitude
sinon                      : z envoyé = z de la pose caméra
```

`relative_altitude` vient de `GLOBAL_POSITION_INT.relative_alt`, converti de millimètres en mètres. Cette altitude relative au point de référence du contrôleur n’est pas automatiquement la distance entre caméra et cible. La différence de hauteur du terrain, le décalage caméra et une mesure vieillissante peuvent affecter la cohérence de `z` et de `distance`.

Le seuil est strict : à `4.5 m`, le service utilise encore la pose caméra. Cette frontière est couverte par les tests. La pose affichée sous `estimated_pose_to_uav` dans le navigateur est celle **avant** cette substitution de `z`.

## Réception et cadence

`connect()` initialise la liaison, attend un heartbeat, envoie un heartbeat compagnon et lit un message supplémentaire. Le heartbeat compagnon n’est pas envoyé périodiquement. Le paramètre Python `timeout` existe dans `MavlinkConnectionParams`, mais n’est pas passé aux attentes de connexion.

À chaque tour de la boucle d’atterrissage :

1. `get_status()` lit **un** message avec `recv_match(blocking=True)`.
2. Le statut est copié dans son buffer.
3. Une cible est envoyée si le buffer contient une pose.

La cadence d’émission dépend donc du trafic MAVLink entrant, et pas uniquement des images. Le code ne demande pas explicitement les fréquences des messages de statut et ne régule pas indépendamment `LANDING_TARGET`. Mesurer sa fréquence sur le récepteur. Le guide MAVLink propose 10 à 50 Hz comme point de départ à adapter à l’application ; ce n’est pas une cadence garantie par AUTOLANDER. [Référence du protocole](https://mavlink.io/en/services/landing_target.html).

## Perte de cible et données périmées

Une image analysée sans cible produit `NOT_FOUND`, remet la pose à `None` et suspend les prochains envois de cible. Aucun message explicite `position_valid=0` ni changement de mode n’est envoyé.

Une panne du thread de vision ou une image Gazebo figée est différente : la dernière pose peut rester disponible. Ni les buffers de pose ni les images ne disposent d’un mécanisme d’expiration. De plus, `DroneStatus.connected` indique seulement qu’un heartbeat a déjà été vu ; il ne détecte pas sa péremption.

Valider séparément l’absence visuelle du marqueur, l’arrêt des images et la perte de liaison. La répétition d’une ancienne valeur n’est pas une preuve de suivi continu.
