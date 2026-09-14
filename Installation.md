# Installation

[Accueil](Home.md) · [Configuration](Configuration.md) · [Dépannage](Depannage.md)

## Prérequis communs

Le [manifeste](../pyproject.toml) déclare Python `>=3.11,<3.14`. Le README du projet demande Poetry `>=2.1.3`. Le fichier [poetry.lock](../poetry.lock) fixe les versions résolues ; le conserver pour reproduire l’environnement.

| Environnement | Composants supplémentaires |
| --- | --- |
| Développement et tests | Dépendances du groupe `dev` |
| Webcam USB | Caméra reconnue par OpenCV et pilote système |
| Raspberry Pi avec caméra CSI | Picamera2, pile libcamera système et accès au périphérique |
| Gazebo | ArduPilot SITL, plugin `ardupilot_gazebo`, ROS 2, `rclpy`, `sensor_msgs`, pont `ros_gz_bridge` |
| Calibration interactive | Session graphique utilisable par `cv2.imshow` |

Le dépôt n’impose pas de distribution Linux ni de combinaison ROS 2/Gazebo. Choisir le Python compatible avec les bibliothèques système utilisées. La procédure matérielle cible Raspberry Pi ; la simulation décrite est un parcours Linux.

## Installer le projet

Dans un terminal placé à la racine du dépôt :

```bash
python3 --version
poetry --version
poetry install
poetry env info --path
poetry run python -c 'import sys; print(sys.executable)'
```

[poetry.toml](../poetry.toml) demande un environnement `.venv` local. Toutefois, Poetry peut réutiliser un environnement virtuel déjà actif. Si le chemin affiché correspond à un autre projet, quitter cet environnement avec sa commande de désactivation avant de recommencer. Voir la [gestion des environnements Poetry](https://python-poetry.org/docs/managing-environments/).

Les groupes `dev` et `simulation` ne sont pas déclarés optionnels. Pour un usage embarqué sans ces groupes :

```bash
poetry install --only main
```

Pour installer les dépendances principales et de développement sans le groupe de simulation :

```bash
poetry install --without simulation
```

Cela conserve Picamera2 : il est déclaré dans les dépendances principales, même sur un ordinateur sans caméra Raspberry Pi. Un import différé dans le code évite de l’utiliser avec une webcam, mais ne le retire pas de l’installation Poetry.

## Particularités Raspberry Pi

Picamera2 repose sur libcamera. Le projet officiel recommande les paquets système pour conserver une combinaison compatible. Sur un Raspberry Pi OS pris en charge, si nécessaire :

```bash
sudo apt install python3-picamera2
```

Source : [installation Picamera2](https://github.com/raspberrypi/picamera2#installation). Vérifier aussi la contrainte de version de Picamera2 dans `pyproject.toml` ; installer ce paquet système ne garantit pas à lui seul que toutes les contraintes Poetry seront satisfaites.

Pour **un nouvel environnement `.venv` qui n’existe pas encore**, on peut rendre les paquets système visibles avec le Python qui leur correspond :

```bash
/usr/bin/python3 --version
/usr/bin/python3 -m venv --system-site-packages .venv
poetry install --only main
poetry run python -c 'from picamera2 import Picamera2; print("Import Picamera2 OK")'
```

N’utiliser cette procédure que si `/usr/bin/python3` est dans la plage Python du projet. Elle ne remplace pas l’installation des bibliothèques système. Tester ensuite la caméra selon [Utilisation réelle](Utilisation-reelle.md).

## Particularités ROS 2 et Gazebo

Le groupe Poetry `simulation` contient `dronekit` et `cv-bridge`. L’adaptateur actuel utilise directement `rclpy` et `sensor_msgs.msg.Image`, sans `cv_bridge` ni DroneKit. **`poetry install --with simulation` n’installe donc pas une pile ROS 2/Gazebo complète.**

Installer et charger ROS 2 ainsi que le pont depuis leur environnement système. Dans chaque terminal concerné, charger le fichier correspondant à la distribution réellement installée, par exemple pour Jazzy :

```bash
# Bash
source /opt/ros/jazzy/setup.bash
```

Sous Zsh, utiliser `source /opt/ros/jazzy/setup.zsh`. Si le pont a été compilé dans un workspace, charger également son fichier `install/setup.bash` ou `install/setup.zsh`.

Dans le terminal destiné à AUTOLANDER :

```bash
poetry run python -c 'import rclpy; from sensor_msgs.msg import Image; print("Imports ROS 2 OK")'
ros2 pkg prefix ros_gz_bridge
```

Ces vérifications doivent réussir dans l’environnement qui exécutera le projet. Un import fonctionnel dans le Python système ne prouve pas qu’il fonctionne dans Poetry. Pour les binaires ROS 2 précompilés, utiliser le Python système correspondant à leur compilation, comme indiqué dans le [guide Python de ROS 2](https://github.com/ros2/ros2_documentation/blob/jazzy/source/How-To-Guides/Using-Python-Packages.rst). La procédure complète et les références d’installation externes figurent dans [Simulation](Simulation.md).

## Vérifier l’installation sans matériel

```bash
poetry run python -c 'import cv2, numpy, pymavlink, aiohttp, aiortc; print("OpenCV", cv2.__version__); print("ArUco", hasattr(cv2, "aruco"))'
poetry run precision_landing --help
poetry run calibrate_camera --help
PYTHONPATH=src poetry run python -m pytest -q
```

Les aides n’ouvrent pas la caméra et ne se connectent pas au contrôleur. Les tests utilisent des doublures pour les services matériels. Si les commandes installées sont introuvables, les modules peuvent être lancés depuis les sources :

```bash
PYTHONPATH=src poetry run python -m ui.precision_landing_cli --help
PYTHONPATH=src poetry run python -m ui.camera_calibration_cli --help
```

Ne pas confondre un test d’import, un test unitaire et une validation d’atterrissage : chacun vérifie une partie différente du système.
