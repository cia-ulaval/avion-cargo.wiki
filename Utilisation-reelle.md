# Utilisation sur un appareil réel

[Accueil](Home.md) · [Calibration](Calibration-camera.md) · [MAVLink et ArduPilot](MAVLink-ArduPilot.md) · [Fiche d’essai](Fiche-essai.md)

## Rôle du logiciel dans le montage

Le montage visé associe une caméra orientée vers la cible, un Raspberry Pi exécutant AUTOLANDER et un contrôleur de vol compatible. Le Pi calcule une mesure de position ; le contrôleur de vol utilise les messages `LANDING_TARGET` pour son guidage.

**La version actuelle ne commande ni l’armement, ni le décollage, ni le passage en LAND.** `activate_land_mode()` est appelée par le service mais son implémentation MAVLink est vide. Préparer ces actions depuis la station sol ou la commande pilote. La page [MAVLink et ArduPilot](MAVLink-ArduPilot.md) décrit les réglages du parcours ArduCopter ; une intégration QuadPlane nécessite sa propre vérification.

## Préparer le matériel

| Élément | Vérification utile |
| --- | --- |
| Ordinateur embarqué | Alimentation stable, ressources disponibles, environnement Python fonctionnel |
| Caméra | Fixation rigide, vue dégagée, mise au point et résolution de calibration conservées |
| Cible | Motif et ID corrects, côté mesuré, support plan, contraste suffisant |
| Contrôleur de vol | Firmware identifié, source de précision MAVLink configurée, télémétrie disponible |
| Liaison série | Bon périphérique Linux, débit identique aux deux extrémités, accès autorisé |
| Poste d’observation | Réseau joignable pour l’interface web et station sol distincte pour piloter |

Pour une liaison UART, suivre le brochage et les niveaux électriques documentés par le fabricant du contrôleur et du Pi. Le dépôt ne contient pas de schéma de câblage ; il ne permet pas de déduire un connecteur ou une broche GPIO universelle. Une connexion USB peut exposer un autre chemin, tel que `/dev/ttyACM0`.

Faire les premières vérifications au banc, appareil désarmé et propulsion neutralisée. L’objectif est de valider les mesures et leur réception avant de les utiliser pour commander une descente.

## 1. Vérifier la caméra seule

Après l’[installation](Installation.md), cette commande Picamera2 énumère les caméras visibles :

```bash
poetry run python -c 'from picamera2 import Picamera2; print(Picamera2.global_camera_info())'
```

Calibrer ensuite la caméra avec la [procédure interactive](Calibration-camera.md). Pour une webcam, utiliser cette même procédure sans `--picam` et régler `--cam-id`.

## 2. Préparer le JSON

Adapter [raspberry-pi.json](examples/raspberry-pi.json) ou sa copie locale :

- `use_picamera: true` pour la caméra CSI, `false` pour une capture OpenCV.
- `calibration_filepath` vers le fichier obtenu pour cette caméra.
- `length`, `id` et `aruco_dictionary` selon le marqueur d’atterrissage.
- `use_serial: true`, `address` vers le périphérique réel et **`port: null`**.
- `baud_rate` identique au débit du port du contrôleur ; `921600` dans l’exemple n’est pas une obligation matérielle.

Le champ `gz_simulation.topic_name` reste non vide, même s’il n’est pas utilisé. Ne pas ajouter `--gz-simulation` au lancement réel. Effectuer le [contrôle du JSON et de la calibration](Configuration.md#vérifier-un-fichier-sans-connecter-de-matériel).

## 3. Vérifier la vision sans contrôleur de vol

La CLI d’atterrissage attend un heartbeat MAVLink avant d’ouvrir la caméra. Pour isoler la vision au banc, on peut utiliser les services existants directement. Cet exemple prend 100 images, imprime les résultats, puis ferme la caméra ; il n’instancie aucun connecteur de drone.

```bash
PYTHONPATH=src poetry run python - <<'PY'
from pathlib import Path
from application.tracking_service import TrackingService
from infrastructure.persistence.autolander_configuration_reader import AutolanderConfigurationReader
from infrastructure.persistence.calibration_repository import CalibrationRepository
from infrastructure.vision.opencv_aruco_detector import OpenCVArucoDetectorConfig
from ui.common_functions import build_camera

config = AutolanderConfigurationReader(Path("docs/examples/raspberry-pi.json")).read()
calibration = (
    CalibrationRepository()
    .set_calibration_filepath(config.camera_config.calibration_filepath)
    .load_calibration_data()
)
camera = build_camera(config.camera_config, calibration)
tracker = TrackingService.create(
    camera=camera,
    target=config.targeted_marker,
    detector_config=OpenCVArucoDetectorConfig(dictionary_id=config.targeted_marker.dictionary),
    calibration_data=calibration,
)
try:
    camera.open()
    for _ in range(100):
        _, result = tracker.track_target()
        print(result.to_dict())
finally:
    camera.close()
PY
```

Avec une webcam, remplacer le chemin du JSON par celui de [webcam-sitl.json](examples/webcam-sitl.json), adapté à la caméra et à la cible.

Contrôler le bon ID, l’ordre de grandeur de `z`, la stabilité de la mesure et les signes des déplacements. La conversion codée est `x_uav = -y_camera`, `y_uav = x_camera`, `z_uav = z_camera`. Elle suppose un montage particulier : voir [les repères](MAVLink-ArduPilot.md#repères-et-conversion).

## 4. Vérifier la liaison MAVLink au banc

Configurer le contrôleur selon [MAVLink et ArduPilot](MAVLink-ArduPilot.md), puis lancer :

```bash
MAVLINK20=1 poetry run precision_landing docs/examples/raspberry-pi.json
```

La variable d’environnement sélectionne le dialecte Python MAVLink 2 avant les imports. Le message envoyé par ce code utilise ses champs étendus.

L’application valide le JSON, charge la calibration, attend la communication du contrôleur, ouvre la caméra, puis lance tracking, streaming et émission de cible. Une attente prolongée avant l’apparition du serveur web peut donc provenir du heartbeat, et non du réseau HTTP.

Depuis le poste d’observation, ouvrir `http://ADRESSE_IP_DU_PI:8085`, puis cliquer sur **Start**. Remplacer l’adresse et le port par ceux du montage. Dans la station sol ou les journaux du contrôleur, vérifier aussi la réception et l’utilisation de la cible : une image annotée prouve seulement que la branche vision fonctionne.

## 5. Passer du banc à un essai de descente

Avant ce passage, résoudre les limites qui affectent le montage : orientation des axes, absence d’expiration des poses, dépendance de l’émission au trafic entrant et mélange d’unités dans les champs angulaires. Elles sont détaillées dans [MAVLink et ArduPilot](MAVLink-ArduPilot.md) et [Dépannage](Depannage.md). Les tests unitaires actuels ne les qualifient pas pour le vol.

Pour l’essai encadré retenu par l’équipe :

1. Conserver la configuration et les journaux des essais au banc et en simulation qui justifient le passage à cette étape.
2. Démarrer AUTOLANDER et vérifier la continuité des images, du heartbeat et des données de cible.
3. Depuis les commandes de vol externes, placer l’appareil dans la situation d’essai prévue avec la cible visible.
4. Engager LAND depuis la station sol ou la commande pilote, après validation des mesures.
5. Observer les erreurs latérales, la perte éventuelle du marqueur et le comportement du contrôleur.
6. Mesurer l’écart final par rapport au point d’atterrissage choisi et consigner le résultat, y compris les interruptions et les échecs.

AUTOLANDER ne fournit pas de procédure de récupération en cas de perte de cible. Le comportement de repli vient du contrôleur et de ses paramètres ; le vérifier d’abord en simulation.

## Fin d’essai et interruption

Le bouton **Stop** du navigateur ferme la session WebRTC de ce navigateur. Il laisse le processus Python et les échanges MAVLink actifs. Fermer un onglet a le même effet limité.

Pour terminer l’essai, agir sur le véhicule depuis son moyen de commande, puis interrompre le processus AUTOLANDER dans son terminal (`Ctrl+C`) et vérifier sa sortie. Le cycle d’arrêt du logiciel n’est pas finalisé : pas de `finally` global, pas de fermeture explicite de la caméra par le service et attente possible sur le thread serveur. Un arrêt du flux vidéo ne doit donc pas être interprété comme un arrêt du guidage.

## Ce qu’il faut mesurer sur le terrain

Le [modèle de fiche d’essai](Fiche-essai.md) prévoit notamment : résolution réelle, visibilité du marqueur selon la hauteur, erreur de pose à des distances connues, cadence reçue par le contrôleur, périodes sans cible, délai de reprise et erreur finale au sol. Noter aussi éclairage, reflets, ombres, vibrations et état du réseau. Ces observations permettent de relier un résultat au montage et aux conditions qui l’ont produit.
