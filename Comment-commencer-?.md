# Comment commencer ?

Cette page vous accompagne au travers des différentes installations à effectuer, jusqu'à la prise en main d'Autolander pour son développement et pour son utilisation.

> [!DISCLAIMER] Disclaimer
> 1. Le développement d'Autolander a été réalisé sur Ubuntu 24.04.4 LTS (aka Ubuntu Noble). Il est possible que certaines étapes diffèrent légèrement sur les autres distributions Linux/Unix-like.
> 2. Toutes les étapes qui vont suivre n'ont jamais été faites sur Windows ; nous ne sommes donc pas au courant des difficultés propres à ce système. Néanmoins, les liens vers les documentations officielles des outils et dépendances utilisés sont fournis. Si nécessaire, vous pouvez vous y référer.
> 3. Ce logiciel a été développé pour être embarqué sur un Raspberry Pi 4 Model B et Raspberry Pi 4 Compute. Nous savons qu'il fonctionne tout de même sur un Raspberry Pi 3 Model B.
> 4. Toutes les commandes qui vont suivre sont des commandes Linux.

## Ce qu'il vous faut selon vos objectifs

Pour commencer, il vous faut une connexion Internet et un terminal. Nous allons installer Git, **Python 3.11 à 3.13** et **Poetry 2.1.3 ou plus récent**. Prévoyez aussi un navigateur pour afficher la vidéo et la télémétrie.

| Votre objectif                         | À prévoir en plus                                                                                   |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Découvrir le logiciel avec une webcam | Une caméra reconnue sous Linux et un contrôleur ArduPilot simulé avec SITL                         |
| Simuler la caméra et le véhicule     | ArduPilot SITL, Gazebo, son plugin ArduPilot, ROS 2 et un pont d'images                               |
| Utiliser une caméra CSI sur le Pi     | La caméra, sa nappe adaptée au Pi et la pile système Picamera2/libcamera                           |
| Calibrer une caméra                   | Une mire imprimée et une session graphique pour la capture interactive                               |
| Préparer l'utilisation en vol         | Le Pi, le contrôleur de vol et leurs liaisons décrites dans[Utilisation réelle](Utilisation-reelle) |

L'installation du logiciel et l'affichage de ses aides ne nécessitent pas de matériel. Le lancement de `precision_landing`, lui, attend une liaison MAVLink avec un contrôleur réel ou simulé.

## Installations

Suivez les installations des prérequis, puis l'installation d'Autolander. Si vous souhaitez faire de la simulation, poursuivez avec la troisième section.

### Installations des prérequis pour Autolander

#### 1. Préparer Ubuntu ou Raspberry Pi OS

Dans un terminal :

```bash
sudo apt update
sudo apt install git python3 python3-venv python3-dev pipx build-essential pkg-config libgl1 libglib2.0-0
python3 --version
```

`python3-venv` sert à isoler les dépendances, les outils de compilation servent aux paquets qui n'ont pas de binaire disponible, et les bibliothèques graphiques permettent notamment de charger OpenCV. Cela ne remplace pas une session graphique pour la calibration interactive.

Vérifiez la version affichée avant de continuer. Le Python fourni par certaines éditions d'Ubuntu ou de Raspberry Pi OS peut sortir de la plage 3.11–3.13. Sur une nouvelle machine, choisissez une édition dont le Python système convient. Sur une installation déjà existante, vous pouvez utiliser un autre interpréteur compatible pour Autolander, sans remplacer le Python du système. Avec Picamera2 ou ROS 2, conservez toutefois le Python correspondant à leurs bibliothèques système ; nous y revenons dans les sections consacrées au Pi et à la simulation.

#### 2. Installer Poetry

```bash
pipx install 'poetry>=2.1.3'
pipx ensurepath
```

Rouvrez le terminal, puis vérifiez :

```bash
poetry --version
```

> ℹ️ Si Poetry est déjà installé par pipx mais qu'il est trop ancien, utilisez `pipx upgrade poetry`. Ceci permettra de le mettre à jour.

#### 3. Installer Picamera2 sur le Pi

> [!NOTE]
> Cette étape se fait sur Raspberry Pi OS. Pour une webcam sur ordinateur ou une caméra virtuelle, vous pouvez passer directement à l'installation d'Autolander.

Picamera2 s'appuie sur libcamera, fourni par le système. Raspberry Pi recommande l'installation avec `apt` pour garder des versions compatibles de ces deux composants. Voir les [instructions officielles de Picamera2](https://github.com/raspberrypi/picamera2#installation).

```bash
sudo apt update
sudo apt install python3-picamera2
/usr/bin/python3 --version
```

Vérifiez que le Python système est dans la plage 3.11–3.13. Nous allons ensuite rendre ces paquets système accessibles à Autolander lors de la création de son environnement Python.

### Installations pour Autolander

#### 1. Récupérer le projet

Les exemples du wiki utilisent `~/autolander` comme dossier de travail :

```bash
cd ~
git clone https://github.com/cia-ulaval/avion-cargo.git autolander
cd ~/autolander
```

Si vous avez déjà le dépôt, ouvrez simplement son dossier. Toutes les commandes `poetry` de cette page se lancent à sa racine, là où se trouvent `pyproject.toml` et `poetry.lock`.

Pour la suite, choisissez la procédure qui correspond à votre machine : ordinateur ou Raspberry Pi avec caméra CSI.

#### 2. Installer Autolander sur ordinateur

Pour les essais avec une webcam ou avec Gazebo sur Ubuntu, utilisez le Python système. Sur Ubuntu 24.04, il s'agit de Python 3.12, également utilisé par ROS 2 Jazzy.

```bash
cd ~/autolander
poetry env use /usr/bin/python3
poetry install
poetry env info --path
```

Le fichier `poetry.toml` du projet demande un environnement `.venv` dans son dossier. Si le chemin affiché pointe vers un autre projet, quittez d'abord l'environnement virtuel déjà actif, puis recommencez. Poetry peut réutiliser un environnement activé dans le terminal ; voir sa [gestion des environnements](https://python-poetry.org/docs/managing-environments/).

`poetry install` installe les dépendances principales : vision OpenCV/ArUco, calcul numérique, MAVLink, communication série et diffusion web. Les versions sont fixées par `poetry.lock` ; conservez ce fichier pour reproduire l'installation.

Pour travailler sur le code et exécuter les tests, ajoutez les outils de développement :

```bash
poetry install --with dev
```

Les groupes `dev` et `raspberry-pi` sont **optionnels**. Picamera2 n'est donc pas installé par défaut sur l'ordinateur. Le projet n'a pas de groupe Poetry `simulation` : ROS 2 et Gazebo s'installent séparément.

#### 3. Installer Autolander sur le Pi avec une caméra CSI

Après l'installation de Picamera2 dans les prérequis, utilisez le Python système du Pi. Pour une **première installation**, avant la création de `.venv`, rendez les paquets système visibles dans cet environnement :

```bash
cd ~/autolander
/usr/bin/python3 -m venv --system-site-packages .venv
poetry env use .venv/bin/python
poetry install --with raspberry-pi
poetry run python -c 'from picamera2 import Picamera2; print("Picamera2 disponible")'
```

Le groupe `raspberry-pi` demande Picamera2 `>=0.3.33,<0.4.0`. Une version système trop ancienne ou des extensions compilées incompatibles avec les bibliothèques de l'environnement peuvent encore empêcher l'installation ou l'import. Dans ce cas, relevez l'erreur complète et les versions installées ; `poetry install` ne répare pas la pile libcamera du système.

Si `.venv` existe déjà, vérifiez son interpréteur et l'option `include-system-site-packages` dans `.venv/pyvenv.cfg`. Si vous devez le recréer, conservez vos fichiers de configuration et de calibration, puis mettez cet ancien environnement de côté avant de reprendre la procédure. N'utilisez pas `sudo poetry install`.

Si vous souhaitez aussi développer sur le Pi, utilisez `poetry install --with raspberry-pi,dev`.

Vous pouvez ensuite vérifier la détection de la caméra et préparer la liaison au contrôleur avec [Utilisation réelle](Utilisation-reelle).

#### 4. Vérifier l'installation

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

### Installations des prérequis pour faire de la simulation

Ces installations se font sur l'ordinateur qui exécutera la simulation. **ArduPilot SITL** fait fonctionner le logiciel du contrôleur de vol sur votre ordinateur. Pour les essais avec une webcam, il suffit en plus d'Autolander. Si vous souhaitez aussi simuler la caméra et le véhicule, installez **ROS 2**, **Gazebo** et le **plugin ArduPilot** en suivant les étapes suivantes.

Nous utilisons ici **Ubuntu 24.04, son Python 3.12, ROS 2 Jazzy et Gazebo Harmonic**. Les commandes de configuration des dépôts ci-dessous concernent Ubuntu Noble. Pour une autre distribution, référez-vous aux documentations officielles indiquées à chaque étape. Cette association suit les [compatibilités ROS/Gazebo](https://gazebosim.org/docs/harmonic/ros_installation/).

#### 1. Installer ArduPilot SITL

Ouvrez un terminal en dehors de l'environnement virtuel d'Autolander. Si vous l'avez activé, quittez-le avec `deactivate`. Récupérez ensuite ArduPilot dans un dossier séparé :

```bash
cd ~
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git ardupilot
cd ~/ardupilot
Tools/environment_install/install-prereqs-ubuntu.sh -y
```

Si vous avez déjà ce dépôt, utilisez son dossier et assurez-vous d'avoir récupéré ses sous-modules avec `git submodule update --init --recursive`.

Le script installe les outils nécessaires, dont **MAVProxy**, le terminal de commande utilisé pour les essais. Suivez les indications affichées à la fin de son exécution. Sous Bash, le [guide de préparation Linux d&#39;ArduPilot](https://ardupilot.org/dev/docs/building-setup-linux.html) indique de recharger le profil avec `source ~/.profile`.

Sur Ubuntu 24.04, le script crée par défaut un environnement Python dans `~/venv-ardupilot`. Dans le terminal qui utilisera SITL, vous pouvez le charger explicitement, sous Bash comme sous Zsh :

```bash
source ~/venv-ardupilot/bin/activate
cd ~/ardupilot
./Tools/autotest/sim_vehicle.py -v ArduCopter -f quad --console --map
```

La première exécution compile le simulateur et peut prendre du temps. Attendez l'ouverture de MAVProxy, puis arrêtez cet essai avec `Ctrl+C` avant de poursuivre. En cas d'erreur, référez-vous au [premier démarrage SITL](https://ardupilot.org/dev/docs/setting-up-sitl-on-linux.html).

Le [script d&#39;installation](https://github.com/ArduPilot/ardupilot/blob/master/Tools/environment_install/install-prereqs-ubuntu.sh) peut également activer cet environnement à l'ouverture d'un terminal. Dans les terminaux réservés à Autolander, quittez-le avec `deactivate` s'il est actif, avant d'utiliser Poetry.

Pour un essai avec une webcam, vous pouvez maintenant passer à [Simulation](Simulation#parcours-1--webcam-et-contrôleur-simulé). Les étapes suivantes concernent la caméra virtuelle.

#### 2. Installer ROS 2 Jazzy

ROS 2 transporte les images de la caméra virtuelle jusqu'à Autolander. Dans un nouveau terminal, vérifiez d'abord que `locale charmap` affiche `UTF-8`. Si c'est déjà le cas, gardez votre locale. Sinon, préparez-en une avant de continuer :

```bash
sudo apt update
sudo apt install locales
sudo locale-gen en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

Ajoutez ensuite le dépôt de paquets ROS 2. Ces commandes suivent l'[installation officielle de ROS 2 Jazzy sur Ubuntu](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) :

```bash
sudo apt update
sudo apt install software-properties-common curl
sudo add-apt-repository universe

ROS_APT_SOURCE_VERSION=$(curl -fsSL https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | python3 -c 'import json, sys; print(json.load(sys.stdin)["tag_name"])')
curl -fL -o /tmp/ros2-apt-source.deb \
  "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.noble_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb

sudo apt update
sudo apt upgrade
sudo apt install ros-jazzy-ros-base ros-jazzy-ros-gz-bridge
```

`ros-jazzy-ros-base` fournit les communications et les commandes ROS 2. Si vous souhaitez aussi les outils graphiques, vous pouvez installer `ros-jazzy-desktop`. Le paquet `ros-jazzy-ros-gz-bridge` fournit le pont qui transmettra les images de Gazebo vers ROS 2.

Dans chaque terminal qui utilise ROS 2, chargez son environnement :

```bash
source /opt/ros/jazzy/setup.bash
```

Sous Zsh, utilisez `source /opt/ros/jazzy/setup.zsh`.

#### 3. Installer Gazebo Harmonic

Gazebo simule la scène, les mouvements du véhicule et sa caméra. Ajoutez son dépôt, puis installez Harmonic en suivant l'[installation officielle de Gazebo](https://gazebosim.org/docs/harmonic/install_ubuntu/) :

```bash
sudo apt install curl gnupg
sudo curl -fL https://packages.osrfoundation.org/gazebo.gpg \
  --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] https://packages.osrfoundation.org/gazebo/ubuntu-stable noble main" \
  | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt update
sudo apt install gz-harmonic
```

Vous pouvez vérifier l'installation en ouvrant un monde de démonstration :

```bash
gz sim -v4 -r shapes.sdf
```

Cette commande demande une session graphique. Fermez le monde de démonstration avant de poursuivre.

#### 4. Installer le plugin ArduPilot pour Gazebo

Le plugin relie la physique de Gazebo au contrôleur simulé. Une fois le dépôt Gazebo configuré, installez les dépendances et compilez le plugin :

```bash
sudo apt install cmake build-essential libgz-sim8-dev rapidjson-dev \
  libopencv-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
  gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl
cd ~
git clone https://github.com/ArduPilot/ardupilot_gazebo.git ardupilot_gazebo
cd ~/ardupilot_gazebo
export GZ_VERSION=harmonic
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build -j2
```

Si vous avez déjà ce dépôt, utilisez son dossier. Dans le terminal qui lancera Gazebo, indiquez où trouver les modèles et le plugin :

```bash
export GZ_SIM_SYSTEM_PLUGIN_PATH="$HOME/ardupilot_gazebo/build:${GZ_SIM_SYSTEM_PLUGIN_PATH:-}"
export GZ_SIM_RESOURCE_PATH="$HOME/ardupilot_gazebo/models:$HOME/ardupilot_gazebo/worlds:${GZ_SIM_RESOURCE_PATH:-}"
```

Ces variables sont à remettre dans chaque nouveau terminal Gazebo. Vous pouvez aussi les conserver dans votre fichier `~/.bashrc` ou `~/.zshrc`, selon votre shell. Le [guide officiel du plugin](https://github.com/ArduPilot/ardupilot_gazebo#installation) détaille sa compilation et sa configuration.

#### 5. Vérifier l'accès à ROS 2 depuis Autolander

Les bibliothèques `rclpy` et `sensor_msgs` viennent de ROS 2. Les paquets précompilés exigent le Python correspondant à leur compilation ; pour ce parcours, utilisez **le Python système 3.12 d'Ubuntu 24.04**. Cette contrainte est expliquée dans le [guide Python de ROS 2](https://github.com/ros2/ros2_documentation/blob/jazzy/source/How-To-Guides/Using-Python-Packages.rst).

Dans le terminal d'Autolander, quittez l'environnement ArduPilot s'il est actif, puis chargez ROS 2 avec le fichier `setup.bash` ou `setup.zsh` indiqué plus haut. Vérifiez ensuite l'environnement du projet :

```bash
cd ~/autolander
poetry env info --path
poetry run python --version
```

Le chemin doit correspondre à `~/autolander/.venv`, et la version à Python 3.12. Dans `.venv/pyvenv.cfg`, vérifiez aussi que `include-system-site-packages = true`. Si cette option vaut `false`, passez-la à `true` pour rendre les dépendances Python installées par `apt` accessibles au projet.

Si votre environnement a été créé avec un autre interpréteur, quittez-le et mettez son dossier de côté avant de le recréer avec les commandes suivantes. Elles conviennent aussi à une première création :

```bash
cd ~/autolander
/usr/bin/python3 -m venv --system-site-packages .venv
poetry env use .venv/bin/python
poetry install
```

Enfin, vérifiez les imports et la présence du pont :

```bash
poetry run python -c 'import rclpy; from sensor_msgs.msg import Image; print("Images ROS 2 disponibles")'
ros2 pkg prefix ros_gz_bridge
```

Vous pouvez maintenant poursuivre avec la préparation de la scène et le lancement des différents outils dans [Simulation](Simulation#parcours-2--caméra-virtuelle-dans-gazebo). Le dépôt fournit l'adaptateur de caméra ROS 2 ; le monde, la cible et la calibration du scénario restent à préparer dans ce guide.

## Prise en main

Une fois les installations terminées, vous pouvez poursuivre selon votre objectif :

- Pour découvrir Autolander avec une webcam et un contrôleur simulé, ou préparer une scène Gazebo, suivez [Simulation](Simulation).
- Pour préparer votre caméra physique et obtenir son fichier de calibration, suivez [Calibration de la caméra](Calibration-camera).
- Pour installer le Pi sur le drone et préparer les premiers essais au banc, suivez [Utilisation réelle](Utilisation-reelle).

Les [Annexes](Annexes) décrivent les fichiers de configuration et de calibration. Pour travailler sur le code, la page [Structure du projet](Structure-du-projet) vous aidera à trouver les différents composants.

## Si quelque chose bloque

| Message ou symptôme                                     | Première vérification                                                                                                                                          |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Version de Python refusée                               | Comparez`python3 --version` et `poetry run python --version` à la plage 3.11–3.13 ; le parcours ROS 2 Jazzy utilise le Python système 3.12 d'Ubuntu 24.04 |
| `poetry: command not found`                            | Rouvrez le terminal après`pipx ensurepath`                                                                                                                    |
| Poetry utilise l'environnement ArduPilot                 | Quittez-le avec`deactivate`, puis vérifiez `poetry env info --path` depuis le dossier d'Autolander                                                          |
| Erreur mentionnant`libGL.so.1`                         | Vérifiez l'installation de`libgl1`                                                                                                                            |
| Erreur de compilation d'une dépendance                  | Relevez le paquet et la bibliothèque demandée ; les dépendances système varient selon l'architecture et les binaires disponibles                             |
| `No module named libcamera` ou `picamera2`           | Sur le Pi, vérifiez les paquets système, le Python utilisé et leur visibilité dans`.venv`                                                                  |
| `No module named rclpy`                                | Chargez ROS 2 dans le terminal et vérifiez le Python utilisé ainsi que`include-system-site-packages` dans `.venv/pyvenv.cfg`                               |
| Paquet ROS 2 ou Gazebo introuvable                       | Vérifiez que le dépôt correspondant a bien été ajouté pour Ubuntu Noble, puis relancez`sudo apt update`                                                  |
| Gazebo ne trouve pas le plugin ou les modèles ArduPilot | Chargez`GZ_SIM_SYSTEM_PLUGIN_PATH` et `GZ_SIM_RESOURCE_PATH` dans le terminal qui lance Gazebo                                                               |
| La calibration ne peut pas ouvrir sa fenêtre            | Utilisez une session graphique ; une simple connexion SSH sans affichage ne suffit pas                                                                           |
