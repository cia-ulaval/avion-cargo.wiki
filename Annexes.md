# Annexes

[Accueil](Home) · [Comment commencer ?](Comment-commencer-%3F) · [Calibration de la caméra](Calibration-camera)

Cette page sert de référence quand vous préparez une configuration, cherchez le sens d’un terme ou voulez approfondir un point. Pour suivre une procédure complète, partez de [Simulation](Simulation) ou d’[Utilisation réelle](Utilisation-reelle).

## Glossaire

| Terme | Ce qu’il signifie ici |
| --- | --- |
| ArUco | Marqueur carré noir et blanc que la caméra peut reconnaître et localiser. |
| Dictionnaire ArUco | Famille de motifs. Un numéro de marqueur n’a de sens qu’avec son dictionnaire. |
| ID | Identifiant d’un marqueur dans son dictionnaire ; différent de l’identifiant du dictionnaire. |
| Mire / GridBoard | Grille de plusieurs marqueurs, aux dimensions connues, utilisée pour calibrer la caméra. |
| Calibration intrinsèque | Mesure des propriétés optiques de la caméra pour convertir les observations en positions. |
| `K`, `fx`, `fy`, `cx`, `cy` | Matrice de la caméra, focales en pixels et coordonnées du point principal. |
| `D` / distorsion | Coefficients décrivant la déformation de l’image par l’objectif. |
| Erreur de reprojection | Écart en pixels entre les points observés et les points prédits par la calibration. |
| Pose | Position et orientation d’un objet ; Autolander publie surtout sa position `x`, `y`, `z` en mètres. |
| Extrinsèques / montage | Rotation et décalage qui relient le repère de la caméra à celui du véhicule. |
| Repère caméra | Axes optiques : X vers la droite de l’image, Y vers le bas, Z devant l’objectif. |
| FRD / BODY_FRD | Axes attachés au véhicule : X vers l’avant, Y vers la droite, Z vers le bas. |
| UAV | Véhicule aérien sans pilote ; ce sigle désigne le repère du véhicule dans `uav_pose`. |
| Ordinateur compagnon | Ordinateur embarqué, ici le Raspberry Pi, qui exécute Autolander à côté du contrôleur de vol. |
| Contrôleur de vol / FC | Équipement chargé du pilotage, des modes de vol et des moteurs. |
| ArduPilot / ArduCopter | Logiciel de pilote automatique et sa variante destinée aux multicoptères. |
| MAVLink | Protocole de communication avec le contrôleur de vol. |
| `LANDING_TARGET` | Message MAVLink par lequel Autolander transmet la position de la cible. |
| Heartbeat | Message périodique permettant de vérifier la présence du contrôleur. |
| LAND | Mode d’atterrissage à engager depuis le pilote ou la station sol. |
| Station sol / GCS | Application de supervision et de commande du véhicule, distincte de l’interface Autolander. |
| SITL | Contrôleur de vol simulé, exécuté sur un ordinateur. |
| MAVProxy | Station sol en ligne de commande, utilisée aussi pour distribuer les messages MAVLink. |
| Gazebo | Simulateur qui fournit notamment une scène et les images d’une caméra virtuelle. |
| ROS 2 / topic | Système de communication entre programmes / canal nommé sur lequel circulent les images. |
| `ros_gz_bridge` | Pont entre les messages de Gazebo et ceux de ROS 2. Les deux systèmes ont leurs propres topics. |
| QoS | Règles de livraison des messages ROS 2, par exemple la fiabilité et la taille de la file d’attente. |
| FPS / Hz / DPS | Images par seconde / répétitions par seconde / messages de télémétrie par seconde. |
| Télémétrie | Mesures et états reçus du contrôleur ou du suivi de cible. |
| WebRTC | Connexion utilisée pour envoyer la vidéo et la télémétrie au navigateur. |
| SDP / ICE | Description d’une session WebRTC / recherche d’un chemin réseau entre les participants. |
| STUN / TURN | Services facilitant les connexions WebRTC entre réseaux ; aucun n’est configuré dans le projet actuel. |
| SSH | Connexion à distance au terminal du Pi. |
| UART / bauds | Liaison série / vitesse de transmission configurée à ses deux extrémités. |
| Buffer | Mémoire partagée qui conserve la dernière image, pose ou information disponible. |
| JSON | Fichier texte utilisé pour les réglages d’Autolander. |
| NPZ | Archive NumPy contenant les résultats de calibration. |
| YAML OpenCV | Autre format de calibration accepté ; sa structure est différente d’un fichier ROS `CameraInfo`. |

## Dictionnaires ArUco

Autolander accepte les identifiants OpenCV **0 à 16**, aussi bien pour la calibration (`-d`) que pour le suivi (`vision.targeted_marker.aruco_dictionary`). La grille correspond au motif intérieur, hors bordure noire. Les noms suivent les [dictionnaires prédéfinis d’OpenCV](https://docs.opencv.org/4.13.0/de/d67/group__objdetect__aruco.html).

| Identifiant | Constante OpenCV | Grille de bits | Nombre de marqueurs |
| --- | --- | --- | --- |
| `0` | `DICT_4X4_50` | 4 × 4 | 50 |
| `1` | `DICT_4X4_100` | 4 × 4 | 100 |
| `2` | `DICT_4X4_250` | 4 × 4 | 250 |
| `3` | `DICT_4X4_1000` | 4 × 4 | 1 000 |
| `4` | `DICT_5X5_50` | 5 × 5 | 50 |
| `5` | `DICT_5X5_100` | 5 × 5 | 100 |
| `6` | `DICT_5X5_250` | 5 × 5 | 250 |
| `7` | `DICT_5X5_1000` | 5 × 5 | 1 000 |
| `8` | `DICT_6X6_50` | 6 × 6 | 50 |
| `9` | `DICT_6X6_100` | 6 × 6 | 100 |
| `10` | `DICT_6X6_250` | 6 × 6 | 250 |
| `11` | `DICT_6X6_1000` | 6 × 6 | 1 000 |
| `12` | `DICT_7X7_50` | 7 × 7 | 50 |
| `13` | `DICT_7X7_100` | 7 × 7 | 100 |
| `14` | `DICT_7X7_250` | 7 × 7 | 250 |
| `15` | `DICT_7X7_1000` | 7 × 7 | 1 000 |
| `16` | `DICT_ARUCO_ORIGINAL` | 5 × 5 | 1 024 |

Les ID commencent à zéro : un dictionnaire de 50 marqueurs accepte les ID `0` à `49`. Le validateur refuse les ID hors plage. La taille de grille et la capacité ci-dessus correspondent à OpenCV 4.13, utilisé par le projet ; `DICT_ARUCO_ORIGINAL` a bien une grille de 5 × 5 dans cette bibliothèque.

Choisissez d’abord le dictionnaire du motif imprimé ou de la cible simulée, puis son ID. Les exemples utilisent le dictionnaire `16`, le marqueur `29` et un côté de `0.896 m` : adaptez ces trois valeurs à votre cible. Mesurez le carré avec sa bordure noire, sans la marge blanche extérieure. La création d’un motif est décrite dans le [guide ArUco d’OpenCV](https://docs.opencv.org/4.13.0/d5/dae/tutorial_aruco_detection.html).

Pour la calibration, `-d 16` est la valeur par défaut. Une mire existante en `DICT_4X4_50` reste utilisable avec `-d 0`. Le dictionnaire de la mire peut être différent de celui de la cible d’atterrissage : la calibration caractérise la caméra. Voir [Calibration de la caméra](Calibration-camera).

## Fichiers de configuration

| Fichier | Rôle |
| --- | --- |
| `landing_config.json` dans l’application | Exemple Picamera2 avec liaison série `/dev/serial0`. |
| `autolanding_config.json` dans l’application | Exemple avec topic de caméra simulée et liaison UDP locale sur `14550` ; ajouter `--gz-simulation` pour utiliser les images ROS 2. |
| `examples/raspberry-pi.json` dans le wiki | Exemple Pi et liaison série. |
| `examples/webcam-sitl.json` dans le wiki | Exemple webcam et SITL par UDP sur `14560`. |
| `examples/gazebo-sitl.json` dans le wiki | Exemple images ROS 2 et SITL par UDP sur `14560`. |
| `calibration_results/pi_camera_calibration.yaml` | Calibration d’origine fournie avec l’application, pour une image de 640 × 480 pixels. |
| `calibration_results/calibration_….npz` | Résultats produits par vos propres calibrations. |
| `pyproject.toml`, `poetry.lock` | Dépendances Python déclarées et versions résolues pour l’installation. |
| `poetry.toml` | Réglage local de Poetry : l’environnement virtuel est créé dans `.venv`. |

Les trois exemples du wiki sont disponibles en téléchargement : [Raspberry Pi](https://raw.githubusercontent.com/wiki/cia-ulaval/avion-cargo/examples/raspberry-pi.json), [webcam et SITL](https://raw.githubusercontent.com/wiki/cia-ulaval/avion-cargo/examples/webcam-sitl.json), [Gazebo et SITL](https://raw.githubusercontent.com/wiki/cia-ulaval/avion-cargo/examples/gazebo-sitl.json). Ils ne lancent ni le simulateur ni le contrôleur.

### Chemins vers la calibration

`camera.calibration_filepath` est résolu **depuis le dossier contenant le JSON**, pas depuis le terminal de lancement. Un chemin absolu est également accepté. N’utilisez pas `~` dans le JSON : il n’est pas développé automatiquement.

Dans les procédures, l’application est installée dans `~/autolander`. Les exemples du wiki supposent cette organisation :

```text
~/
├── autolander/
│   ├── landing_config.json
│   └── calibration_results/pi_camera_calibration.yaml
└── autolander.wiki/
    └── examples/raspberry-pi.json
```

Depuis le JSON du wiki, le chemin est `../../autolander/calibration_results/pi_camera_calibration.yaml`. Si vous copiez ce JSON à la racine de `~/autolander`, remplacez-le par `calibration_results/pi_camera_calibration.yaml`. Pour votre caméra, indiquez plutôt le fichier produit par votre calibration. Le YAML fourni sert d’exemple et ne constitue pas une calibration validée pour votre montage ou pour Gazebo.

## Structure du JSON Autolander

Le fichier doit avoir l’extension `.json` et contenir les quatre objets `camera`, `vision`, `streaming` et `drone_connection`. Les champs inconnus sont refusés, y compris dans les sous-objets. JSON utilise `true`, `false` et `null` en minuscules et n’accepte pas les commentaires.

Voici une configuration de webcam avec un contrôleur SITL, à enregistrer à la racine de `~/autolander`. Remplacez le chemin de calibration et les dimensions de cible avant utilisation :

```json
{
  "camera": {
    "id": 0,
    "use_picamera": false,
    "fps": 25,
    "calibration_filepath": "calibration_results/pi_camera_calibration.yaml"
  },
  "vision": {
    "targeted_marker": {
      "length": 0.896,
      "id": 29,
      "aruco_dictionary": 16
    }
  },
  "streaming": {
    "host": "127.0.0.1",
    "port": 8085,
    "data": { "dps": 5 },
    "video": { "fps": 15 }
  },
  "drone_connection": {
    "use_serial": false,
    "address": "127.0.0.1",
    "port": 14560,
    "baud_rate": 921600
  }
}
```

### Caméra

| Champ sous `camera` | Obligatoire ? | Valeur et effet |
| --- | --- | --- |
| `id` | Oui | Entier ≥ 0 ; index de caméra OpenCV. Non utilisé avec Picamera2 ou Gazebo. |
| `use_picamera` | Oui | Booléen ; `true` choisit Picamera2, `false` choisit OpenCV. `--gz-simulation` sélectionne la caméra ROS 2 à la place. |
| `fps` | Oui | Entier de 1 à 240 ; cadence demandée et cadence cible des boucles de suivi/publication. La cadence réelle dépend des images et du temps de calcul. |
| `calibration_filepath` | Oui | Chaîne non vide vers un fichier existant NPZ ou YAML OpenCV, également nécessaire en simulation. |
| `gz_simulation` | En simulation | Objet contenant `topic_name`, chaîne non vide désignant le topic **ROS 2** d’images. Facultatif pour une caméra réelle. |
| `mount` | Non | Transformation du repère caméra vers le repère du véhicule, décrite ci-dessous. |

Il n’existe pas de champs JSON `width` et `height`. En utilisation réelle, la résolution demandée provient de la calibration. En simulation, elle provient des images ROS 2. Dans les deux cas, le suivi refuse les images dont la résolution ne correspond pas à la calibration.

### Montage de la caméra et repères

Ajoutez au besoin cet objet dans `camera` ; les valeurs montrées sont celles appliquées par défaut :

```json
"mount": {
  "rotation": [[0, -1, 0], [1, 0, 0], [0, 0, 1]],
  "translation_m": [0, 0, 0]
}
```

`rotation` est une matrice 3 × 3 qui transforme les axes optiques en axes BODY_FRD. `translation_m` contient les coordonnées `[x, y, z]` de l’origine de la caméra dans le repère du véhicule, en mètres. Chaque champ est facultatif et reprend sa valeur par défaut s’il est absent. La rotation doit être finie, orthonormale et de déterminant +1 ; le décalage doit contenir trois nombres finis.

Le calcul est `position_véhicule = rotation × position_caméra + translation_m`. Avec les valeurs par défaut, `(0.20, -0.30, 2.00)` devient `(0.30, 0.20, 2.00)`. Cela correspond à une caméra dirigée vers le bas, avec le haut de l’image vers l’avant du véhicule, sans décalage d’origine.

Réglez cette transformation pour le montage réel et contrôlez les signes par des déplacements connus. Elle décrit un montage fixe ; elle ne suit pas les mouvements d’une nacelle. Les compensations configurées dans ArduPilot doivent être cohérentes avec celles appliquées ici, pour ne pas compter deux fois un même décalage. Voir [Utilisation réelle](Utilisation-reelle).

### Cible

Tous les champs de `vision.targeted_marker` sont obligatoires.

| Champ | Valeur |
| --- | --- |
| `length` | Nombre fini strictement positif : côté du marqueur en mètres, bordure noire comprise. |
| `id` | Entier ≥ 0, inférieur au nombre de marqueurs du dictionnaire. `null` n’est pas accepté dans le JSON d’utilisation. |
| `aruco_dictionary` | Entier de 0 à 16 ; voir la [table des dictionnaires](Annexes#dictionnaires-aruco). |

Une erreur sur `length` change l’échelle des distances estimées. Un motif bien reconnu ne prouve donc pas que la distance mesurée est juste.

### Interface et streaming

| Champ sous `streaming` | Obligatoire ? | Valeur et effet |
| --- | --- | --- |
| `host` | Non | Adresse IPv4 ou nom d’hôte d’écoute ; `127.0.0.1` par défaut, accessible localement. `0.0.0.0` écoute sur toutes les interfaces pour un accès depuis le poste sol. |
| `port` | Oui | Entier de 1 à 65 535 ; port HTTP/HTTPS de l’interface et de la négociation WebRTC. |
| `data.dps` | Oui | Entier de 1 à 240 ; cadence cible des messages de télémétrie vers le navigateur. |
| `video.fps` | Oui | Entier de 1 à 240 ; cadence cible du flux vidéo. |

`0.0.0.0` est une adresse d’écoute. Dans le navigateur du poste sol, utilisez l’adresse du Pi, par exemple `http://192.168.1.20:8085`. La vidéo et la télémétrie circulent ensuite par WebRTC : un simple tunnel SSH sur le port HTTP ne garantit pas leur passage. Les étapes de connexion sont dans [Utilisation réelle](Utilisation-reelle).

Trois variables d’environnement complètent ces réglages ; elles ne vont pas dans le JSON :

| Variable | Effet |
| --- | --- |
| `AUTOLANDER_HTTP_PASSWORD` | Si non vide, active l’authentification HTTP avec le nom d’utilisateur `autolander`. Aucun mot de passe n’est défini par défaut. |
| `AUTOLANDER_TLS_CERT` | Chemin du certificat pour servir l’interface en HTTPS. |
| `AUTOLANDER_TLS_KEY` | Chemin de la clé privée correspondante ; les deux fichiers TLS doivent être fournis ensemble. |

Les chemins TLS relatifs partent du dossier courant du processus. Utilisez des chemins absolus pour un lancement SSH reproductible. Sans ces variables, le service utilise HTTP. L’authentification HTTP seule ne chiffre pas les identifiants : pour un accès protégé, utilisez HTTPS ou un réseau privé chiffré.

### Connexion au contrôleur

Tous les champs de `drone_connection` sont obligatoires, même lorsqu’un champ n’est pas utilisé par le transport choisi.

| Champ | Liaison série | Liaison UDP |
| --- | --- | --- |
| `use_serial` | `true` | `false` |
| `address` | Chemin de périphérique commençant par `/`, par exemple `/dev/serial0`. | Adresse IPv4 ou nom d’hôte **local d’écoute**, par exemple `127.0.0.1`. |
| `port` | `null` obligatoirement. | Entier de 1 à 65 535 ; le simulateur ou routeur envoie ses messages sur ce port. |
| `baud_rate` | Entier > 0 ; débit en bauds, identique à celui du contrôleur. | Entier > 0 toujours exigé par le JSON, mais ignoré en UDP. |

Le transport réseau utilise `udpin:adresse:port`. Le JSON ne propose pas de transport TCP. Réservez une sortie et un port distincts à chaque consommateur MAVLink ; les exemples du wiki utilisent `14560` pour Autolander. Le délai initial de connexion est de 10 secondes dans le code, sans champ JSON correspondant.

### Vérifier le fichier avant de brancher le matériel

Depuis `~/autolander`, ce contrôle lit la configuration et charge la calibration sans ouvrir de caméra ni de liaison MAVLink. Adaptez `config_path` au fichier choisi :

```bash
cd ~/autolander
PYTHONPATH=src poetry run python - <<'PY'
from pathlib import Path
from infrastructure.persistence.autolander_configuration_reader import AutolanderConfigurationReader
from infrastructure.persistence.calibration_repository import CalibrationRepository

config_path = Path("landing_config.json")
config = AutolanderConfigurationReader(config_path).read()
calibration = (
    CalibrationRepository()
    .set_calibration_filepath(config.camera_config.calibration_filepath)
    .load_calibration_data()
)
print("Configuration valide :", config_path)
print("Calibration :", config.camera_config.calibration_filepath)
print("Résolution :", calibration.camera_width, "×", calibration.camera_height)
PY
```

Un chargement réussi confirme le format des données. Il reste à vérifier le matériel, la précision de la calibration et les mesures sur une cible connue.

## Structure des fichiers de calibration

La commande `calibrate_camera` crée un fichier dans `calibration_results`, sous le dossier depuis lequel elle est lancée :

```text
calibration_results/calibration_AAAA-MM-JJ_HH-MM-SS_microsecondes.npz
```

Une calibration décrit un ensemble caméra, objectif, mise au point, cadrage et résolution. Conservez ces conditions lors de l’utilisation ; la procédure complète est dans [Calibration de la caméra](Calibration-camera).

### Matrices et dimensions

La matrice `camera_matrix` est numérique, finie, de taille 3 × 3, avec des focales positives et une dernière ligne `[0, 0, 1]`. Sa forme usuelle est :

```text
[[fx,  0, cx],
 [ 0, fy, cy],
 [ 0,  0,  1]]
```

Le vecteur de distorsion contient **4, 5, 8, 12 ou 14** coefficients numériques finis, sous forme d’un vecteur `(N,)` ou d’une ligne `(1, N)`. Les dimensions de référence sont des entiers positifs en pixels. Les conventions optiques sont détaillées dans le [guide de calibration OpenCV](https://docs.opencv.org/4.13.0/d4/d94/tutorial_camera_calibration.html).

### Archive NPZ

| Clé | Contenu | Nécessaire au suivi ? |
| --- | --- | --- |
| `camera_matrix` | Matrice intrinsèque 3 × 3. | Oui. |
| `camera_distortion_matrix` ou `dist_coeffs` | Coefficients de distorsion ; le premier nom est prioritaire si les deux existent. | Oui, l’un des deux. |
| `camera_width` ou `width` | Largeur en pixels ; le premier nom est prioritaire. | Oui, l’un des deux. |
| `camera_height` ou `height` | Hauteur en pixels ; le premier nom est prioritaire. | Oui, l’un des deux. |
| `calibration_date` | Date de calibration au format texte ISO. | Non ; conservée pour le suivi des essais. |
| `avg_reprojection_error` | Erreur de reprojection en pixels. | Non ; utile pour examiner le résultat. |
| `aspect_ratio` | Rapport `fx/fy` imposé, ou `NaN` s’il n’a pas été fixé. | Non. |

Le programme écrit les deux variantes de noms pour la distorsion et les dimensions, ainsi que les trois métadonnées. Le chargement utilise NumPy sans autoriser les objets Python sérialisés (`allow_pickle=False`). L’extension `.npz` est reconnue sans distinction de majuscules.

### YAML OpenCV

Le YAML fourni dans le dépôt emploie cette structure. Les nombres ci-dessous illustrent le format ; ils ne constituent pas une calibration à utiliser :

```yaml
%YAML:1.0
---
camera_matrix: !!opencv-matrix
   rows: 3
   cols: 3
   dt: d
   data: [600., 0., 320., 0., 600., 240., 0., 0., 1.]
dist_coeffs: !!opencv-matrix
   rows: 1
   cols: 5
   dt: d
   data: [0., 0., 0., 0., 0.]
resolution_width: 640
resolution_height: 480
reprojection_error: 0.0
```

`camera_matrix`, `dist_coeffs`, `resolution_width` et `resolution_height` sont nécessaires. `rows`, `cols`, `dt` et `data` décrivent les matrices OpenCV ; `dt: d` signifie des nombres en double précision. `reprojection_error` est une information facultative que le lecteur actuel n’utilise pas. Le YAML inclus rapporte environ `0,258 px` pour sa calibration d’origine uniquement.

Le chargeur passe tout fichier qui n’a pas l’extension `.npz` à OpenCV ; utilisez `.yaml` ou `.yml` pour garder le format explicite. Un YAML ROS `CameraInfo` doit être converti vers cette structure avant utilisation.

## Données échangées

### Avec le contrôleur de vol

Autolander sélectionne MAVLink 2 dans le code : il n’est pas nécessaire de définir `MAVLINK20`. Le message `LANDING_TARGET` utilise la branche position : `MAV_FRAME_BODY_FRD`, coordonnées `x/y/z` en mètres, distance calculée à partir de ces coordonnées et `position_valid=1`. Les champs angulaires sont à zéro ; `target_num=0` n’est pas l’ID ArUco. Ces conventions sont décrites dans le [protocole Landing Target](https://mavlink.io/en/services/landing_target.html).

La position envoyée vient de la vision, transformée par `camera.mount`. L’altitude relative du contrôleur ne remplace pas le `z` de la cible. Le suivi et la publication visent la cadence `camera.fps`, sans garantie que le matériel atteigne cette fréquence.

Le programme attend un heartbeat valide, entretient son propre heartbeat à environ 1 Hz et demande plusieurs flux de télémétrie au contrôleur. Il suspend la publication si la pose manque ou si la liaison n’est plus considérée active. Par défaut, les poses/images expirent après une seconde et le heartbeat après trois secondes. Ces délais sont internes au code et ne sont pas des champs du JSON.

Autolander transmet des mesures ; l’engagement de LAND et la réaction à une perte de cible restent du ressort du contrôleur et du pilote. Les paramètres de précision d’atterrissage se règlent dans ArduCopter, suivant [sa documentation](https://ardupilot.org/copter/docs/precision-landing-and-loiter.html) et la procédure d’[utilisation réelle](Utilisation-reelle).

### Avec le navigateur

| Donnée | Sens |
| --- | --- |
| `status` | `1` : cible détectée ; `2` : cible absente. |
| `marker_id` | ID détecté, ou `null` en l’absence de cible. |
| `poses.estimated_pose_from_camera` | Coordonnées `x/y/z` en mètres dans le repère caméra, ou `null`. |
| `poses.estimated_pose_to_uav` | Coordonnées dans le repère véhicule après application du montage, ou `null`. |
| `confidence` | Champ disponible dans le format ; le suivi actuel ne calcule pas de score et envoie `null`. |
| `stale` | Présent avec la valeur `true` lorsque l’image stockée a expiré. |
| `drone` | État du contrôleur lorsqu’il est disponible : connexion, mode, armement, position, batterie, etc. |

Dans `drone`, `relative_altitude` est une altitude relative en mètres. `altitude_msl_m` est l’altitude au-dessus du niveau moyen de la mer, et `vertical_speed_mps` la vitesse verticale en m/s, positive vers le bas. Les noms historiques `relative_altitude_ms` et `speed` contiennent respectivement ces mêmes deux dernières valeurs ; `relative_altitude_ms` ne désigne pas des millisecondes. `last_signal_gpio_s` reste `null` tant qu’aucun signal n’a été reçu ; la commande principale ne raccorde aucun capteur GPIO.

La connexion au navigateur et celle au contrôleur sont deux états distincts. Le bouton **Stop stream** du navigateur ferme la session vidéo ; l’arrêt d’Autolander se fait depuis son terminal, comme indiqué dans [Utilisation réelle](Utilisation-reelle).

## Documentations pour aller plus loin

| Besoin | Référence |
| --- | --- |
| Comprendre le code et trouver le bon composant | [Structure du projet](Structure-du-projet) et [dépôt Autolander](https://github.com/cia-ulaval/avion-cargo). |
| Reconnaître et créer des marqueurs | [Guide ArUco OpenCV](https://docs.opencv.org/4.13.0/d5/dae/tutorial_aruco_detection.html). |
| Comprendre les paramètres optiques | [Calibration OpenCV](https://docs.opencv.org/4.13.0/d4/d94/tutorial_camera_calibration.html). |
| Utiliser une caméra Raspberry Pi | [Documentation caméra Raspberry Pi](https://www.raspberrypi.com/documentation/computers/camera_software.html). |
| Relier simulation et contrôleur | [ArduPilot SITL avec Gazebo](https://ardupilot.org/dev/docs/sitl-with-gazebo.html). |
| Configurer l’atterrissage de précision | [ArduCopter Precision Landing and Loiter](https://ardupilot.org/copter/docs/precision-landing-and-loiter.html). |
| Examiner le message de cible | [MAVLink Landing Target Protocol](https://mavlink.io/en/services/landing_target.html). |

Les versions et commandes d’installation retenues pour ce projet sont dans [Comment commencer ?](Comment-commencer-%3F). Pour utiliser le simulateur, suivez [Simulation](Simulation). Gardez la page [Résumé](Resume) à portée de main pendant les essais.
