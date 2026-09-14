# Configurations d’exemple

[Accueil du wiki](../Home.md) · [Référence JSON](../Configuration.md)

| Fichier | Caméra | MAVLink |
| --- | --- | --- |
| [raspberry-pi.json](raspberry-pi.json) | Picamera2 | Série, `/dev/serial0`, 921 600 bauds |
| [webcam-sitl.json](webcam-sitl.json) | OpenCV, index 0 | UDP local, port 14560 |
| [gazebo-sitl.json](gazebo-sitl.json) | ROS 2 avec `--gz-simulation` | UDP local, port 14560 |

Le port `14560` réserve une sortie aux exemples AUTOLANDER ; configurer SITL/MAVProxy pour y envoyer les messages. L’interface web utilise `8085`.

Avant un essai, adapter la calibration, le marqueur et le périphérique ou topic. Le YAML Raspberry Pi référencé existe dans le dépôt et permet de tester le chargement, mais **ne représente pas une calibration validée pour votre montage ni pour la caméra simulée**. Aucun de ces fichiers ne démarre SITL ou Gazebo.

Les chemins sont relatifs à ce dossier. Ils doivent être modifiés si le JSON est déplacé. Voir [Utilisation réelle](../Utilisation-reelle.md) et [Simulation](../Simulation.md) pour les procédures de lancement.
