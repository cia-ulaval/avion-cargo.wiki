# Marqueurs ArUco et FARUco

Cette page regroupe la génération des cibles, leur configuration et le suivi des niveaux internes FARUco. Elle décrit les fonctions développées sur la branche `feat/faruco-tracking` ; la version installée doit contenir `generate_markers` et le détecteur multiniveau pour utiliser l'ensemble de ces fonctions.

Pour préparer l'environnement, consultez [Comment commencer ?](Comment-commencer-%3F). Les procédures de caméra et de vol simulé sont décrites dans [Calibration de la caméra](Calibration-camera) et [Simulation](Simulation).

## Choisir et configurer une cible

Le champ `vision.targeted_marker.type` accepte `aruco` et `faruco`. Une ancienne configuration sans ce champ utilise ArUco. Le champ `length` du suivi représente toujours le côté physique du marqueur extérieur, en mètres, bordure noire comprise et marge blanche exclue.

### ArUco

Configurez le dictionnaire et l'ID du marqueur réellement utilisé :

```json
{
  "vision": {
    "targeted_marker": {
      "type": "aruco",
      "length": 0.20,
      "id": 29,
      "aruco_dictionary": 16
    }
  }
}
```

Les dictionnaires supportés vont de `0` à `16`. La commande `generate_markers dictionaries` indique leurs noms et les IDs disponibles. Le dictionnaire `16` correspond à `DICT_ARUCO_ORIGINAL`.

### FARUco

Les presets intégrés proposent deux à cinq niveaux imbriqués : `FRACTAL_2L_6`, `FRACTAL_3L_6`, `FRACTAL_4L_6` et `FRACTAL_5L_6`.

```json
{
  "vision": {
    "targeted_marker": {
      "type": "faruco",
      "length": 1.792,
      "fractal_type": "FRACTAL_5L_6"
    }
  }
}
```

Ces extraits remplacent la section `vision` d'une configuration complète. La caméra, la calibration, le streaming et MAVLink restent à configurer.

Pour FARUco, `type`, `fractal_type` et `length` suffisent : le suivi sélectionne automatiquement les niveaux visibles du motif. Le générateur amont ne propose pas d'ID fractal personnalisable. Les IDs renvoyés pendant le suivi désignent les niveaux visibles : de `0` à `4` pour un motif à cinq niveaux. Le preset utilisé pour la génération doit correspondre au preset configuré dans le détecteur. Les anciennes configurations contenant `fractal_id: 0` restent acceptées pour compatibilité ; ce champ ne sélectionne pas un niveau.

## Installer le support FARUco

ArUco et les planches de calibration utilisent les dépendances habituelles d'Autolander. FARUco utilise la dépendance optionnelle [FArUco Bridge](https://github.com/PladsElsker/faruco-bridge).

Sur la machine qui exécutera le détecteur, installez les dépendances système de compilation et OpenCV indiquées dans le guide du bridge, puis, à la racine d'Autolander :

```bash
poetry install --with faruco
```

Le worker natif doit être compilé pour le système et l'architecture de cette machine. Pour utiliser Poetry, quittez au préalable un éventuel environnement Python ArduPilot actif avec `deactivate`. Chargez séparément ROS 2 lorsque vous utilisez la caméra Gazebo.

## Générer les marqueurs

Après l'installation du projet, `generate_markers` permet d'exporter des PDF à dimensions définies ou des PNG avec leur résolution d'impression :

```bash
poetry run generate_markers dictionaries
poetry run generate_markers aruco --id 29 -d 0 -l 0.20 -o generated_markers/aruco_29.pdf
poetry run generate_markers board -w 4 -hm 5 -l 0.03 -s 0.01 -d 16 -o generated_markers/calibration.pdf
poetry run generate_markers faruco -t FRACTAL_3L_6 -l 0.20 -o generated_markers/faruco.pdf
```

Les longueurs, séparations et marges sont exprimées en mètres. Les sous-commandes exposent leurs options avec `--help`.

| Option | Utilisation | Valeur par défaut |
| --- | --- | --- |
| `--length`, `-l` | Côté du marqueur ArUco, côté de chaque cellule pour une planche, ou côté du raster natif FARUco exporté avant marge ajoutée. | Obligatoire |
| `--margin` | Marge blanche ajoutée autour du contenu ou de la planche. | `0.01` m |
| `--dictionary`, `-d` | Dictionnaire ArUco pour un marqueur ou une planche. | `16` |
| `--dpi` | Résolution de génération ArUco ; minimum `150`. | `300` |
| `--border-bits` | Épaisseur de la bordure noire ArUco, en cellules ; minimum `1`. | `1` |
| `--fractal-type`, `-t` | Preset FARUco. | `FRACTAL_3L_6` |
| `--bit-size` | Pixels par cellule du niveau FARUco le plus interne ; minimum `2`. | `20` |

`--bit-size` règle la résolution du raster natif FARUco. La dimension imprimée dépend de l'export et de l'échelle d'impression.

### Vérifier la taille physique

Imprimez les PDF à **100 %**, sans ajustement à la page. Mesurez le contour noir extérieur avant de reporter sa taille dans `vision.targeted_marker.length`. Pour une planche de calibration, utilisez les mêmes dimensions de cellules, séparation et dictionnaire dans `calibrate_camera`.

Le raster FARUco fourni par le bridge contient déjà une bordure blanche native, conservée à l'export. Pour FARUco, la longueur du raster exporté comprend cette bordure ; la marge `--margin` s'ajoute encore autour. Il faut donc distinguer le contour noir du marqueur de la taille totale du document ou du PNG, et configurer le suivi avec la taille du contour noir effectivement imprimé.

Si le point d'entrée Poetry n'a pas encore été réinstallé, le module reste accessible avec les mêmes arguments :

```bash
PYTHONPATH=src poetry run python -m ui.marker_generation_cli --help
```

## Suivre les niveaux internes FARUco

Le suivi conserve un centre physique commun à toute la cible. Lorsque le contour extérieur sort du champ, un niveau interne visible peut prendre le relais. Un saut de plusieurs niveaux est possible si les niveaux intermédiaires ne sont pas utilisables.

La pose est calculée à partir des correspondances visibles, avec rejet des points aberrants. Les niveaux utilisent leurs dimensions propres dans le repère du marqueur extérieur. Le détecteur corrige également le repli à quatre coins de certains anciens workers, qui attribuaient les dimensions extérieures au contour d'un niveau interne.

Le choix s'appuie sur la qualité des observations et leur étendue dans l'image. Le plus petit niveau n'est pas sélectionné systématiquement : un motif qui occupe très peu de pixels fournit une mesure plus sensible aux erreurs de localisation de ses coins.

### Confirmation et perte de cible

L'acquisition et les changements de niveau demandent **trois images cohérentes**. Pendant la confirmation, une observation courante du niveau actif reste utilisable s'il est encore visible. Sinon, le résultat est temporairement `NOT_FOUND`. Une pose ancienne n'est pas republiée pour masquer la perte de détection.

Les paramètres sont regroupés dans `FArUcoDetectorConfig` :

| Paramètre | Valeur par défaut | Effet |
| --- | --- | --- |
| `min_marker_side_px` | `24.0` | Taille minimale des côtés du contour visible, en pixels. |
| `max_reprojection_error_px` | `3.0` | Erreur RMS maximale après estimation de pose, en pixels. |
| `transition_frames` | `3` | Images cohérentes nécessaires à l'acquisition et à un changement de niveau. |
| `max_position_jump_m` | `0.10` | Partie fixe de la limite de déplacement entre deux poses, en mètres. |
| `max_position_jump_ratio` | `0.25` | Partie de la limite proportionnelle à la profondeur précédente. |
| `lost_frames_before_reset` | `5` | Images sans pose utilisable avant de permettre une nouvelle acquisition. |

La limite de déplacement est `0,10 m + 25 % de la profondeur précédente`. Les contours doivent aussi conserver une marge de deux pixels dans l'image. Ces réglages doivent être évalués avec la résolution, la cadence et les mouvements du scénario utilisé.

Les axes de pose affichés sur la vidéo sont tronqués aux bords de l'image. Cela évite les avertissements répétés de `drawFrameAxes` lorsqu'une extrémité sort du champ.

## Cible FARUco du scénario Gazebo

Le scénario utilise `FRACTAL_5L_6`, un côté extérieur de **1,792 m**, le monde `simulation/worlds/iris_runway_faruco.sdf` et la configuration `simulation/config/autolanding_config.json`.

La texture `simulation/worlds/markers/faruco.png` mesure 1440 × 1440 pixels. Le marqueur noir occupe 1248 × 1248 pixels, avec une marge blanche native de 96 pixels par côté. Le support Gazebo mesure environ **2,06769 m**, marges comprises, pour obtenir un contour noir de 1,792 m.

Pour régénérer cette texture depuis la racine du dépôt :

```bash
poetry run python - <<'PY'
from faruco_bridge import generate_marker

generate_marker(
    fractal_type="FRACTAL_5L_6",
    output="simulation/worlds/markers/faruco.png",
    bit_size=4,
)
PY
```

Après avoir préparé SITL, ROS 2, les chemins de ressources Gazebo et le pont d'images selon la page [Simulation](Simulation), lancez le nouveau monde dans le terminal Gazebo :

```bash
gz sim -v4 -r simulation/worlds/iris_runway_faruco.sdf
```

Dans le terminal Autolander :

```bash
poetry run precision_landing simulation/config/autolanding_config.json --gz-simulation
```

Le nom interne du monde reste `iris_runway`, et le topic caméra reste `/world/iris_runway/model/iris_with_gimbal/model/gimbal/link/pitch_link/sensor/camera/image`. Pour la procédure complète du scénario versionné, consultez aussi `simulation/README.md` dans la même révision du dépôt que le code installé.

### Vérifications

Vérifiez le flux vidéo, les IDs de niveaux et la cohérence de la position pendant une approche et un éloignement. Si le suivi indique `NOT_FOUND`, contrôlez la visibilité du motif, le preset, la taille physique et la calibration, puis les seuils de qualité et de confirmation.

Les tests natifs couvrent les cinq niveaux et une séquence synthétique d'approche puis d'éloignement. Ils ne constituent pas une validation de vol SITL. La calibration conservée avec le scénario d'origine diffère des paramètres de la caméra Gazebo ; il faut une calibration correspondant aux images produites pour évaluer les distances.

## Repères dans le code

Les définitions communes sont regroupées dans `src/domain/markers.py` : `MarkerType`, `FractalType`, proportions des niveaux et règles des dictionnaires ArUco. Les chaînes des fichiers JSON sont converties en enums lors du chargement ou de la construction de la cible.

`TargetedMarker.requires_detector_pose` exprime la nécessité d'une pose calculée par le détecteur ; `MarkerDetection.has_pose` indique sa présence. Le service de suivi utilise ces propriétés pour éviter d'interpréter un contour interne comme un carré ayant la taille extérieure.

Les valeurs communes de génération — marges, DPI, bordures, résolution des cellules et formats d'export — sont définies dans `src/infrastructure/marker_generation/settings.py` et partagées avec la CLI.
