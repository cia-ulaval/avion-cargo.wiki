<div align="center" style="margin: 3rem 0 1rem 0">
  <a href="./">
    <img src="assets/img/landing.png" alt="Project logo" width="140" height="140">
  </a>

  <h1 align="center">
    AvionCargo $\color{#4db7ff}{\text{AUTOLANDER}}$
  </h1>
</div>


## C'est quoi Autolander et à quoi ça sert ?

Autolander est le logiciel de vision embarqué du projet d’atterrissage vertical de précision d’Avion Cargo, à l’Université Laval. Une caméra observe un marqueur ArUco au sol. Le logiciel détecte le marqueur choisi, estime sa position relative et transmet cette mesure au contrôleur de vol par MAVLink. Une interface web permet d’observer la vidéo annotée et la télémétrie.

La [fiche du projet](../fiche-descriptive-avion-cargo.md) présente une ambition de livraison et de récupération de charges utiles pour SAE AeroDesign, avec un objectif de précision de ±10 cm et de mission de moins de quatre minutes. **Ce sont des objectifs de projet : le dépôt ne contient pas de résultats d’essais démontrant leur atteinte.**

## Ce que fait cette version

| Fonction | État dans le dépôt |
| --- | --- |
| Capturer des images | Adaptateurs OpenCV, Picamera2 et ROS 2 |
| Détecter un marqueur choisi et estimer sa translation 3D | Implémenté avec OpenCV ArUco |
| Calibrer une caméra | CLI interactive avec mire GridBoard ; incohérence de dictionnaires à connaître |
| Émettre `LANDING_TARGET` | Implémenté sur liaison série ou UDP ; géométrie et cadence à valider sur le montage |
| Afficher vidéo et données dans un navigateur | Serveur aiohttp, vidéo et canal de données WebRTC |
| Passer automatiquement en LAND ou changer de mode | Méthodes présentes mais vides dans le connecteur MAVLink |
| Armer, décoller et exécuter une mission complète | Pas de mise en œuvre dans cette application |
| Larguer ou récupérer une charge par GPIO | Modèle de statut prévu ; aucun branchement matériel ni actionneur intégré |
| Démarrer un environnement Gazebo complet | Aucun monde SDF, modèle ArUco ou lanceur fourni |
| Garantir une précision ou un comportement de repli | Aucune qualification en vol fournie |

Le rôle opérationnel actuel est celui d’un **ordinateur compagnon qui fournit la position d’une cible**. Le contrôleur de vol pilote l’appareil. Le choix du mode LAND et la supervision de l’essai restent externes à AUTOLANDER.

## Chaîne de fonctionnement

```mermaid
flowchart LR
    R[Caméra réelle] --> V[AUTOLANDER : détection et pose]
    G[Gazebo] --> B[Pont ROS 2]
    B --> V
    V -->|LANDING_TARGET| F[Contrôleur de vol ou SITL]
    F -->|État MAVLink| V
    V -->|Vidéo et télémétrie WebRTC| N[Navigateur]
```

## Choisir son parcours

### Premier essai sur ordinateur

Lire [Installation](Installation.md), puis [Configuration](Configuration.md). Exécuter les tests et valider la configuration avant toute ouverture de caméra ou de liaison MAVLink. Une webcam avec SITL permet de vérifier la vision sur une cible physique ; ajouter `--gz-simulation` remplace la webcam par des images ROS 2.

### Simulation complète

Suivre [Simulation](Simulation.md) : préparer le monde et la caméra, démarrer ArduPilot SITL, établir le pont d’images, vérifier la calibration simulée, puis lancer AUTOLANDER. Le guide décrit les résultats attendus à chaque étape.

### Raspberry Pi et appareil réel

Suivre [Calibration de la caméra](Calibration-camera.md), [MAVLink et ArduPilot](MAVLink-ArduPilot.md) et [Utilisation réelle](Utilisation-reelle.md). Commencer par le banc d’essai et consigner les résultats dans une [fiche d’essai](Fiche-essai.md).

### Contribution au logiciel

Lire [Architecture](Architecture.md) pour situer les modules, puis [Développement](Developpement.md) pour les commandes et la couverture des tests.

## Conventions de ce wiki

- Les commandes du projet sont à lancer depuis la racine du dépôt, sauf indication contraire.
- `precision_landing` est l’orthographe de la commande installée.
- Les longueurs et les translations sont en mètres ; les angles MAVLink sont en radians.
- Les configurations dans `docs/examples` utilisent des chemins relatifs à leur propre dossier.
- Les procédures Gazebo et matérielles sont des guides d’intégration ; elles ne constituent pas des essais réalisés pendant la rédaction.
- Les paramètres ArduPilot cités concernent le parcours **ArduCopter**. Leur disponibilité et leur comportement doivent être vérifiés pour le firmware utilisé, en particulier pour un avion VTOL/QuadPlane.

Version déclarée du logiciel : `0.1.0`, dans [pyproject.toml](../pyproject.toml). Pour les écarts connus entre intentions et code, consulter [Dépannage](Depannage.md).
