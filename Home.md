<div align="center">
  <img src="assets/img/landing.png" alt="Logo Autolander" width="140" height="140">
  <h1>AvionCargo — Autolander</h1>
</div>

## Bienvenue

Autolander aide un drone à repérer une cible d’atterrissage au sol. Une caméra observe un marqueur ArUco, le logiciel estime sa position, puis transmet cette mesure au contrôleur de vol. Le contrôleur peut alors l’utiliser pour guider l’atterrissage.

Le projet réunit le Club d’intelligence artificielle et l’équipe AvionCargo de l’Université Laval. Ce wiki s’adresse aux personnes qui veulent installer Autolander, le découvrir en simulation, préparer le matériel ou comprendre le code. Les termes techniques sont expliqués dans les [Annexes](Annexes).

## Par où commencer ?

| Vous voulez… | Page à consulter |
| --- | --- |
| Préparer l’ordinateur et installer les dépendances | [Installation](Installation) |
| Faire des essais sur ordinateur, avec une webcam ou Gazebo | [Simulation](Simulation) |
| Comprendre la calibration et calibrer votre caméra | [Calibration de la caméra](Calibration-camera) |
| Relier le Raspberry Pi au contrôleur, démarrer par SSH et suivre un essai | [Utilisation réelle](Utilisation-reelle) |
| Retrouver les points à vérifier avant et pendant l’utilisation | [Résumé](Resume) |
| Comprendre les dossiers et le fonctionnement du logiciel | [Structure du projet](Structure-du-projet) |
| Chercher un terme, un dictionnaire ArUco, un réglage ou une documentation | [Annexes](Annexes) |

Pour une première prise en main, commencez par l’installation, puis par l’essai webcam et contrôleur simulé. Passez ensuite à la préparation du Raspberry Pi et aux essais au banc. Le résumé sert de rappel une fois ces étapes comprises.

## Comment les éléments travaillent ensemble

```mermaid
flowchart LR
    C[Caméra réelle ou simulée] --> A[Autolander]
    A -->|Position de la cible par MAVLink| F[Contrôleur de vol réel ou simulé]
    F -->|Télémétrie| A
    A -->|Vidéo et données| N[Navigateur au sol]
    P[Pilote ou mission du contrôleur] -->|Commandes de vol| F
```

Autolander détecte la cible et en publie la position. Le pilote ou la mission du contrôleur de vol choisit les modes et déclenche l’atterrissage. Dans le navigateur, les boutons **Start stream** et **Stop stream** servent à ouvrir ou fermer la visualisation ; ils ne commandent pas le drone.

L’environnement de travail actuel est **Ubuntu**. Le système visé à bord est **Raspberry Pi OS**. Les problèmes éventuels d’installation sous Windows ne sont pas connus à ce stade : aucune procédure Windows n’est validée dans ce wiki. Les essais en simulation et les vérifications logicielles ne remplacent pas les essais sur le montage réel.
