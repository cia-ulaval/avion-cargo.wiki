# Architecture et lecture du code

[Accueil](Home.md) · [Développement](Developpement.md) · [MAVLink](MAVLink-ArduPilot.md)

## Organisation générale

Le projet sépare interfaces de domaine, services d’application, adaptateurs et points d’entrée. Cette organisation facilite le remplacement d’une caméra ou d’un connecteur de drone. Certaines fabriques et certains services importent directement les implémentations d’infrastructure : la séparation n’est donc pas strictement indépendante de tous les frameworks.

```text
autolander/
├── pyproject.toml, poetry.lock, poetry.toml
├── autolanding_config.json, landing_config.json
├── calibration_results/             # Calibration YAML incluse
├── docs/                            # Wiki et exemples
├── scripts/, script.py              # Formatage et nettoyage
├── assets/img/                      # Ressource institutionnelle
├── src/
│   ├── domain/                      # Contrats, modèles et erreurs
│   ├── application/                 # Calibration, suivi, atterrissage
│   ├── infrastructure/
│   │   ├── camera/                  # OpenCV, Picamera2, buffer d’image
│   │   ├── vision/                  # ArUco, calibration, pose, annotations
│   │   ├── communication/           # MAVLink, WebRTC, buffer de statut
│   │   └── persistence/             # Configuration JSON et calibration
│   ├── simulation/                  # Abonnement ROS 2 aux images
│   ├── ui/                          # Commandes Click et assemblage
│   ├── utils/                       # Validation et correspondances
│   └── assets/                      # Interface HTML, CSS et JavaScript
└── tests/                           # Tests unitaires et persistence NPZ
```

Les imports Python utilisent `domain`, `application`, `infrastructure`, etc., avec `src` comme racine. Le nom de distribution est `autolander`, mais les commandes déclarées pointent vers `ui.*`.

## Points d’entrée et assemblage

| Module | Responsabilité |
| --- | --- |
| [precision_landing_cli.py](../src/ui/precision_landing_cli.py) | Lire le JSON, charger la calibration, assembler caméra/drone/suivi/streaming et lancer le service |
| [camera_calibration_cli.py](../src/ui/camera_calibration_cli.py) | Lire les options GridBoard et caméra, lancer la calibration, afficher le rapport |
| [common_functions.py](../src/ui/common_functions.py) | `build_camera` choisit ROS 2, Picamera2 ou OpenCV ; `build_drone` choisit série ou UDP |

Le drapeau Gazebo a priorité sur `use_picamera`. Hors simulation, les dimensions de la calibration prennent priorité sur les dimensions par défaut de `CameraConfiguration`.

## Domaine

| Fichier ou groupe | Rôle |
| --- | --- |
| [models.py](../src/domain/models.py) | `Pose3D`, `CalibrationData`, `TargetedMarker`, `CalibrationReport` et leurs validations |
| [tracking.py](../src/domain/tracking.py) | Statuts de suivi et JSON de la pose |
| [drone.py](../src/domain/drone.py) | Contrat `Drone`, modes et état de télémétrie |
| [camera.py](../src/domain/camera.py) | Ouvrir, fermer et lire une caméra, connaître sa cadence |
| [marker_detector.py](../src/domain/marker_detector.py), [pose_estimator.py](../src/domain/pose_estimator.py) | Détection et estimation métrique |
| [frame_collector.py](../src/domain/frame_collector.py), [camera_calibration_engine.py](../src/domain/camera_calibration_engine.py) | Collecte d’images et calcul de calibration |
| [buffer.py](../src/domain/buffer.py), [content_streamer.py](../src/domain/content_streamer.py) | Contrats de partage et diffusion des données |
| [errors.py](../src/domain/errors.py) | Erreurs de calibration, longueur de marqueur et pose |

`Pose3D` vérifie que ses trois coordonnées sont finies, mais ne contraint pas `z` à être positif. `CalibrationData` vérifie notamment la forme 3 × 3 de `K`, la forme de `D` et les valeurs finies ; cela ne constitue pas une validation complète du modèle optique. `TargetedMarker` contrôle longueur positive et dictionnaire dans `0..16`.

## Chaîne de calibration

Le [CameraCalibrationService](../src/application/camera_calibration_service.py) orchestre :

1. [LiveFrameCollector](../src/infrastructure/vision/live_frame_collector.py) : caméra, détection visuelle, sélection des images au clavier.
2. [OpenCVGridBoardCameraCalibrationEngine](../src/infrastructure/vision/opencv_gridboard_calibration_engine.py) : redétection des coins, construction de la mire, appel `calibrateCameraAruco`.
3. [CalibrationRepository](../src/infrastructure/persistence/calibration_repository.py) : sauvegarde du NPZ et chargement NPZ/YAML.

Les images de calibration sont gardées en mémoire, pas sauvegardées automatiquement. La collecte ferme les fenêtres OpenCV, mais ne ferme pas explicitement l’adaptateur caméra. Les incohérences de dictionnaires sont décrites dans [Calibration](Calibration-camera.md).

## Chaîne de suivi

À chaque appel, [TrackingService.track_target](../src/application/tracking_service.py) :

1. Récupère une image de la caméra.
2. Appelle [OpenCVArucoDetector](../src/infrastructure/vision/opencv_aruco_detector.py) et filtre l’ID demandé.
3. Renvoie `NOT_FOUND` si aucune cible ne correspond.
4. Retient la première détection correspondante et appelle [OpenCVPoseEstimator](../src/infrastructure/vision/opencv_pose_estimator.py).
5. Dessine les contours et les axes avec [FrameManipulationTool](../src/infrastructure/vision/opencv_frame_manipution_tool.py).
6. Renvoie l’image annotée et `TrackingResult`, avec pose caméra et pose convertie vers le véhicule.

L’estimateur appelle `estimatePoseSingleMarkers`. Avec `center=True`, il recalcule ensuite X et Y à partir de la moyenne des quatre coins en pixels, de `fx/fy/cx/cy` et du Z calculé. Cette deuxième projection ne corrige pas explicitement la distorsion des coins. Les vecteurs de rotation servent au dessin des axes ; ils ne sont pas exposés comme une attitude suivie par le JSON.

## Adaptateurs caméra

| Adaptateur | Ouverture et lecture | Cadence retournée |
| --- | --- | --- |
| [OpenCVCamera](../src/infrastructure/camera/opencv_capture_adapter.py) | `cv2.VideoCapture`, réglages de taille et FPS au mieux des capacités du pilote | Propriété FPS du périphérique |
| [PiCameraAdapter](../src/infrastructure/camera/picamera_adapter.py) | Picamera2, configuration de prévisualisation et `capture_array()` | FPS demandés |
| [GazeboCamera](../src/simulation/gazebo_camera.py) | Nœud ROS 2, exécuteur dans un thread, dernière image copiée | Valeur propre à l’adaptateur, 10 par défaut |

La chaîne vision/streaming utilise des tableaux couleur à trois canaux et les traite comme du BGR. La configuration Picamera2 choisit le format nommé `RGB888` par sa bibliothèque ; vérifier les couleurs sur le matériel avant de supposer qu’une conversion est nécessaire.

## Boucles et buffers

Le [DroneAutolandingService](../src/application/drone_autolanding_service.py) utilise trois threads daemon en plus de la boucle principale :

| Exécution | Fonction |
| --- | --- |
| Thread `tracking` | Acquisition, estimation, mise à jour image et poses |
| Thread `telemetry` | Construction du JSON et transfert au serveur WebRTC |
| Thread `streaming` | Boucle asyncio du serveur aiohttp/aiortc |
| Thread principal | Lecture MAVLink et émission `LANDING_TARGET` |

Les boucles tracking et télémétrie compensent leur temps de calcul pour viser `1 / max(1, camera.get_fps())`. La boucle principale est cadencée par sa lecture MAVLink bloquante.

| Buffer | Données et synchronisation |
| --- | --- |
| [FrameBuffer](../src/infrastructure/camera/frame_buffer.py) | Dernière image et métadonnées sous verrou ; références retournées sans copie profonde |
| [PoseBuffer](../src/infrastructure/vision/pose_buffer.py) | Dernière pose caméra et pose véhicule, accès sous verrou |
| [DroneStatusBuffer](../src/infrastructure/communication/drone_status_buffer.py) | Copie du statut à l’écriture et à la lecture |

Il n’y a ni historique, ni file d’attente de toutes les images, ni horodatage de validité de la pose. La sérialisation de télémétrie mélange les derniers états disponibles, qui ne proviennent pas forcément du même instant.

## Configuration, erreurs et arrêt

Le [validateur JSON](../src/utils/validators/configuration_validator.py) produit des [ValidationError](../src/utils/validators/validation_error.py) avec un chemin de champ. Les [modèles de configuration](../src/infrastructure/persistence/configuration_models.py) sont des dataclasses ; le lecteur résout la calibration relativement au JSON.

Les fonctions CLI sont décorées avec `logger.catch`. Pour diagnostiquer un échec, lire les exceptions journalisées, et ne pas se fier uniquement à un message antérieur ou au code de sortie. Les exceptions des threads ne sont pas propagées par un superviseur central.

L’arrêt présente des lacunes : `stop()` attend le thread serveur avant d’arrêter le tracking, sans demander au serveur de quitter ; la CLI appelle `stop()` après une boucle normalement continue, sans `try/finally`. Aucune détection d’atterrissage terminé ne ferme automatiquement le programme. Voir [Dépannage](Depannage.md) avant d’intégrer le service à un démarrage automatique.

## Périmètre absent du dépôt

Il n’y a pas de planificateur de mission, de contrôleur de trajectoire propre, de gestionnaire de charge utile, de service systemd, de conteneur de déploiement, de monde Gazebo ou de pipeline CI versionné. La documentation d’exploitation doit rester cohérente avec ces limites.
