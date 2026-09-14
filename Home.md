<div align="center" style="margin: 3rem 0 1rem 0">
  <a href="./">
    <img src="assets/img/landing.png" alt="Project logo" width="140" height="140">
  </a>

  <h1 align="center">
    AvionCargo $\color{#4db7ff}{\text{AUTOLANDER}}$
  </h1>
</div>


## C'est quoi Autolander et à quoi ça sert ?

Autolander est un logiciel de vision numérique embarqué permettant un drone d'à atterrir avec précision sur une cible au sol: un marqueur ArUco. Il est développé pour la mission Advanced de la compétition internationale d'aéronautique [SAE Aero Design](https://www.saeaerodesign.com/).

Le développement d' Autolander réunit le [Club d'intelligence artificielle (CIA)](https://cia.ift.ulaval.ca/) et l'équipe [AvionCargo](https://www.facebook.com/ULavalCargo/) de l'Université Laval. 

Ce wiki explique comment installer, configurer et utiliser Autolander, des premiers essais sur ordinateur à son utilisation sur le drone.


## Comment ça fonctionne ?

Autolander s'exécute sur un ordinateur compagnon ayant une caméra et connecté au contrôleur de vol du drone. À partir des images, le logiciel repère le marqueur ArUco désigné comme cible. La calibration de la caméra et la taille connue du marqueur lui permettent ensuite d'estimer où se trouve la cible en trois dimensions, par rapport à la caméra.

Le logiciel convertit cette position dans le repère du drone, puis l'envoie au contrôleur de vol grâce au protocole [MAVLink](https://mavlink.io/en/). Le contrôleur peut, ainsi, utiliser ces informations pour guider le drone vers la cible pendant la descente. 

> :warning: À l'état actuel du projet, c'est au pilote ou au contrôleur de vol que revient la responsabilité de lancer l’atterrissage du drone.

Pour suivre ce qui se passe, Autolander fournit une [interface web](Interface-web.md) affichant les images de la caméra, le marqueur détecté et la télémétrie dans un navigateur web. L'ordinateur servant à visionner ces donnée, doit être connecté sur le même réseau que l'ordinateur compagnon (celui embarqué et sur lequel roule Autolander).

Le même principe s'applique en simulation. Gazebo fournit les images d'une caméra simulée, ROS 2 les achemine vers Autolander, et ArduPilot SITL joue le rôle du contrôleur de vol.

```mermaid
flowchart LR
    R[Caméra embarquée] --> V[Autolander : détection du marqueur et estimation de sa position]
    G[Gazebo] --> B[Pont ROS 2]
    B --> V
    V -->|Position de la cible via MAVLink| F[Contrôleur de vol réel ou simulé]
    F -->|Télémétrie MAVLink| V
    V -->|Vidéo et télémétrie WebRTC| N[Navigateur]
```

## De quoi a-t-on besoin pour que ça marche ?

Pour commencer, il vous faut un ordinateur avec Python 3.11, 3.12 ou 3.13, Poetry et les dépendances du projet. Un poste de travail convient aux essais ; sur le drone, ce rôle revient à l'ordinateur compagnon, par exemple un Raspberry Pi. Le guide d'[installation](Installation.md) vous accompagne dans la préparation de cet environnement.

La détection demande une caméra compatible avec OpenCV ou Picamera2 et un marqueur ArUco placé dans la zone d'atterrissage. Sur le drone, la caméra est fixée à l'appareil et orientée vers le sol. Son [fichier de calibration](Calibration-camera.md) doit correspondre à la résolution utilisée. Pour indiquer au logiciel quelle cible chercher, renseignez l'identifiant du marqueur, son dictionnaire et la longueur de son côté dans la [configuration](Configuration.md).

Le contrôleur de vol doit pouvoir utiliser les messages d'atterrissage de précision MAVLink et communiquer avec l'ordinateur compagnon par une liaison série ou UDP. Le guide [MAVLink et ArduPilot](MAVLink-ArduPilot.md) présente les réglages pour ArduCopter, dont ceux liés à la position et à l'orientation de la caméra. Avec un autre firmware, comme QuadPlane pour un avion VTOL, ces réglages doivent être adaptés.

Les réglages de la caméra, de la cible, de la connexion au contrôleur et de l'interface web sont réunis dans le fichier de configuration. Pour consulter la vidéo et la télémétrie, utilisez un navigateur compatible avec WebRTC et ayant accès à l'ordinateur qui exécute Autolander. Le guide d'[utilisation réelle](Utilisation-reelle.md) détaille la préparation du montage et les premiers essais au banc.

Vous pouvez aussi commencer sur ordinateur avec une webcam, un marqueur physique et ArduPilot SITL pour simuler le contrôleur de vol. Pour une [simulation complète](Simulation.md), ajoutez Gazebo, son plugin ArduPilot, ROS 2 et le pont d'images `ros_gz_bridge`. Il faut alors préparer une scène avec un appareil, une caméra simulée et un marqueur ArUco, ainsi qu'une calibration adaptée à cette caméra.

Si l'installation, la détection ou la connexion au contrôleur pose problème, la page [Dépannage](Depannage.md) rassemble les problèmes connus et les vérifications à effectuer.
