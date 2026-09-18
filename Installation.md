# Installation

Cette page vous accompagne jusqu'à une installation d'AUTOLANDER prête à être configurée. Vous pouvez commencer sur un ordinateur, avec une webcam ou un simulateur, puis préparer le Raspberry Pi destiné au drone.

Le développement se fait actuellement sous **Ubuntu** et la plateforme embarquée visée est **Raspberry Pi OS**. L'installation sous Windows n'a pas été validée par le projet : nous ne disposons pas encore d'un retour fiable sur les difficultés propres à ce système. Les commandes ci-dessous sont des commandes Linux.

## Ce qu'il vous faut

Pour installer le logiciel, prévoyez une connexion Internet, Git, **Python 3.11 à 3.13** et **Poetry 2.1.3 ou plus récent**. Poetry installe les bibliothèques Python du projet dans un environnement séparé. Un navigateur permet ensuite d'afficher la vidéo et la télémétrie.

| Votre objectif | À prévoir en plus |
| --- | --- |
| Découvrir le logiciel avec une webcam | Une caméra reconnue sous Linux et un contrôleur ArduPilot simulé avec SITL |
| Simuler la caméra et le véhicule | ArduPilot SITL, Gazebo, son plugin ArduPilot, ROS 2 et un pont d'images ; voir [Simulation](Simulation) |
| Utiliser une caméra CSI sur le Pi | La caméra, sa nappe adaptée au Pi et la pile système Picamera2/libcamera |
| Calibrer une caméra | Une mire imprimée et une session graphique pour la capture interactive |
| Préparer l'utilisation en vol | Le Pi, le contrôleur de vol et leurs liaisons décrites dans [Utilisation réelle](Utilisation-reelle) |

L'installation du logiciel et l'affichage de ses aides ne nécessitent pas de matériel. Le lancement de `precision_landing`, lui, attend une liaison MAVLink avec un contrôleur réel ou simulé.

## 1. Préparer Ubuntu ou Raspberry Pi OS

Dans un terminal :

```bash
sudo apt update
sudo apt install git python3 python3-venv python3-dev pipx build-essential pkg-config libgl1 libglib2.0-0
python3 --version
```

`python3-venv` sert à isoler les dépendances, les outils de compilation servent aux paquets qui n'ont pas de binaire disponible, et les bibliothèques graphiques permettent notamment de charger OpenCV. Cela ne remplace pas une session graphique pour la calibration interactive.

Vérifiez la version affichée avant de continuer. Le Python fourni par certaines éditions d'Ubuntu ou de Raspberry Pi OS peut sortir de la plage 3.11–3.13. Sur une nouvelle machine, choisissez une édition dont le Python système convient. Sur une installation existante, vous pouvez utiliser un autre interpréteur compatible pour AUTOLANDER, sans remplacer le Python du système. Avec Picamera2 ou ROS 2, conservez toutefois le Python correspondant à leurs bibliothèques système ; les sections suivantes expliquent ce point.

## 2. Installer Poetry

```bash
pipx install 'poetry>=2.1.3'
pipx ensurepath
```

Rouvrez le terminal, puis vérifiez :

```bash
poetry --version
```

Si Poetry est déjà installé par pipx mais trop ancien, utilisez `pipx upgrade poetry`. Cette méthode suit le [guide d'installation de Poetry](https://python-poetry.org/docs/#installation) et garde Poetry séparé des dépendances d'AUTOLANDER.

## 3. Récupérer le projet

Les exemples du wiki utilisent `~/autolander` comme dossier de travail :

```bash
cd ~
git clone https://github.com/cia-ulaval/avion-cargo.git autolander
cd ~/autolander
```

Si vous avez déjà le dépôt, ouvrez simplement son dossier. Toutes les commandes `poetry` de cette page se lancent à sa racine, là où se trouvent `pyproject.toml` et `poetry.lock`.

## 4. Installer les dépendances Python

### Sur Ubuntu, avec une webcam ou pour les premiers essais

```bash
cd ~/autolander
poetry env use python3
poetry install
poetry env info --path
```

Le projet demande un environnement `.venv` dans son dossier. Si le chemin affiché pointe vers un autre projet, quittez d'abord l'environnement virtuel déjà actif, puis recommencez. Poetry peut réutiliser un environnement activé dans le terminal ; voir sa [gestion des environnements](https://python-poetry.org/docs/managing-environments/).

`poetry install` installe les dépendances principales : vision OpenCV/ArUco, calcul numérique, MAVLink, communication série et diffusion web. Les versions sont fixées par `poetry.lock` ; conservez ce fichier pour reproduire l'installation.

Pour travailler sur le code et exécuter les tests, ajoutez les outils de développement :

```bash
poetry install --with dev
```

Les groupes `dev` et `raspberry-pi` sont **optionnels**. Picamera2 n'est donc pas installé par défaut sur l'ordinateur. Le projet n'a pas de groupe Poetry `simulation` : ROS 2 et Gazebo s'installent séparément.

### Sur Raspberry Pi OS, avec une caméra CSI

Picamera2 s'appuie sur libcamera, fourni par le système. Raspberry Pi recommande de l'installer avec `apt` pour garder des versions compatibles de ces deux composants. Voir les [instructions officielles de Picamera2](https://github.com/raspberrypi/picamera2#installation).

```bash
sudo apt update
sudo apt install python3-picamera2
/usr/bin/python3 --version
```

Vérifiez que le Python système est dans la plage 3.11–3.13. Pour une **première installation**, avant la création de `.venv`, rendez les paquets système visibles dans cet environnement :

```bash
cd ~/autolander
/usr/bin/python3 -m venv --system-site-packages .venv
poetry env use .venv/bin/python
poetry install --with raspberry-pi
poetry run python -c 'from picamera2 import Picamera2; print("Picamera2 disponible")'
```

Le groupe `raspberry-pi` demande Picamera2 `>=0.3.33,<0.4.0`. Une version système trop ancienne ou des extensions compilées incompatibles avec les bibliothèques de l'environnement peuvent encore empêcher l'installation ou l'import. Dans ce cas, relevez l'erreur complète et les versions installées ; `poetry install` ne répare pas la pile libcamera du système.

Si `.venv` existe déjà, vérifiez son interpréteur et l'option `include-system-site-packages` dans `.venv/pyvenv.cfg`. Si vous devez le recréer, conservez vos fichiers de configuration et de calibration, puis mettez cet ancien environnement de côté avant de reprendre la procédure. N'utilisez pas `sudo poetry install`.

Vous pouvez ensuite vérifier la détection de la caméra et préparer la liaison au contrôleur avec [Utilisation réelle](Utilisation-reelle).

### Pour ROS 2 et Gazebo

Suivez [Simulation](Simulation) pour installer ces outils et charger ROS 2 dans les terminaux concernés. Les bibliothèques `rclpy` et `sensor_msgs` viennent de ROS 2, pas de Poetry.

Les paquets ROS 2 précompilés exigent un interpréteur compatible avec celui utilisé pour les compiler. C'est pourquoi le parcours proposé utilise Ubuntu 24.04, ROS 2 Jazzy et le Python système 3.12. Cette exigence est expliquée dans le [guide Python de ROS 2](https://github.com/ros2/ros2_documentation/blob/jazzy/source/How-To-Guides/Using-Python-Packages.rst). Installer un autre Python dans Poetry ne suffit pas à rendre les paquets ROS utilisables.

## 5. Vérifier l'installation

Ces commandes vérifient les dépendances et les deux points d'entrée, sans ouvrir de caméra ni contacter de drone :

```bash
cd ~/autolander
poetry run python -c 'import cv2, numpy, pymavlink, aiohttp, aiortc; print("OpenCV :", cv2.__version__); print("ArUco disponible :", hasattr(cv2, "aruco"))'
poetry run precision_landing --help
poetry run calibrate_camera --help
```

L'indication `ArUco disponible` doit être `True`, et les deux dernières commandes doivent afficher leur aide. Avec le groupe `dev`, vous pouvez aussi lancer les tests du projet :

```bash
poetry run python -m pytest -q
```

Un test logiciel réussi confirme le fonctionnement des éléments testés ; les essais caméra, simulation et matériel restent les étapes suivantes.

## Si quelque chose bloque

| Message ou symptôme | Première vérification |
| --- | --- |
| Version de Python refusée | Comparez `python3 --version` et `poetry run python --version` à la plage 3.11–3.13 |
| `poetry: command not found` | Rouvrez le terminal après `pipx ensurepath` |
| Erreur mentionnant `libGL.so.1` | Vérifiez l'installation de `libgl1` |
| Erreur de compilation d'une dépendance | Relevez le paquet et la bibliothèque demandée ; les dépendances système varient selon l'architecture et les binaires disponibles |
| `No module named libcamera` ou `picamera2` | Sur le Pi, vérifiez les paquets système, le Python utilisé et leur visibilité dans `.venv` |
| `No module named rclpy` | Chargez ROS 2 dans le terminal et vérifiez la compatibilité du Python de Poetry |
| La calibration ne peut pas ouvrir sa fenêtre | Utilisez une session graphique ; une simple connexion SSH sans affichage ne suffit pas |

Pour la suite, choisissez [Simulation](Simulation) ou [Utilisation réelle](Utilisation-reelle). La [calibration de la caméra](Calibration-camera) et les [Annexes](Annexes) vous aideront à préparer les fichiers nécessaires au premier lancement.
