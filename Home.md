<div align="center">
  <img src="assets/img/landing.png" alt="Logo Autolander" width="140" height="140">
  <h1>AvionCargo — Autolander</h1>
</div>

## Bienvenue

Autolander permet à un drone de repérer une cible d’atterrissage au sol et d'être guidé vers ce dernier.
Une caméra observe un marqueur ArUco, ensuite le logiciel estime sa position, puis transmet cette mesure au contrôleur de vol. Le contrôleur peut alors l’utiliser pour effectuer l’atterrissage.

Ce projet réunit le Club d’Intelligence Artificielle et l’équipe AvionCargo de l’Université Laval. Ce wiki s’adresse aux personnes qui veulent installer Autolander, le découvrir en simulation, préparer le matériel ou comprendre le code. Les termes techniques sont expliqués dans les [Annexes](Annexes).

## Par où commencer selon ce que vous désirez faire ?

| Vous voulez…                                                               | Page à consulter                              |
| --------------------------------------------------------------------------- | ---------------------------------------------- |
| Préparer l’ordinateur et installer les dépendances                       | [Comment commencer ?](Comment-commencer-%3F)    |
| Faire des essais sur ordinateur, avec une webcam ou Gazebo                  | [Simulation](Simulation)                        |
| Comprendre la calibration et calibrer votre caméra                         | [Calibration de la caméra](Calibration-camera) |
| Relier le Raspberry Pi au contrôleur, démarrer par SSH et suivre un essai | [Utilisation réelle](Utilisation-reelle)       |
| Retrouver les points à vérifier avant et pendant l’utilisation           | [Résumé](Resume)                              |
| Comprendre les dossiers et le fonctionnement du logiciel                    | [Structure du projet](Structure-du-projet)      |
| Chercher un terme, un dictionnaire ArUco, un réglage ou une documentation  | [Annexes](Annexes)                              |

Pour une première prise en main, commencez par les installations, puis par l’essai webcam et contrôleur simulé. Vous pouvez passer ensuite à la préparation du Raspberry Pi et aux essais réels.

## Comment ça fonctionne ?

```mermaid
flowchart LR

    %% =========================
    %% Components
    %% =========================

    CAM["📷 Caméra<br/>réelle ou simulée"]

    PI["Raspberry Pi:<br/><b>Autolander</b>"]

    FC["✈️ Flight Controller<br/>réel ou simulé"]

    NET(("🌐 Réseau<br/>local"))

    subgraph GS1["Ground Station 1"]
        PILOT["👤 Pilote"]
        MP["Mission Planner"]
        PILOT --> MP
    end

    subgraph GS2["Ground Station 2"]
        SSH["💻 Terminal SSH"]
        WEB["🌍 Navigateur<br/>Autolander"]
    end

    %% =========================
    %% Autolander / Flight
    %% =========================

    CAM -->|"Flux vidéo"| PI

    PI -->|"Position cible<br/>MAVLink"| FC
    FC -->|"Télémétrie<br/>MAVLink"| PI

    MP -->|"Commandes MAVLink"| FC
    FC -->|"Télémétrie MAVLink"| MP

    %% =========================
    %% Network communications
    %% =========================

    SSH -->|"SSH"| NET
    NET -->|"SSH"| PI

    PI -->|"Interface Web<br/>vidéo + données"| NET
    NET -->|"HTTP / WebSocket"| WEB

    %% =========================
    %% Styling
    %% =========================

    classDef camera fill:#E3F2FD,stroke:#1976D2,stroke-width:2px,color:#0D47A1;
    classDef pi fill:#FCE4EC,stroke:#C2185B,stroke-width:3px,color:#880E4F;
    classDef flight fill:#E8F5E9,stroke:#388E3C,stroke-width:2px,color:#1B5E20;
    classDef ground fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#5D4037;
    classDef network fill:#ECEFF1,stroke:#546E7A,stroke-width:2px,color:#263238;

    class CAM camera;
    class PI pi;
    class FC flight;
    class MP,SSH,WEB,PILOT ground;
    class NET network;
```

> [!NOTE]
> **Ground Stations**
>
> - **Ground Station 1** est utilisée pour le pilotage et la supervision du contrôleur de vol via **Mission Planner**. La communication avec le Flight Controller est bidirectionnelle : Mission Planner envoie des commandes MAVLink et reçoit la télémétrie.
> - **Ground Station 2** est utilisée pour lancer ou arrêter Autolander via **SSH** et pour consulter l’interface Autolander dans un navigateur.
> - Ground Station 1 et Ground Station 2 peuvent être **le même ordinateur ou deux ordinateurs distincts**.

> [!NOTE]
> **Connexion réseau**
>
> Le Raspberry Pi et les Ground Stations doivent pouvoir communiquer sur le même réseau.
>
> Deux configurations sont possibles :
>
> - le **Raspberry Pi rejoint un réseau existant** auquel les Ground Stations sont également connectées ;
> - le **Raspberry Pi expose son propre réseau**, auquel les Ground Stations viennent se connecter.
>
> Dans les deux cas, la Ground Station utilisée pour Autolander doit pouvoir joindre le Raspberry Pi pour établir la connexion **SSH** et accéder à l’interface Web.

Autolander détecte la cible et en publie la position au FC via le protocole MAVLink. Le drone étant en mode atterrissage automatique et attendant les coordonnées de la cible, se corrige en suivant les données reçues. Autolander diffuse également la vue de la caméra vers le navigateur au sol via WebRTC, afin de permettre la visualisation du flux vidéo en temps réel.

## Bon à savoir

L’environnement de travail actuel est **Ubuntu**. Le système visé à bord est **Raspberry Pi OS**. Les problèmes éventuels d’installation sous Windows ne sont pas connus à ce stade : aucune procédure Windows n’est validée dans ce wiki.
