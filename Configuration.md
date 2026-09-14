# Configuration

[Accueil](Home.md) · [Exemples](examples/README.md) · [Calibration](Calibration-camera.md) · [MAVLink](MAVLink-ArduPilot.md)

## Lecture et validation

`precision_landing` attend le chemin d’un fichier JSON existant. Le [validateur](../src/utils/validators/configuration_validator.py) contrôle sa structure, puis le [lecteur](../src/infrastructure/persistence/autolander_configuration_reader.py) construit les objets utilisés par l’application.

Les quatre sections `camera`, `vision`, `streaming` et `drone_connection` sont obligatoires. Les clés supplémentaires sont refusées à la racine et dans les objets contrôlés, sauf à l’intérieur de `camera.gz_simulation`, où seules les exigences sur `topic_name` sont actuellement vérifiées.

## Caméra

| Champ | Type / contrainte | Effet réel |
| --- | --- | --- |
| `camera.id` | Entier ≥ 0 | Index de capture OpenCV ; ignoré par Picamera2 et Gazebo |
| `camera.use_picamera` | Booléen JSON | `true` : Picamera2 ; `false` : OpenCV, sauf présence du drapeau de simulation |
| `camera.fps` | Entier de 1 à 240 | Cadence demandée à la caméra réelle ; le pilote peut la limiter |
| `camera.calibration_filepath` | Chaîne | Fichier existant `.npz` ou YAML OpenCV ; chemin relatif au dossier du JSON |
| `camera.gz_simulation.topic_name` | Chaîne non vide | Topic **ROS 2** d’images utilisé avec `--gz-simulation` |

`gz_simulation` et son topic sont obligatoires même en réel. Une valeur comme `/unused/camera/image` convient alors : elle n’est pas consultée par l’adaptateur réel.

Le validateur tolère `calibration_filepath: ""`, mais la CLI tente toujours de charger une calibration et échoue sans fichier. Fournir une calibration aussi en simulation. L’existence du fichier ne garantit pas que son contenu soit lisible ou physiquement adapté.

La résolution utilisée en atterrissage réel vient de la calibration. `width` et `height` ne sont pas des clés JSON acceptées. En simulation, la résolution vient des messages ROS 2 : le logiciel ne redimensionne pas les images pour les faire correspondre à la calibration.

## Cible ArUco

| Champ | Type / contrainte | Signification |
| --- | --- | --- |
| `vision.targeted_marker.length` | Nombre strictement positif et fini à la construction de la cible | Longueur du côté du marqueur en mètres |
| `vision.targeted_marker.id` | Entier ≥ 0 | Identifiant exact à suivre |
| `vision.targeted_marker.aruco_dictionary` | Entier de 0 à 16 | Identifiant OpenCV du dictionnaire de détection |

Mesurer le carré du marqueur, bordure noire comprise, sans ajouter la marge blanche du support. Le dictionnaire et l’identifiant doivent correspondre au motif imprimé ou placé dans Gazebo. La taille fixe l’échelle métrique de la pose. Voir la [description officielle des marqueurs OpenCV](https://docs.opencv.org/4.13.0/d5/dae/tutorial_aruco_detection.html).

Le JSON ne permet pas `id: null` pour suivre n’importe quel marqueur, bien que le modèle Python accepte `None` pour d’autres usages, notamment la calibration. Le validateur ne contrôle pas que l’ID existe dans le dictionnaire : le vérifier à la création du motif.

### Identifiants OpenCV pour le suivi

| Grille | 50 marqueurs | 100 marqueurs | 250 marqueurs | 1 000 marqueurs |
| --- | --- | --- | --- | --- |
| 4 × 4 | 0 | 1 | 2 | 3 |
| 5 × 5 | 4 | 5 | 6 | 7 |
| 6 × 6 | 8 | 9 | 10 | 11 |
| 7 × 7 | 12 | 13 | 14 | 15 |

`16` correspond à `DICT_ARUCO_ORIGINAL` (1 024 marqueurs). Ces valeurs sont transmises directement à OpenCV par le [détecteur](../src/infrastructure/vision/opencv_aruco_detector.py). **La CLI de calibration possède une correspondance interne différente : lire sa [limitation de dictionnaires](Calibration-camera.md#dictionnaires-et-limitation-actuelle).**

## Streaming

| Champ | Type / contrainte | Effet réel |
| --- | --- | --- |
| `streaming.port` | Entier de 1 à 65 535 | Port HTTP de l’interface et de la négociation WebRTC |
| `streaming.data.dps` | Entier de 1 à 240 | Lu et validé, mais non utilisé par la boucle de télémétrie |
| `streaming.video.fps` | Entier de 1 à 240 | Cadence cible du flux vidéo ; ne garantit pas le débit observé |

Le serveur écoute sur `0.0.0.0`, valeur fixée dans la CLI. Le navigateur utilise l’adresse réelle de la machine, par exemple `http://127.0.0.1:8085` en local. La cadence de tracking et de télémétrie est calculée à partir de `camera.get_fps()` ; avec l’adaptateur Gazebo construit par la CLI, elle est fixée à 10 Hz par défaut.

## Connexion au contrôleur

| Champ | Type / contrainte | Série | UDP |
| --- | --- | --- | --- |
| `use_serial` | Booléen | `true` | `false` |
| `address` | Chaîne non vide | Chemin absolu, par exemple `/dev/serial0` | Adresse locale d’écoute, par exemple `127.0.0.1` |
| `port` | `null` ou entier de 1 à 65 535 | **Doit être `null`** | **Obligatoire** |
| `baud_rate` | Entier > 0 | Débit série, par exemple `921600` | Obligatoire dans le JSON mais ignoré par le connecteur UDP |

Le connecteur réseau construit `udp:adresse:port`. Il n’existe pas de sélecteur TCP dans cette configuration. SITL ou le routeur MAVLink doit envoyer ses messages vers cette adresse et ce port d’écoute. Pour plusieurs consommateurs, prévoir des sorties distinctes.

## Exemples fournis dans le wiki

| Fichier | Utilisation |
| --- | --- |
| [raspberry-pi.json](examples/raspberry-pi.json) | Caméra Picamera2 et liaison série `/dev/serial0` |
| [webcam-sitl.json](examples/webcam-sitl.json) | Webcam réelle et contrôleur SITL par UDP |
| [gazebo-sitl.json](examples/gazebo-sitl.json) | Images ROS 2 et contrôleur SITL par UDP |

Les exemples reprennent le marqueur ID `29`, dictionnaire `16`, côté `0.896 m` des fichiers existants. Ils pointent vers la calibration fournie pour que leur structure puisse être vérifiée. **Remplacer ce fichier par la calibration de la caméra réellement utilisée, tout particulièrement pour Gazebo.**

Le chemin `../../calibration_results/pi_camera_calibration.yaml` est correct depuis `docs/examples`. Si le JSON est déplacé à la racine, il devient `calibration_results/pi_camera_calibration.yaml`.

Les fichiers historiques [landing_config.json](../landing_config.json) et [autolanding_config.json](../autolanding_config.json) contiennent des chemins absolus propres à une machine. Le premier associe également `use_serial: true` à une adresse IP et un port réseau : cette combinaison est refusée par le validateur.

## Vérifier un fichier sans connecter de matériel

Adapter uniquement la valeur de `config_path` :

```bash
PYTHONPATH=src poetry run python - <<'PY'
from pathlib import Path
from infrastructure.persistence.autolander_configuration_reader import AutolanderConfigurationReader
from infrastructure.persistence.calibration_repository import CalibrationRepository

config_path = Path("docs/examples/webcam-sitl.json")
config = AutolanderConfigurationReader(config_path).read()
calibration = (
    CalibrationRepository()
    .set_calibration_filepath(config.camera_config.calibration_filepath)
    .load_calibration_data()
)
print("Configuration valide")
print("Calibration :", config.camera_config.calibration_filepath)
print("Résolution :", calibration.camera_width, calibration.camera_height)
PY
```

Ce contrôle valide la structure et le chargement de la calibration. Il ne teste ni le périphérique série, ni la caméra, ni la justesse des mesures.
