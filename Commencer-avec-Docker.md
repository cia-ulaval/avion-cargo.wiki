# Environnement de développement Docker

L'environnement Docker du projet permet d'installer les dépendances nécessaires pour démarrer la simulation plus facilement si votre OS n'est pas exactement Ubuntu 24.04 (LTS). 

Pour lancer un essai avec les fichiers Compose du projet, commencez par le [tableau des scénarios de simulation](Scenarios-de-simulation). Il indique le fichier à sélectionner avant de [préparer Docker](Scenarios-de-simulation#préparer-docker).

## Prérequis

Sur le Linux host :

-   Docker
-   X11

## Construire et démarrer le docker container

Exécutez ça depuis le dossier root d’autolander. Le build peut prendre un certain temps :

```bash
docker compose build
docker compose up -d
docker compose ps
```

Pour voir les startup logs du container :

```bash
docker compose logs -f dev
```

Pour ouvrir un shell dans le container :

```bash
docker compose exec dev bash
```

### Environnement avec NVidia

Si vous avez un NVidia GPU, vous pouvez lancer le container avec cette configuration :

```bash
docker compose -f compose.yaml -f compose-nvidia.yaml up -d
```

Utilisez plutôt ça si vous avez besoin du prime offloading et de l’implémentation GLX d'NVidia (incompatible avec WSLg) :

```
docker compose -f compose.yaml -f compose-nvidia-prime.yaml up -d
```

Les deux options nécessitent l’installation de [NVidia Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). Si le toolkit n’est pas encore installé, `compose up` va throw `unknown or invalid runtime name: nvidia`.

## X11 forwarding

Avant de lancer quoi que ce soit dans le container, lancez le X11 listener sur l’**host** qui détient la session graphique :

```bash
chmod +x scripts/listen-x11.sh
./scripts/listen-x11.sh
```

Le script transfère le port TCP 6000 vers le socket X11 de l’hôte. Ça utilise `/tmp/.X11-unix/X1` par défaut. Gardez le terminal ouvert pendant l’utilisation des applications graphiques. Vous pouvez arrêter le listener avec `Ctrl+C`.

Si votre session graphique utilise un autre socket, passez explicitement son path :

```bash
./scripts/listen-x11.sh /tmp/.X11-unix/X0
```

Le script autorise les clients X locaux avec `xhost +local:`.

## Lancer la simulation

### One-liner pour lancer la simulation

Depuis la root du repo :

```bash
chmod +x scripts/launch-simulation.sh
./scripts/launch-simulation.sh
```

Ça démarre le container s'il n'est pas déjà en train de rouler, ça lance `avion-sitl` directement dans le terminal et ça lance des processus en arrière-plan :

1. `avion-autolander`
2. `avion-gazebo`
3. `avion-image-bridge`

Chaque processus écrit ses logs dans un fichier différent sous `logs/simulation/<timestamp>/`, à l’exception de `avion-sitl`, qui garde le contrôle du terminal et qui vous permet d’envoyer des commandes.

### Ouvrir le Web UI d’Autolander

Lorsque les services de simulation sont en cours d’exécution, ouvrez <http://127.0.0.1:8085/>.

À l’intérieur du container, `avion-web-proxy` transfère le trafic d'Autolander de `0.0.0.0:8086` vers `127.0.0.1:8085`. 

## Configurer la simulation

La simulation peut être configurée à l’aide de variables d’environnement.

| Description | Variable | Valeur par défaut |
|---|---|---|
| Fichier du monde Gazebo à loader. | `AVION_WORLD` | `/workspace/avion-cargo/simulation/worlds/iris_runway_aruco.sdf` |
| Type de véhicule ArduPilot. | `AVION_SITL_VEHICLE` | `ArduCopter` |
| Configuration du format utilisé par SITL. | `AVION_SITL_FRAME` | `JSON` |
| Fichier de paramètres SITL supplémentaire. Définissez une string vide pour le désactiver. | `AVION_SITL_PARAM_FILE` | `/workspace/avion-cargo/simulation/config/gazebo-iris-gimbal.parm` |
| Topic d’image de la caméra Gazebo broadcasté à ROS 2. | `AVION_IMAGE_TOPIC` | `/world/iris_runway/model/iris_with_gimbal/model/gimbal/link/pitch_link/sensor/camera/image` |
| Fichier de configuration d’Autolander, relatif à la root du repo (sauf si c'est un chemin absolu). | `AVION_AUTOLANDER_CONFIG` | `simulation/config/autolanding_config.json` |

Définissez les variables dans votre propre fichier de configuration YAML, sous `services:dev:environment:`, et utilisez ce fichier lors de l’exécution de `compose up` pour modifier leurs valeurs dans le container :

```yaml
services:
  dev:
    environment:
      AVION_WORLD: /workspace/avion-cargo/simulation/worlds/my_world.sdf
      AVION_SITL_PARAM_FILE: /workspace/avion-cargo/simulation/config/my_params.parm
      AVION_AUTOLANDER_CONFIG: simulation/config/my_config.json
```

### Lancer manuellement les services pour la simulation

Si vous voulez lancer les services manuellement, assurez-vous d’abord que le container roule avec un `compose up`. 

Exécutez chaque commande dans son propre terminal sur l'host, depuis la root du repo :

```bash
docker compose exec dev avion-autolander
```

```bash
docker compose exec dev avion-sitl
```

```bash
docker compose exec dev avion-gazebo
```

```bash
docker compose exec dev avion-image-bridge
```

## Arrêter la simulation et le container

Si vous utilisez `launch-simulation.sh`, juste à faire `Ctrl+C` dans le terminal.  
Sinon, faites `ctrl+C` dans chaque terminal. 

Arrêtez le container avec :

```bash
docker compose down
```