# Glossaire

[Accueil](Home.md) · [Architecture](Architecture.md)

| Terme | Sens dans ce projet |
| --- | --- |
| ArUco | Marqueur carré visuel, composé d’un motif binaire et d’une bordure noire |
| Dictionnaire ArUco | Ensemble de motifs ; un ID doit être interprété dans son dictionnaire |
| GridBoard | Grille de plusieurs marqueurs dont la disposition et les dimensions sont connues |
| Calibration intrinsèque | Estimation de la projection et de la distorsion d’une caméra |
| `K`, `fx`, `fy`, `cx`, `cy` | Matrice caméra, focales en pixels et coordonnées du point principal |
| `D` | Coefficients de distorsion de l’objectif |
| Erreur de reprojection | Écart dans l’image entre coins observés et projection du modèle, exprimé en pixels |
| Pose | Ici, principalement la translation X/Y/Z de la cible ; la rotation calculée sert au dessin des axes |
| Extrinsèques | Transformation de position et d’orientation entre caméra et véhicule |
| UAV | Véhicule aérien sans pilote à bord ; repère véhicule dans le nom `uav_pose` |
| FRD | Forward, Right, Down : avant, droite, bas |
| Ordinateur compagnon | Ordinateur embarqué qui fournit des données au contrôleur de vol |
| Contrôleur de vol / FC | Équipement qui exécute le firmware de pilotage |
| ArduPilot / ArduCopter | Écosystème de pilote automatique et sa variante pour multicoptères |
| MAVLink | Protocole de messages utilisé entre AUTOLANDER et le contrôleur |
| `LANDING_TARGET` | Message transmettant les informations d’une cible d’atterrissage |
| Heartbeat | Message d’état/présence périodique attendu du contrôleur |
| LAND | Mode d’atterrissage du contrôleur ; son activation n’est pas implémentée par AUTOLANDER |
| Station sol / GCS | Application externe de supervision et de commande du véhicule |
| MAVProxy | Outil de station sol et de routage MAVLink utilisé dans le parcours SITL |
| SITL | Software In The Loop : firmware du contrôleur exécuté sur ordinateur |
| Gazebo | Simulateur physique et source d’images virtuelles dans le parcours documenté |
| ROS 2 | Middleware par lequel l’adaptateur de simulation reçoit les images |
| Topic | Canal nommé ; un topic Gazebo et un topic ROS 2 appartiennent à deux systèmes distincts |
| `ros_gz_bridge` | Pont de conversion entre messages Gazebo Transport et ROS 2 |
| QoS | Réglages de livraison des messages ROS 2, dont fiabilité et profondeur de file |
| FPS / Hz / DPS | Images par seconde / événements par seconde / données par seconde ; `dps` n’est pas raccordé à la cadence actuelle |
| WebRTC | Transport de la vidéo et de la télémétrie vers le navigateur |
| SDP / ICE / STUN / TURN | Négociation et mécanismes de connexion réseau WebRTC ; TURN n’est pas configuré dans le projet |
| Buffer | Stockage partagé de la dernière valeur disponible entre boucles |
| NPZ | Archive NumPy utilisée pour stocker matrices et dimensions de calibration |
| YAML OpenCV | Format YAML avec nœuds de matrices OpenCV, distinct d’un fichier ROS `CameraInfo` |

Les liens vers les références officielles et les détails propres à l’implémentation sont regroupés dans [Calibration](Calibration-camera.md), [Simulation](Simulation.md), [MAVLink](MAVLink-ArduPilot.md) et [Interface web](Interface-web.md).
