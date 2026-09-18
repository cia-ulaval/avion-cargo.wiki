# Simulation

La simulation permet de comprendre le fonctionnement d'AUTOLANDER, de régler la détection et de vérifier les échanges avec ArduPilot avant de préparer le drone. Vous pouvez répéter un essai, déplacer la cible, la masquer et comparer les résultats sans faire voler le matériel.

Deux parcours sont proposés. Commencez par la webcam si vous voulez voir rapidement une cible détectée et une télémétrie de véhicule simulé.

| Parcours | Ce qu'il faut | Ce que l'on peut vérifier |
| --- | --- | --- |
| Webcam + ArduPilot SITL | Ubuntu, AUTOLANDER installé, webcam calibrée, cible imprimée et SITL | Détection, distances, vidéo web et messages MAVLink |
| Gazebo + ArduPilot SITL + ROS 2 | Les outils précédents sans la webcam, un monde avec caméra virtuelle et cible | La chaîne de vision dans une scène dont les mouvements suivent ceux du véhicule simulé |

**SITL** signifie *Software In The Loop* : le logiciel du contrôleur de vol s'exécute sur votre ordinateur. **Gazebo** calcule la scène et la physique, tandis que **ROS 2** transporte les images jusqu'à AUTOLANDER.

Ces parcours décrivent une préparation sous Ubuntu. Ils ne constituent pas une validation de Windows ou de la future installation sur Raspberry Pi OS. Le dépôt fournit l'adaptateur de caméra ROS 2, mais pas encore un scénario Gazebo complet avec monde, cible et calibration prêts à lancer.

## Préparation commune : installer ArduPilot SITL

Terminez d'abord l'[installation d'AUTOLANDER](Installation). Ouvrez ensuite un terminal qui n'utilise pas l'environnement virtuel d'AUTOLANDER et récupérez ArduPilot dans un dossier séparé :

```bash
cd ~
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git ardupilot
cd ~/ardupilot
Tools/environment_install/install-prereqs-ubuntu.sh -y
```

Ce script installe les outils nécessaires à ArduPilot, dont MAVProxy, le terminal de commande utilisé dans la suite. Terminez la préparation de l'environnement indiquée par le script, puis ouvrez un nouveau terminal. Sous Bash, le [guide officiel de préparation Linux](https://ardupilot.org/dev/docs/building-setup-linux.html) indique également de recharger `~/.profile` avec `source ~/.profile`.

La première exécution de `sim_vehicle.py` compile le simulateur et peut prendre du temps. En cas d'erreur de compilation, terminez d'abord le [premier démarrage SITL](https://ardupilot.org/dev/docs/setting-up-sitl-on-linux.html) avant de lancer AUTOLANDER.

## Parcours 1 — Webcam et contrôleur simulé

### 1. Préparer la caméra et la cible

Branchez une webcam reconnue par Ubuntu et suivez [Calibration de la caméra](Calibration-camera). Le fichier utilisé doit provenir de **cette webcam**, avec la même résolution que celle de l'essai. La calibration Pi Camera incluse dans le dépôt ne convient pas automatiquement.

Préparez aussi un marqueur ArUco imprimé. Dans l'exemple ci-dessous, nous utilisons le dictionnaire `16` (`DICT_ARUCO_ORIGINAL`), l'ID `29` et un côté de **20 cm**. Le côté se mesure sur le carré du marqueur, bordure noire comprise, sans la marge blanche extérieure. Changez ces valeurs pour qu'elles correspondent à votre cible ; les dictionnaires sont présentés dans les [Annexes](Annexes).

### 2. Créer la configuration de l'essai

Dans `~/autolander`, créez un fichier nommé `webcam-sitl.json` avec ce contenu :

```json
{
  "camera": {
    "id": 0,
    "use_picamera": false,
    "fps": 25,
    "calibration_filepath": "calibration_results/webcam.npz"
  },
  "vision": {
    "targeted_marker": {
      "length": 0.20,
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

Remplacez `calibration_results/webcam.npz` par le chemin de votre résultat de calibration. Le chemin est relatif au **dossier du JSON**. Adaptez aussi `camera.id` si la webcam n'est pas la caméra `0`. Ici, `baud_rate` reste présent dans la structure, mais n'est pas utilisé par la liaison UDP.

### 3. Démarrer SITL

Dans un premier terminal :

```bash
cd ~/ardupilot
./Tools/autotest/sim_vehicle.py -v ArduCopter -f quad --console --map
```

Laissez ce terminal ouvert. Dans l'invite **MAVProxy** qui apparaît, ajoutez une sortie de télémétrie réservée à AUTOLANDER :

```text
output add 127.0.0.1:14560
output list
```

Le port doit être identique à celui du JSON. Si une station sol est ouverte en plus, donnez-lui une autre sortie : deux programmes ne doivent pas essayer d'écouter le même port. Voir le [transfert de télémétrie avec MAVProxy](https://ardupilot.org/mavproxy/docs/getting_started/forwarding.html).

### 4. Démarrer AUTOLANDER

Dans un deuxième terminal :

```bash
cd ~/autolander
poetry run precision_landing webcam-sitl.json
```

Ouvrez `http://127.0.0.1:8085` dans le navigateur et cliquez sur **Start stream** pour afficher la vidéo et la télémétrie. La détection et l'envoi des mesures commencent avec le programme ; le bouton du navigateur ouvre la connexion d'affichage.

Présentez la cible à la webcam. Vérifiez que le bon ID est détecté, que la distance est plausible et que les valeurs changent lorsque vous déplacez le marqueur. Masquez-le : le suivi doit passer à `NOT_FOUND` et les mesures de cible ne doivent plus être envoyées. La vidéo peut continuer normalement.

Ce premier essai peut rester au sol, sans armer SITL. Déplacer une cible devant une webcam ne déplace pas la cible du monde simulé : ce montage permet de vérifier les composants et les échanges, mais pas une trajectoire d'atterrissage cohérente à lui seul.

### 5. Terminer l'essai

Arrêtez AUTOLANDER avec `Ctrl+C` dans son terminal, puis SITL dans le sien. Fermer le navigateur ou cliquer sur **Stop stream** coupe l'affichage du navigateur ; cela n'arrête pas le traitement d'AUTOLANDER.

## Parcours 2 — Caméra virtuelle dans Gazebo

Dans ce parcours, deux liaisons travaillent ensemble : la vidéo passe par ROS 2, et les mesures de cible passent par MAVLink.

```mermaid
flowchart LR
    G[Gazebo : véhicule et caméra] <-->|Plugin ArduPilot| S[ArduPilot SITL]
    G -->|Images| B[ros_gz_bridge]
    B -->|ROS 2| A[AUTOLANDER]
    S -->|Télémétrie MAVLink| A
    A -->|LANDING_TARGET| S
    A -->|Vidéo et données| N[Navigateur]
```

L'option `--gz-simulation` demande à AUTOLANDER d'utiliser des images ROS 2. Elle ne démarre ni Gazebo, ni SITL, ni le pont, et ne modifie pas la connexion MAVLink définie dans le JSON.

### 1. Installer une combinaison compatible

Pour une nouvelle installation, le parcours décrit ici utilise **Ubuntu 24.04, son Python 3.12, ROS 2 Jazzy et Gazebo Harmonic**. Cette association suit les [compatibilités ROS/Gazebo](https://gazebosim.org/docs/harmonic/ros_installation/). Elle sert de base de préparation ; le projet ne fournit pas encore de validation complète d'un scénario d'atterrissage pour cette combinaison.

1. Suivez l'[installation de ROS 2 Jazzy sur Ubuntu](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html), notamment la préparation des dépôts de paquets. Le paquet `ros-jazzy-ros-base` suffit pour les communications ; `ros-jazzy-desktop` ajoute les outils graphiques.
2. Installez Gazebo Harmonic et ses bibliothèques de développement en suivant l'[installation officielle de Gazebo](https://gazebosim.org/docs/harmonic/install_ubuntu/). La compilation du plugin ci-dessous utilise les paquets `libgz-sim8-dev` du dépôt Gazebo.
3. Une fois les dépôts ROS configurés, installez le pont d'images :

```bash
sudo apt update
sudo apt install ros-jazzy-ros-gz-bridge
```

Dans chaque terminal qui utilise ROS 2, chargez son environnement :

```bash
# Bash
source /opt/ros/jazzy/setup.bash
```

Sous Zsh, utilisez `source /opt/ros/jazzy/setup.zsh`. Si vous avez compilé des paquets ROS dans un workspace supplémentaire, chargez aussi son fichier `install/setup.bash` ou `install/setup.zsh`.

Vérifiez ensuite les outils et le Python qui lancera AUTOLANDER :

```bash
cd ~/autolander
poetry run python --version
poetry run python -c 'import rclpy; from sensor_msgs.msg import Image; print("Images ROS 2 disponibles")'
ros2 pkg prefix ros_gz_bridge
gz sim -v4 -r shapes.sdf
```

La dernière commande doit ouvrir un monde de démonstration ; fermez-le avant la suite. Si les imports Python échouent, vérifiez que l'environnement Poetry a été créé avec le Python système 3.12 et que ROS 2 a été chargé dans ce même terminal. Voir [Installation](Installation).

### 2. Installer le plugin ArduPilot pour Gazebo

Le plugin relie la physique de Gazebo à SITL. Suivez son [guide officiel d'installation](https://github.com/ArduPilot/ardupilot_gazebo#installation). Pour Harmonic, après installation du dépôt Gazebo :

```bash
sudo apt install cmake build-essential libgz-sim8-dev rapidjson-dev libopencv-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl
cd ~
git clone https://github.com/ArduPilot/ardupilot_gazebo.git ardupilot_gazebo
cd ~/ardupilot_gazebo
export GZ_VERSION=harmonic
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build -j2
```

Dans le terminal qui lancera Gazebo, indiquez où trouver les modèles et le plugin :

```bash
export GZ_SIM_SYSTEM_PLUGIN_PATH="$HOME/ardupilot_gazebo/build:${GZ_SIM_SYSTEM_PLUGIN_PATH:-}"
export GZ_SIM_RESOURCE_PATH="$HOME/ardupilot_gazebo/models:$HOME/ardupilot_gazebo/worlds:${GZ_SIM_RESOURCE_PATH:-}"
```

Ces variables sont à remettre dans un nouveau terminal, ou à conserver dans votre configuration de shell. Vérifiez d'abord que l'exemple Iris fonctionne avec SITL selon le [guide ArduPilot/Gazebo](https://ardupilot.org/dev/docs/sitl-with-gazebo.html#iris-quadcopter).

### 3. Préparer une scène d'atterrissage

Le monde `iris_runway.sdf` provient du plugin ArduPilot, pas d'AUTOLANDER. Il constitue un point de départ. Pour un essai de vision, vous devez encore préparer et conserver une copie de ce monde et de ses modèles :

1. Orientez la caméra virtuelle vers le sol et fixez son orientation par rapport au véhicule. Relevez sa résolution, son champ de vision et sa position.
2. Ajoutez au sol une cible ArUco de taille connue, avec le même dictionnaire et le même ID que le JSON.
3. Placez le véhicule et la cible pour que le marqueur entre dans le champ de la caméra au cours du scénario.
4. Réglez `camera.mount` pour décrire le montage caméra → véhicule ; les axes et la structure sont expliqués dans les [Annexes](Annexes). Un gimbal qui change d'orientation en cours d'essai n'est pas compensé automatiquement.

Vous pouvez générer la texture du marqueur depuis AUTOLANDER :

```bash
cd ~/autolander
poetry run python - <<'PY'
import cv2

dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_ARUCO_ORIGINAL)
marker = cv2.aruco.generateImageMarker(dictionary, 29, 800)
texture = cv2.copyMakeBorder(marker, 100, 100, 100, 100, cv2.BORDER_CONSTANT, value=255)
if not cv2.imwrite("cible-29.png", texture):
    raise RuntimeError("Impossible de sauvegarder la cible")
PY
```

L'image obtenue fait 1 000 × 1 000 pixels, dont 800 × 800 pour le marqueur. Si elle recouvre exactement un plan de 1 m de côté, le marqueur mesure donc 0,8 m : c'est **0,8** qu'il faut inscrire dans `length`. L'import de la texture, le modèle de cible et sa pose restent à préparer dans Gazebo ; les [tutoriels officiels](https://gazebosim.org/docs/harmonic/tutorials/) expliquent la construction des mondes et des modèles.

### 4. Décrire la caméra virtuelle

AUTOLANDER doit disposer d'une calibration correspondant à la caméra simulée. Si votre scène publie un message `CameraInfo`, relevez sa matrice intrinsèque, ses coefficients de distorsion et ses dimensions, puis enregistrez-les dans le format décrit dans les [Annexes](Annexes). Le programme ne lit pas `CameraInfo` automatiquement.

Pour une caméra idéale, sans distorsion, vous pouvez aussi calculer la matrice à partir des paramètres de son modèle. L'exemple suivant convient **uniquement** à une caméra de 640 × 480 pixels, de champ horizontal 60°, à pixels carrés et point principal centré :

```bash
cd ~/autolander
poetry run python - <<'PY'
from pathlib import Path
import math
import numpy as np

width, height = 640, 480
fx = width / (2 * math.tan(math.radians(60) / 2))
camera_matrix = np.array([
    [fx, 0, width / 2],
    [0, fx, height / 2],
    [0, 0, 1],
], dtype=float)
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

Adaptez les valeurs aux paramètres réels du capteur virtuel. Changer sa résolution ou son zoom sans mettre à jour la calibration fausse les distances. La commande `calibrate_camera` du projet ne propose pas de capture Gazebo directe.

### 5. Préparer le JSON Gazebo

Dans `~/autolander`, copiez le JSON du premier parcours sous le nom `gazebo-sitl.json`. Dans ce nouveau fichier :

- remplacez `camera.calibration_filepath` par `calibration_results/gazebo_camera.npz` ;
- ajoutez dans l'objet `camera` le bloc suivant, en conservant une syntaxe JSON valide ;
- adaptez `vision.targeted_marker.length` à la cible virtuelle et `camera.mount` au montage virtuel.

```json
"gz_simulation": {
  "topic_name": "/world/iris_runway/model/iris_with_gimbal/model/gimbal/link/pitch_link/sensor/camera/image"
}
```

Ce nom de topic est un exemple. Il doit correspondre au topic de **votre** monde, découvert à l'étape suivante. Gardez `use_serial: false` et le port UDP `14560` pour SITL.

### 6. Démarrer Gazebo, puis SITL

Dans le terminal Gazebo, avec les variables du plugin chargées, lancez votre monde. Pour le monde Iris installé par le plugin :

```bash
gz sim -v4 -r iris_runway.sdf
```

Si vous avez enregistré la scène adaptée sous un autre nom, remplacez `iris_runway.sdf` par son chemin. Gardez la simulation en lecture et à une vitesse proche du temps réel.

Dans un autre terminal, démarrez le contrôleur :

```bash
cd ~/ardupilot
./Tools/autotest/sim_vehicle.py -v ArduCopter -f gazebo-iris --model JSON --console --map
```

Dans MAVProxy, ajoutez la sortie d'AUTOLANDER :

```text
output add 127.0.0.1:14560
```

Le SITL autonome du premier parcours doit être arrêté : ne laissez pas deux simulateurs utiliser les mêmes ports.

### 7. Relier les images à ROS 2

Dans un autre terminal, cherchez le topic caméra :

```bash
gz topic -l
```

Après avoir chargé ROS 2, remplacez la valeur suivante par le topic trouvé et démarrez le pont :

```bash
AUTOLANDER_IMAGE_TOPIC='/world/iris_runway/model/iris_with_gimbal/model/gimbal/link/pitch_link/sensor/camera/image'
ros2 run ros_gz_bridge parameter_bridge \
  "${AUTOLANDER_IMAGE_TOPIC}@sensor_msgs/msg/Image[gz.msgs.Image"
```

La syntaxe avec `[` demande un transfert de Gazebo vers ROS 2. Les guillemets sont nécessaires pour transmettre correctement cette expression au shell. Le [guide du pont ROS/Gazebo](https://github.com/gazebosim/ros_gz/blob/ros2/ros_gz_bridge/README.md) décrit aussi le renommage des topics.

Dans un nouveau terminal où ROS 2 est chargé, contrôlez le résultat :

```bash
AUTOLANDER_IMAGE_TOPIC='/world/iris_runway/model/iris_with_gimbal/model/gimbal/link/pitch_link/sensor/camera/image'
ros2 topic list -t
ros2 topic info "$AUTOLANDER_IMAGE_TOPIC" --verbose
ros2 topic hz "$AUTOLANDER_IMAGE_TOPIC"
```

Vous devez trouver un topic de type `sensor_msgs/msg/Image` avec des images régulières. Arrêtez la mesure de fréquence avec `Ctrl+C`. Si vous avez renommé le topic côté ROS, reportez ce nom dans le JSON.

### 8. Lancer AUTOLANDER et vérifier la cible

Dans un terminal où ROS 2 est chargé :

```bash
cd ~/autolander
poetry run precision_landing gazebo-sitl.json --gz-simulation
```

Ouvrez `http://127.0.0.1:8085`, puis **Start stream**. Vérifiez la vidéo simulée, le bon ID, la distance et les décalages. Commencez par une position connue, véhicule désarmé, avant de tester un mouvement.

### 9. Essayer un atterrissage simulé

Dans MAVProxy, activez l'atterrissage de précision :

```text
param set PLND_ENABLED 1
```

Redémarrez SITL pour exposer les paramètres, rétablissez si nécessaire la sortie UDP, puis réglez :

```text
param set PLND_TYPE 1
```

La valeur `1` fait utiliser les mesures MAVLink envoyées par AUTOLANDER. Les sources Gazebo ou SITL internes d'ArduPilot ne testent pas cette chaîne de vision. Consultez les [réglages officiels de l'atterrissage de précision](https://ardupilot.org/copter/docs/precision-landing-and-loiter.html) pour le comportement attendu en cas de perte de cible, notamment `PLND_STRICT`, et vérifiez la configuration du montage dans les [Annexes](Annexes).

Après un redémarrage du contrôleur ou du monde, relancez AUTOLANDER et vérifiez de nouveau vidéo, détection et télémétrie. Pour un scénario **uniquement simulé**, lorsque l'état de SITL permet l'armement, les commandes MAVProxy suivantes placent le véhicule en vol guidé :

```text
mode guided
arm throttle
takeoff 5
```

Attendez la stabilisation, placez le véhicule au-dessus de la cible avec votre station sol et vérifiez que le suivi reste correct. Vous pouvez alors demander :

```text
mode land
```

L'armement, le décollage et le choix du mode appartiennent à MAVProxy ou à la station sol. AUTOLANDER transmet la position de la cible ; il ne pilote pas ces étapes. Observez la descente et comparez la position d'arrivée à celle du marqueur. Pour terminer, arrêtez AUTOLANDER, le pont, SITL et Gazebo dans leurs terminaux respectifs.

## Que vérifier et conserver après un essai ?

| Essai | Observation attendue |
| --- | --- |
| Cible centrée à une distance connue | Distance cohérente et décalages proches de zéro |
| Déplacement du véhicule ou de la cible sur chaque axe | Signes des décalages cohérents avec le montage décrit |
| Mauvais ID ou mauvais dictionnaire | La mauvaise cible n'est pas suivie |
| Cible masquée puis retrouvée | Passage à `NOT_FOUND`, arrêt des mesures de cible, puis reprise de la détection |
| Arrêt du pont ou des images | Erreur de caméra après le délai d'attente, arrêt du service ; relancement nécessaire |
| Descente en LAND | Réception de la cible par ArduPilot et comportement conforme aux paramètres choisis |

Conservez le JSON, la calibration, le monde et les modèles utilisés, les versions d'ArduPilot/ROS/Gazebo, les réglages `PLND_*`, les journaux et le résultat observé. Cela permet de refaire le même essai après une modification.

## Si la caméra simulée ne démarre pas

L'adaptateur attend sa première image pendant au plus **5 secondes**, puis exige une image fraîche dans un délai de **1 seconde**. Une simulation en pause, un pont arrêté ou un topic mal nommé peut donc arrêter AUTOLANDER. Reprenez le flux, puis relancez le programme.

Les images acceptées sont `rgb8`, `bgr8`, `rgba8`, `bgra8` et `mono8`, avec prise en charge du pas des lignes. L'abonnement accepte les éditeurs ROS en mode *best effort*. Les horodatages répétés ou anciens sont rejetés lorsqu'ils sont renseignés ; après une remise à zéro du temps du monde, relancez AUTOLANDER.

La fraîcheur est mesurée avec l'horloge réelle de l'ordinateur, sans synchronisation sur `/clock`. Une simulation fortement ralentie ou accélérée ne permet donc pas de déduire directement les performances temporelles du futur montage embarqué. Le passage au matériel se prépare avec [Utilisation réelle](Utilisation-reelle) et le [Résumé](Resume).
