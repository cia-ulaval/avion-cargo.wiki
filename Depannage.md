# Dépannage et limites connues

[Accueil](Home.md) · [Configuration](Configuration.md) · [Utilisation réelle](Utilisation-reelle.md) · [Simulation](Simulation.md)

## Commencer par localiser la panne

Procéder dans l’ordre : environnement Python → lecture du JSON → chargement de calibration → caméra ou images ROS 2 → réception MAVLink → détection et pose → réception de cible par le contrôleur → affichage web.

La CLI d’atterrissage attend la liaison MAVLink avant d’ouvrir la caméra et le serveur. Pour diagnostiquer la caméra indépendamment, utiliser l’[essai de vision au banc](Utilisation-reelle.md#3-vérifier-la-vision-sans-contrôleur-de-vol).

## Installation et configuration

| Symptôme | Cause probable / contrôle |
| --- | --- |
| `precion_landing` introuvable | Faute historique : utiliser **`precision_landing`** |
| `precision_landing` introuvable aussi | Vérifier `poetry install`, le chemin de l’environnement et les points d’entrée ; essayer le module Python |
| `No module named domain` ou `application` | Depuis la racine, lancer avec `PYTHONPATH=src` dans le bon environnement |
| Échec Picamera2/libcamera | Vérifier dépendances système et visibilité depuis `.venv`, même si les imports généraux réussissent |
| `No module named rclpy` / `sensor_msgs` | ROS 2 absent, environnement non chargé ou Python incompatible avec ses binaires |
| `[config:camera.calibration_filepath] … does not exist` | Chemin absolu d’une autre machine, ou relatif au mauvais dossier |
| Fichier existant mais erreur de matrice/YAML | Vérifier les noms de nœuds et le format OpenCV, pas seulement l’extension |
| Configuration acceptée mais calibration absente | `""` est accepté par le validateur, pas par le lancement complet |
| `[config:drone_connection.port] … must be null` | Avec `use_serial=true`, définir `port: null` |
| `[config:drone_connection.address] … device path` | Avec série, remplacer l’IP par le périphérique réel, par exemple `/dev/serial0` |
| `Unknown keys` pour `width` / `height` | Ces champs n’existent pas dans le JSON ; la résolution vient de la calibration |
| Topic demandé alors que la caméra est réelle | La structure `gz_simulation.topic_name` non vide reste exigée par le validateur |

Le [JSON Raspberry Pi historique](../landing_config.json) contient à la fois un chemin local non portable et une connexion série incohérente. Préférer les [exemples du wiki](examples/README.md), adaptés au matériel.

## Calibration et vision

| Symptôme | Cause probable / contrôle |
| --- | --- |
| `dictionary_id must be in 0..16` avec `-d 16` | La table du moteur contient seulement 0 à 4 ; suivre le parcours `-d 0` et mire `DICT_4X4_50` |
| Détection en capture mais calibration sans vues utilisables | Dictionnaires du collecteur et du moteur différents, ou mauvaise GridBoard |
| Aucune fenêtre ou erreur graphique | La CLI de calibration utilise `cv2.imshow` et le clavier ; prévoir un affichage disponible |
| `Could not open video source` | Mauvais index OpenCV, caméra indisponible ou périphérique inaccessible |
| `Failed to read frame from VideoCapture` | Flux interrompu, pilote ou caméra en défaut |
| `Searching` malgré une cible visible | Vérifier dictionnaire, ID, netteté, taille à l’image, bordures, contraste et éclairage |
| Distance incorrecte | Longueur métrique erronée, calibration d’une autre caméra ou résolution incohérente |
| Directions latérales inversées | Montage caméra incompatible avec `x_uav=-y_camera`, `y_uav=x_camera` |
| Pose visible mais absence de correction de vol | Vérifier mode réel du contrôleur, paramètres, réception et validité de `LANDING_TARGET` |

Voir [Calibration](Calibration-camera.md) et [repères MAVLink](MAVLink-ArduPilot.md#repères-et-conversion).

## Simulation et MAVLink

| Symptôme | Cause probable / contrôle |
| --- | --- |
| Attente indéfinie au démarrage | Aucun heartbeat reçu ; contrôler périphérique, débit, adresse d’écoute et sortie MAVProxy |
| Webcam ouverte en voulant utiliser Gazebo | Ajouter `--gz-simulation` ; le topic dans le JSON ne suffit pas |
| Topic présent dans `gz topic -l`, absent de `ros2 topic list` | Le pont Gazebo → ROS 2 manque ou n’est pas configuré pour ce topic |
| `No image received … within 5.0 seconds` | Topic ROS incorrect, Gazebo en pause, pont absent, domaine ROS distinct ou QoS incompatible |
| `Unsupported encoding` | L’adaptateur accepte seulement `rgb8` et `bgr8` |
| `Unexpected image size` | Données ne correspondant pas exactement à `height × width × 3`, notamment remplissage de lignes |
| Image/pose stable après arrêt de caméra simulée | La dernière image reste en mémoire ; pas d’expiration automatique |
| Trop d’arguments à `landing_target_send` | Dialecte MAVLink 1 chargé : définir `MAVLINK20=1` avant de démarrer Python |
| Mode LAND jamais engagé par le programme | `activate_land_mode()` est vide ; engager le mode par le moyen de commande externe |
| Tracking actif mais émissions irrégulières | La boucle d’émission attend les messages MAVLink entrants |
| Changement de `dps` sans effet | Champ lu mais non utilisé ; cadence de télémétrie basée sur `camera.get_fps()` |
| Changement de `camera.fps` sans effet dans Gazebo | La fabrique ne transmet pas cette valeur au constructeur `GazeboCamera`, qui conserve 10 Hz |

Le fait qu’un inspecteur de station sol affiche des messages ne prouve pas que le contrôleur les utilise dans son guidage : examiner aussi son état de précision et ses journaux d’essai.

## Interface web et arrêt

| Symptôme | Cause probable / contrôle |
| --- | --- |
| Page inaccessible | Vérifier que le serveur a démarré après la connexion MAVLink, puis IP et port |
| Port HTTP déjà occupé | Choisir un autre `streaming.port` et utiliser cette valeur dans l’URL |
| Page visible, vidéo absente | Cliquer Start, inspecter les erreurs WebRTC et `/offer`, vérifier réseau et caméra |
| `Connected`, mais valeurs anciennes | Le transport est connecté ; comparer âge du heartbeat et évolution réelle des images |
| Z de l’interface différent du Z MAVLink | Le contrôleur reçoit parfois l’altitude relative à la place du Z caméra |
| Boutons de mode sans effet | Ils affichent le mode reçu et n’ont pas de gestionnaire de commande |
| Stop laisse le système actif | Stop ferme seulement WebRTC ; agir séparément sur le processus et le véhicule |
| Programme ne sortant pas proprement | Le service attend son serveur sans mécanisme d’arrêt explicite ; consulter le terminal et vérifier la sortie du processus |
| Logo absent / présentation différente hors ligne | Logo non versionné, polices et icônes externes |

## Limites à traiter dans le code

Ces constats décrivent la version actuelle. Les propositions indiquent un travail à réaliser, et non une fonction disponible.

| Constat | Effet | Piste de travail |
| --- | --- | --- |
| Table ArUco de calibration différente du détecteur | Valeur par défaut rejetée et interprétation divergente | Unifier les constantes et tester le parcours de calibration réel |
| Méthodes de changement de mode vides | Aucun LAND automatique | Implémenter les commandes et leur confirmation si ce comportement est souhaité |
| Calcul des angles mélangeant pixels et mètres | Champs angulaires incohérents | Définir et tester un contrat de message respectant les unités |
| Source Z remplacée au-delà de 4,5 m | Mélange altitude relative / distance à la cible | Justifier la fusion de mesures et rendre ses hypothèses explicites |
| Poses et images sans expiration | Réutilisation possible de mesures périmées | Horodater à la capture, expirer les données, superviser la vision |
| Lecture MAVLink bloquante sans timeout appliqué | Blocage connexion/émission si le trafic cesse | Dissocier réception et émission, borner les attentes |
| Heartbeat compagnon unique et pas de demande de débits | Suivi de liaison et cadences limités | Mettre en œuvre le cycle de communication nécessaire |
| `dps` et FPS Gazebo non raccordés | Réglages sans effet sur les boucles | Transmettre et utiliser les paramètres |
| Cycle d’arrêt incomplet | Ressources et threads non libérés de façon coordonnée | Prévoir un arrêt asyncio, la fermeture caméra et un `finally` global |
| Rotation/position du montage peu modélisées | Pose incorrecte avec caméra inclinée ou nacelle mobile | Définir et vérifier la transformation extrinsèque complète |
| Pas de tests d’intégration matériel/simulation | Performances non démontrées | Ajouter des scénarios reproductibles et des mesures archivées |

Sources principales : [service d’atterrissage](../src/application/drone_autolanding_service.py), [connecteur MAVLink](../src/infrastructure/communication/mavlink/drone_mavlink_base.py), [caméra ROS 2](../src/simulation/gazebo_camera.py), [serveur WebRTC](../src/infrastructure/communication/webrtc_content_streamer.py) et [moteur de calibration](../src/infrastructure/vision/opencv_gridboard_calibration_engine.py).

## Préparer un signalement utile

Fournir la commande exacte, la révision Git, les versions Python/OpenCV/ROS 2/firmware concernées, le message d’erreur complet et les étapes de reproduction. Joindre la configuration en retirant les informations privées inutiles, ainsi que les caractéristiques de calibration et du marqueur.

Pour un problème d’essai, utiliser la [fiche d’essai](Fiche-essai.md) pour distinguer ce qui a été observé dans la vidéo, dans le JSON, dans les messages MAVLink et dans le comportement du contrôleur.
