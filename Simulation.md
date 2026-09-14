# Simulation avec Gazebo, ROS 2 et ArduPilot SITL

[Accueil](Home.md) · [Installation](Installation.md) · [MAVLink](MAVLink-ArduPilot.md) · [Fiche d’essai](Fiche-essai.md)

## Ce que le dépôt fournit

AUTOLANDER fournit un [adaptateur `GazeboCamera`](../src/simulation/gazebo_camera.py) et le drapeau `--gz-simulation`. L’adaptateur est un abonné **ROS 2** à `sensor_msgs/msg/Image`. Il n’ouvre pas directement un topic Gazebo Transport.

Le dépôt ne contient pas de monde `.sdf`, de modèle de véhicule, de texture ArUco, de fichier de paramètres SITL, de lancement ROS 2 ou de calibration virtuelle dédiée. Les commandes ci-dessous décrivent leur raccordement une fois ces éléments préparés. Le monde et la caméra doivent réellement produire le topic configuré.

## Deux liaisons indépendantes

```mermaid
flowchart LR
    G[Gazebo : physique et caméra] <-->|Plugin ardupilot_gazebo| S[ArduPilot SITL]
    G -->|gz.msgs.Image| B[ros_gz_bridge]
    B -->|sensor_msgs/msg/Image| A[AUTOLANDER]
    S -->|MAVLink via MAVProxy| A
    A -->|LANDING_TARGET| S
    A -->|WebRTC| N[Navigateur]
```

Le drapeau `--gz-simulation` change uniquement la caméra. Il ne lance pas les autres programmes et ne force pas la connexion MAVLink en UDP : celle-ci reste contrôlée par le JSON.

## Préparer les outils externes

Installer ArduPilot SITL, Gazebo et le plugin `ardupilot_gazebo` en suivant le [guide officiel ArduPilot](https://ardupilot.org/dev/docs/sitl-with-gazebo.html). Le plugin relie la physique au firmware et n’a pas besoin de ROS ; ROS 2 est requis ici par l’adaptateur d’images d’AUTOLANDER.

Installer une combinaison compatible de ROS 2 et `ros_gz_bridge`, puis charger leur environnement dans les terminaux du pont et d’AUTOLANDER. Le [README officiel du pont](https://github.com/gazebosim/ros_gz/blob/ros2/ros_gz_bridge/README.md) documente la conversion des images et les paramètres du pont.

Effectuer les vérifications d’[installation ROS 2](Installation.md#particularités-ros-2-et-gazebo). Consigner versions et révisions utilisées, puisque le dépôt ne fixe pas cette combinaison.

## Préparer le monde, la cible et la caméra

Le topic historique du projet est :

```text
/world/iris_runway/model/iris_with_gimbal/model/gimbal/link/pitch_link/sensor/camera/image
```

C’est un **exemple de nom**, pas un modèle inclus. Un monde Iris sans ce gimbal ou sans ce capteur ne créera pas nécessairement ce topic.

Dans le monde choisi, prévoir une cible visible par une caméra orientée vers le sol. Le JSON d’exemple vise l’ID `29`, dictionnaire OpenCV `16`, côté `0.896 m`. Si le motif occupe seulement une partie d’une texture appliquée sur un plan, `length` doit correspondre au côté du marqueur lui-même, et non à celui du plan.

Pour générer le motif localement avant de l’intégrer à votre modèle Gazebo :

```bash
poetry run python - <<'PY'
import cv2

dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_ARUCO_ORIGINAL)
marker = cv2.aruco.generateImageMarker(dictionary, 29, 800)
image = cv2.copyMakeBorder(marker, 100, 100, 100, 100, cv2.BORDER_CONSTANT, value=255)
if not cv2.imwrite("cible-29.png", image):
    raise RuntimeError("Échec de sauvegarde du marqueur")
PY
```

Dans cet exemple, le marqueur occupe 800 des 1 000 pixels de la texture. Vérifier l’échelle et l’orientation des coordonnées de texture dans le modèle. Sa création et son insertion dans le monde restent à réaliser hors de ce dépôt.

## Calibration de la caméra simulée

Le fichier doit décrire les intrinsics et la résolution du capteur virtuel, pas ceux d’une Pi Camera. Si le simulateur publie `CameraInfo`, relever sa matrice `K`, ses coefficients `D`, sa largeur et sa hauteur, puis les enregistrer au [format attendu](Calibration-camera.md#résultats-et-formats). L’adaptateur actuel ne lit pas `CameraInfo` automatiquement.

Pour un modèle sténopé idéal sans distorsion, une autre possibilité est de construire la matrice à partir des paramètres du modèle. Exemple **à adapter**, uniquement si la caméra virtuelle possède les hypothèses indiquées :

```bash
poetry run python - <<'PY'
from pathlib import Path
import math
import numpy as np

# Exemple : image 640x480, champ horizontal 60 degrés,
# pixels carrés, point principal centré, aucune distorsion.
width, height = 640, 480
horizontal_fov_rad = math.radians(60)
fx = width / (2 * math.tan(horizontal_fov_rad / 2))
fy = fx
cx, cy = width / 2, height / 2
camera_matrix = np.array([[fx, 0, cx], [0, fy, cy], [0, 0, 1]], dtype=float)
Path("calibration_results").mkdir(exist_ok=True)
np.savez(
    "calibration_results/gazebo_camera.npz",
    camera_matrix=camera_matrix,
    dist_coeffs=np.zeros(5),
    camera_width=width,
    camera_height=height,
)
PY
```

Cette formule provient de la projection sténopé : à la moitié de la largeur, `tan(FOV_horizontal / 2) = (largeur / 2) / fx`. Vérifier les paramètres optiques et la convention du point principal du modèle avant de retenir ces valeurs.

Dans `docs/examples/gazebo-sitl.json`, remplacer alors le chemin par `../../calibration_results/gazebo_camera.npz`. Le fichier NPZ étant ignoré par Git, conserver sa provenance et les paramètres de génération avec la fiche d’essai.

La CLI `calibrate_camera` ne propose pas de capture Gazebo. Une calibration interactive de la caméra virtuelle exige une intégration supplémentaire utilisant les services Python existants.

## Ordre de démarrage

### 1. Terminal Gazebo

Dans l’environnement où le plugin et les ressources Gazebo sont installés, lancer le monde préparé. L’exemple amont utilise :

```bash
gz sim -v4 -r iris_runway.sdf
```

Cette commande suppose que le monde est accessible dans les ressources Gazebo et a été adapté avec la caméra et la cible nécessaires. La syntaxe de lancement Iris vient du [guide SITL/Gazebo](https://ardupilot.org/dev/docs/sitl-with-gazebo.html#iris-quadcopter).

Dans un autre terminal, contrôler les topics :

```bash
gz topic -l
```

Résultat attendu : un topic d’image de caméra. Gazebo doit être en lecture ; une simulation en pause ne fournit pas de nouvelles images.

### 2. Terminal ArduPilot SITL

Depuis l’environnement de développement ArduPilot, avec `sim_vehicle.py` accessible :

```bash
sim_vehicle.py -v ArduCopter -f gazebo-iris --model JSON --console --map
```

Dans la console **MAVProxy** ouverte par SITL, ajouter une sortie dédiée :

```text
output add 127.0.0.1:14560
output list
```

Le JSON du wiki écoute sur `127.0.0.1:14560`. Conserver un autre port pour une station sol afin de ne pas mettre deux consommateurs sur la même socket d’écoute. Les sorties MAVProxy sont documentées dans le [guide de transfert de télémétrie](https://ardupilot.org/mavproxy/docs/getting_started/forwarding.html), et les commandes interactives dans le [module `output` officiel](https://github.com/ArduPilot/MAVProxy/blob/master/MAVProxy/modules/mavproxy_output.py).

### 3. Terminal du pont d’images

Après chargement de ROS 2, définir le topic effectivement découvert, puis démarrer un pont **Gazebo vers ROS 2** :

```bash
AUTOLANDER_IMAGE_TOPIC='/world/iris_runway/model/iris_with_gimbal/model/gimbal/link/pitch_link/sensor/camera/image'
ros2 run ros_gz_bridge parameter_bridge \
  "${AUTOLANDER_IMAGE_TOPIC}@sensor_msgs/msg/Image[gz.msgs.Image"
```

Les guillemets préservent le caractère `[` pour Bash comme pour Zsh. La [syntaxe du pont](https://github.com/gazebosim/ros_gz/blob/ros2/ros_gz_bridge/README.md) distingue Gazebo Transport des messages ROS 2. Si le nom côté ROS est remappé, utiliser ce nouveau nom dans le JSON.

### 4. Terminal de vérification ROS 2

Charger le même environnement ROS 2 et reprendre le nom côté ROS :

```bash
AUTOLANDER_IMAGE_TOPIC='/world/iris_runway/model/iris_with_gimbal/model/gimbal/link/pitch_link/sensor/camera/image'
ros2 topic list -t
ros2 topic info "$AUTOLANDER_IMAGE_TOPIC" --verbose
ros2 topic hz "$AUTOLANDER_IMAGE_TOPIC"
```

Arrêter `topic hz` avec `Ctrl+C` après observation. Le type attendu est `sensor_msgs/msg/Image`. Contrôler aussi l’encodage, la résolution et la compatibilité QoS. L’abonnement du code utilise le profil par défaut avec profondeur 10 ; un émetteur uniquement `best effort` peut être incompatible avec sa fiabilité demandée.

### 5. Terminal AUTOLANDER

Charger ROS 2, revenir à la racine d’AUTOLANDER, adapter le JSON et vérifier la calibration. Démarrer ensuite :

```bash
MAVLINK20=1 poetry run precision_landing docs/examples/gazebo-sitl.json --gz-simulation
```

Ouvrir `http://127.0.0.1:8085`, puis **Start**. Résultat attendu : vidéo simulée, détection du bon ID, pose plausible et télémétrie SITL qui évolue.

Configurer le backend ArduPilot `PLND_TYPE=1` pour tester les messages MAVLink produits par AUTOLANDER. Les backends Gazebo/SITL intégrés correspondent à d’autres sources de mesure ; sélectionner l’un d’eux ne teste pas cette chaîne de vision. Voir [MAVLink et ArduPilot](MAVLink-ArduPilot.md).

### 6. Dérouler l’essai SITL

Après validation des positions au sol, utiliser la station sol ou MAVProxy pour armer, décoller et placer le véhicule au-dessus de la cible selon le scénario préparé. AUTOLANDER ne réalise pas ces actions. Engager ensuite LAND depuis ce moyen de commande et observer les mesures et le comportement du contrôleur.

Si le gimbal change d’orientation, le logiciel ne compense pas sa rotation : un flux vidéo valide peut donner une cible exprimée dans un repère incorrect. Garder un montage virtuel correspondant aux [axes attendus](MAVLink-ArduPilot.md#repères-et-conversion).

## Limites de l’adaptateur

| Propriété | Comportement actuel |
| --- | --- |
| Encodages | `rgb8` et `bgr8` uniquement ; conversion RGB vers BGR |
| Taille des données | Exactement `height × width × 3` octets ; remplissage de lignes non pris en charge |
| Première image | Attente maximale de 5 secondes après ouverture |
| Cadence de lecture | 10 Hz par défaut ; `camera.fps` n’est pas transmis par `build_camera` |
| Images suivantes | Dernière image disponible copiée ; pas d’attente d’une nouvelle image |
| Horodatage | Le timestamp ROS de l’image n’est pas utilisé pour expirer les mesures |
| Temps simulé | Les boucles utilisent les horloges Python réelles ; aucun raccordement à `/clock` |

Une caméra arrêtée après sa première image peut ainsi laisser une image ancienne en circulation. La simulation en pause ou accélérée ne doit pas être interprétée comme une mesure fiable des performances temporelles réelles.

## Scénarios de validation

| Scénario | Ce qu’il permet de vérifier |
| --- | --- |
| Cible centrée à une distance connue | Échelle de `z`, valeurs latérales proches de zéro |
| Cible décalée selon chaque axe | Signes de la transformation caméra → véhicule |
| Mauvais ID ou mauvais dictionnaire | Absence de suivi de la mauvaise cible |
| Cible masquée puis retrouvée | Passage `NOT_FOUND`, interruption de l’émission et reprise |
| Hauteur autour de 4,5 m | Changement de source du `z` envoyé par le service |
| Interruption du flux d’images | Identification des mesures périmées, limite actuelle à résoudre |
| Interruption du trafic MAVLink | Blocage possible de la boucle d’émission |
| Descente LAND | Réception de la cible, erreur finale et comportement de perte de cible |

Consigner les résultats dans une [fiche d’essai](Fiche-essai.md). Aucun de ces scénarios ne remplace la qualification du montage réel.

## Variante webcam avec SITL

Pour vérifier une caméra physique en gardant le contrôleur simulé, utiliser un SITL autonome configuré avec une sortie vers `14560`, puis :

```bash
MAVLINK20=1 poetry run precision_landing docs/examples/webcam-sitl.json
```

Adapter calibration et marqueur. Gazebo et ROS 2 ne sont pas nécessaires à cette variante. Le marqueur observé physiquement n’est pas automatiquement lié au monde SITL : ce montage vérifie la vision et les échanges, pas à lui seul une boucle physique cohérente d’atterrissage.
