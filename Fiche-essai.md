# Modèle de fiche d’essai

[Accueil](Home.md) · [Utilisation réelle](Utilisation-reelle.md) · [Simulation](Simulation.md)

Copier cette page pour chaque campagne ou scénario. Les champs non mesurés doivent rester identifiés comme tels. Les objectifs de ±10 cm et de mission de moins de quatre minutes figurent dans la [fiche du projet](../fiche-descriptive-avion-cargo.md) ; une fiche remplie sert à documenter les résultats par rapport au scénario réellement exécuté.

## Identification

| Champ | Valeur à renseigner |
| --- | --- |
| Identifiant / date / responsables | |
| Nature | Tests logiciels, vision au banc, liaison au banc, webcam + SITL, Gazebo + SITL, essai réel |
| Objectif de l’essai | |
| Révision Git d’AUTOLANDER | |
| OS / Python / OpenCV | |
| Firmware et modèle du contrôleur | |
| ROS 2 / Gazebo / plugin / monde, si applicable | |
| Critères d’acceptation fixés avant l’essai | |

Pour relever la révision et quelques versions :

```bash
git rev-parse HEAD
poetry run python -c 'import sys, cv2; print(sys.version); print(cv2.__version__)'
```

## Montage et configuration

| Champ | Valeur à renseigner |
| --- | --- |
| Caméra / objectif / mise au point | |
| Résolution demandée / résolution obtenue | |
| Orientation et position caméra par rapport au véhicule | |
| Calibration : fichier, date, erreur, provenance | |
| Marqueur : dictionnaire, ID, côté mesuré | |
| JSON utilisé et emplacement de sa copie | |
| Liaison MAVLink : périphérique ou adresses/ports, débit, version | |
| Paramètres ArduPilot retenus et export conservé | |
| Éclairage, ombres, reflets, vent, vibrations, alimentation | |
| Configuration réseau d’observation | |

## Scénario

Décrire la situation initiale, la position de la cible, la trajectoire ou les déplacements attendus, les actions opérateur et la condition de fin. Préciser le point physique servant de référence à l’erreur finale : centre du véhicule, caméra ou point de dépose.

| Étape | Action | Résultat attendu | Observation |
| --- | --- | --- | --- |
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

## Mesures

| Mesure | Méthode / référence | Valeur |
| --- | --- | --- |
| Position réelle de la cible dans le repère choisi | | |
| Pose caméra / pose UAV estimées | | |
| Erreur latérale et profondeur à distance connue | | |
| Cadence des images / du tracking | | |
| Cadence `LANDING_TARGET` au récepteur | | |
| Âge ou retard des données, méthode de mesure précisée | | |
| Durée des pertes visuelles / temps de reprise | | |
| Comportement en cas d’arrêt des images | | |
| Comportement en cas de perte MAVLink | | |
| Erreur finale X et Y au sol | | |
| Erreur horizontale `sqrt(erreur_X² + erreur_Y²)` | | |
| Durée de la phase ou de la mission mesurée | | |
| Nombre d’essais réussis / tentés | | |

Ne pas assimiler l’erreur de reprojection en pixels à l’erreur de position en mètres. Pour une campagne de plusieurs essais, conserver aussi les valeurs extrêmes, les échecs et les conditions de chaque essai.

## Preuves conservées

Renseigner les emplacements des journaux du contrôleur, traces MAVLink, sorties terminal, images ou vidéos et fichiers de configuration. Le logiciel n’enregistre pas automatiquement tous ces éléments. Plusieurs formats de résultats sont ignorés par `.gitignore` ; vérifier leur archivage effectif.

## Décision

Décrire les critères atteints, les anomalies, les causes confirmées ou encore supposées, et le prochain essai nécessaire. Indiquer explicitement si le résultat autorise seulement la poursuite au banc, le passage à un autre scénario simulé ou l’étape matérielle décidée par l’équipe.
