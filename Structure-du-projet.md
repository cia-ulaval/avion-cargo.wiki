# Structure du projet

[Accueil](Home) · [Annexes](Annexes) · [Comment commencer ?](Comment-commencer-%3F) · [Commandes pour développeurs](Commandes-pour-developpeurs)

Cette page explique où se trouvent les éléments du projet et comment ils travaillent ensemble. Pour utiliser Autolander, les deux commandes à connaître sont `calibrate_camera` et `precision_landing`. Pour modifier le logiciel, le point de départ est le dossier `src/`.

## Se repérer dans les fichiers

Le [dépôt de l’application](https://github.com/cia-ulaval/avion-cargo) contient le code et ses tests. Le wiki est un dépôt séparé, `avion-cargo.wiki.git` ; il n’y a pas de dossier `docs/` dans l’application actuelle.

```text
autolander/
├── pyproject.toml, poetry.lock      # Dépendances et commandes Poetry
├── poetry.toml                     # Réglages locaux de Poetry
├── landing_config.json             # Exemple Raspberry Pi / liaison série
├── autolanding_config.json         # Exemple caméra / liaison UDP
├── calibration_results/            # Calibration fournie à titre de référence
├── src/
│   ├── composition.py              # Assemblage des composants
│   ├── domain/                     # Modèles et interfaces communes
│   ├── application/                # Déroulement des opérations
│   ├── infrastructure/
│   │   ├── camera/                 # Caméras OpenCV et Picamera2
│   │   ├── vision/                 # Détection, calibration, position, annotations
│   │   ├── communication/          # MAVLink et serveur WebRTC
│   │   └── persistence/            # Lecture JSON, chargement et sauvegarde calibration
│   ├── simulation/                 # Réception des images ROS 2
│   ├── ui/                         # Commandes du terminal et rapport de calibration
│   ├── utils/validators/           # Vérification de la configuration
│   └── assets/                     # Interface web : HTML, CSS et JavaScript
├── tests/                          # Tests Python et JavaScript
├── scripts/, script.py             # Outils de maintenance
└── assets/img/                     # Images de présentation du projet
```

Les exemples JSON et la calibration fournie doivent être adaptés à votre caméra, votre cible et votre liaison. Leur structure est décrite dans les [Annexes](Annexes).

## Les rôles dans le code

| Élément | Son rôle |
| --- | --- |
| `domain/` | Définir les données communes : position 3D, calibration, cible, état du drone et montage de la caméra. Décrire ce qu’une caméra, un détecteur ou un diffuseur doit savoir faire. |
| `application/` | Organiser la calibration, le suivi de la cible et la publication des positions. |
| `infrastructure/` | Réaliser ces opérations avec les bibliothèques et périphériques concrets : OpenCV, Picamera2, MAVLink, WebRTC et fichiers. |
| `simulation/` | Fournir une caméra qui reçoit des images ROS 2 à la place d’une caméra physique. |
| `ui/` | Lire les arguments des commandes et présenter les résultats dans le terminal. |
| `composition.py` | Choisir les composants selon la configuration et les relier aux services de l’application. |

Cette séparation permet, par exemple, de remplacer la caméra physique par celle de Gazebo tout en conservant le même suivi ArUco. Le domaine ne dépend pas des couches externes, et les services d’application ne choisissent pas directement leurs adaptateurs. Les tests d’architecture vérifient ces règles.

## Du démarrage à la position de la cible

Lorsque vous lancez `poetry run precision_landing votre-config.json` :

1. La commande vérifie le JSON et résout le chemin du fichier de calibration relativement à ce JSON.
2. `composition.py` charge la calibration et prépare la caméra, le détecteur, le connecteur MAVLink et le serveur web. L’option `--gz-simulation` choisit la caméra ROS 2 ; sinon, `camera.use_picamera` départage Picamera2 et OpenCV.
3. Le logiciel ouvre la liaison MAVLink et attend un heartbeat provenant du contrôleur de vol.
4. La caméra démarre. Le suivi vérifie que la résolution reçue correspond à celle de la calibration, cherche le marqueur demandé et estime sa position à partir de sa taille réelle.
5. Le montage décrit dans `camera.mount` transforme les coordonnées de la caméra en coordonnées du véhicule : avant, droite, bas.
6. Une position récente est transmise dans un message `LANDING_TARGET` lorsque la liaison au contrôleur est active. La vidéo annotée et la télémétrie restent consultables dans le navigateur.

```mermaid
flowchart TD
    J[Configuration JSON et calibration] --> C[composition.py]
    C --> T[TrackingService]
    I[Caméra OpenCV, Picamera2 ou ROS 2] --> T
    T --> D[Détection ArUco et estimation de position]
    D --> M[Transformation caméra vers véhicule]
    M --> B[Dernière position horodatée]
    D --> V[Dernière image annotée]
    B --> A[DroneAutolandingService]
    A -->|LANDING_TARGET| F[Contrôleur de vol]
    F -->|État du véhicule| A
    A --> W[Serveur WebRTC]
    V --> W
    W --> N[Navigateur]
```

Le service ne sélectionne aucun mode de vol et ne déclenche ni armement ni atterrissage. Il continue à chercher la cible lorsqu’elle sort du champ ; la conduite du vol reste du côté du contrôleur et du pilote.

## Ce qui tourne en parallèle

Le service d’atterrissage maintient une tâche de suivi, une tâche de télémétrie et une tâche de diffusion web. La boucle principale lit l’état MAVLink et publie les positions.

| Réglage | Ce qu’il influence |
| --- | --- |
| `camera.fps` | Cadence demandée à la caméra ; le suivi et la publication visent la cadence annoncée par l’adaptateur. Le débit réel dépend aussi du matériel et des calculs. |
| `streaming.video.fps` | Cadence demandée au flux vidéo du navigateur. |
| `streaming.data.dps` | Cadence d’envoi des données au navigateur, indépendante de la vidéo. |

Les buffers conservent la dernière image, les dernières positions et l’état du contrôleur, plutôt qu’un historique complet. Les images et positions expirent après une seconde dans l’assemblage actuel. Une cible absente efface la position disponible ; un heartbeat trop ancien rend la liaison inactive après trois secondes. Cela évite de continuer à publier une ancienne mesure, mais ne décide pas du comportement du drone face à cette perte.

Les erreurs des tâches sont remontées à la boucle principale. La commande assure le nettoyage dans un bloc `finally`, y compris après `Ctrl+C` ou `SIGTERM` : demande d’arrêt des tâches, fermeture de la caméra, du serveur et de MAVLink. L’arrêt attend au maximum cinq secondes pour les ressources du service et signale un dépassement. Aucune détection de fin d’atterrissage n’arrête automatiquement le programme.

## Comment fonctionne la calibration

`calibrate_camera` assemble trois composants :

1. `LiveFrameCollector` montre la caméra et collecte les vues choisies au clavier. Les images restent en mémoire pendant la session.
2. `OpenCVGridBoardCameraCalibrationEngine` retrouve les marqueurs de la mire et calcule la matrice de caméra et la distorsion avec OpenCV.
3. `CalibrationRepository` enregistre un fichier NPZ contenant les résultats et les informations du rapport. Il sait aussi charger le format YAML décrit dans les Annexes.

Le moteur exige au moins six vues distinctes exploitables, avec au moins quatre marqueurs de la mire par vue. Le guide [Calibration de la caméra](Calibration-camera) explique comment obtenir des vues suffisamment variées et interpréter l’erreur de reprojection.

## Où regarder pour une modification

| Besoin | Fichiers à explorer dans `src/` |
| --- | --- |
| Ajouter un réglage | `utils/validators/configuration_validator.py`, `infrastructure/persistence/configuration_models.py`, `infrastructure/persistence/autolander_configuration_reader.py`, puis `composition.py` |
| Changer la détection ou le calcul de position | `infrastructure/vision/opencv_aruco_detector.py`, `opencv_pose_estimator.py`, puis `application/tracking_service.py` |
| Comprendre l’orientation de la caméra | `domain/camera_mount.py` |
| Travailler sur MAVLink | `infrastructure/communication/mavlink/` |
| Modifier l’affichage web | `assets/index.html`, `assets/static/` et `infrastructure/communication/webrtc_content_streamer.py` |
| Modifier la réception des images simulées | `simulation/gazebo_camera.py` |
| Modifier les options des commandes | `ui/camera_calibration_cli.py` et `ui/precision_landing_cli.py` |

Les modules Python sont importés sous les noms `domain`, `application`, `infrastructure`, etc. Le dossier `src/` est leur racine, même si le projet installé s’appelle `autolander`.

Les tests suivent principalement la même organisation dans `tests/`. Ils couvrent notamment les configurations, la calibration, les repères de coordonnées, les messages MAVLink, le cycle de vie des services et l’interface web. Des tests locaux ne prouvent pas que le câblage, la caméra ou les réglages de vol du montage réel sont corrects.

Le dépôt ne fournit pas de monde Gazebo avec une cible prête à l’emploi, de service systemd pour le Pi, ni de planificateur de mission. Les guides [Simulation](Simulation) et [Utilisation réelle](Utilisation-reelle) expliquent les éléments à préparer autour de l’application.
