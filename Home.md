<div align="center">
  <img src="assets/img/landing.png" alt="Logo Autolander" width="140" height="140">
  <h1>AvionCargo — Autolander</h1>
</div>

## Bienvenue

Autolander permet à un drone de repérer une cible d’atterrissage au sol et d’être guidé vers celle-ci. L’objectif est de réaliser un atterrissage de précision, à moins de 10 cm du centre de la cible.

Ce projet réunit le Club d’Intelligence Artificielle et l’équipe AvionCargo de l’Université Laval. Ce wiki s’adresse aux personnes qui veulent installer Autolander, le découvrir en simulation, préparer le matériel ou comprendre le code. Les termes techniques sont expliqués dans les [Annexes](Annexes).

## Par où commencer selon ce que vous désirez faire ?

| Vous voulez…                                                               | Page à consulter                              |
| --------------------------------------------------------------------------- | ---------------------------------------------- |
| Découvrir les objectifs, les livrables et les profils recherchés | [Fiche descriptive du projet](Fiche-descriptive-avion-cargo) |
| Préparer l’ordinateur et installer les dépendances                       | [Comment commencer ?](Comment-commencer-%3F)    |
| Installer les dépendances de simulation via Docker                       | [Commencer avec Docker](Commencer-avec-Docker) |
| Faire des essais sur ordinateur, avec une webcam ou Gazebo                  | [Simulation](Simulation)                        |
| Lancer un vol Iris, QuadPlane ou Paradise Field avec Docker et MAVProxy | [Scénarios de simulation](Scenarios-de-simulation) |
| Consulter les paramètres, comparer les circuits et analyser les résultats | [Référence de simulation](Reference-de-simulation) |
| Comprendre les collisions, le roulement et la stabilité du QuadPlane simulé | [Stabilité du QuadPlane dans Gazebo](Stabilite-du-QuadPlane-dans-Gazebo) |
| Faire un circuit et atterrir en avion sur la piste de Paradise | [Atterrissage avion sur piste](Atterrissage-avion-sur-piste) |
| Configurer l’alignement du lacet pendant la descente en QLAND | [Alignement du lacet QLAND](Alignement-du-lacet-QLAND) |
| Comprendre la calibration et calibrer votre caméra                         | [Calibration de la caméra](Calibration-camera) |
| Générer une cible, configurer ArUco ou FARUco et suivre les niveaux internes | [Marqueurs ArUco et FARUco](Marqueurs-ArUco-et-FARUco) |
| Relier le Raspberry Pi au contrôleur, démarrer par SSH et suivre un essai | [Utilisation réelle](Utilisation-reelle)       |
| Retrouver les points à vérifier avant et pendant l’utilisation           | [Résumé](Resume)                              |
| Comprendre les dossiers et le fonctionnement du logiciel                    | [Structure du projet](Structure-du-projet)      |
| Gérer les dépendances, lancer les commandes, formater et tester le code | [Commandes pour développeurs](Commandes-pour-developpeurs) |
| Chercher un terme, un dictionnaire ArUco, un réglage ou une documentation  | [Annexes](Annexes)                              |

> [!TIP]
> Pour une première prise en main, commencez par les installations, puis par l’essai webcam et contrôleur simulé. Vous pouvez passer ensuite à la préparation du Raspberry Pi et aux essais réels.

## Comment ça fonctionne ?

Autolander détecte la cible et en publie la position au FC via le protocole MAVLink. Le drone étant en mode atterrissage automatique et attendant les coordonnées de la cible, se corrige en suivant les données reçues. Autolander diffuse également la vue de la caméra vers le navigateur au sol via WebRTC, afin de permettre la visualisation du flux vidéo en temps réel.

![Schéma de fonctionnement d’Autolander : caméra, Raspberry Pi, contrôleur de vol et stations au sol](assets/svg/diagram_fonctionnement_autolander.svg)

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

## Bon à savoir

L’environnement de travail actuel est **Ubuntu**. Le système visé à bord est **Raspberry Pi OS**. Les problèmes éventuels d’installation sous Windows ne sont pas connus à ce stade : aucune procédure Windows n’est validée dans ce wiki.
