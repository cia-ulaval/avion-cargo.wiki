# Calibration de la caméra

[Accueil](Home.md) · [Configuration](Configuration.md) · [Utilisation réelle](Utilisation-reelle.md)

## Pourquoi calibrer ?

La calibration fournit la matrice intrinsèque `K`, les coefficients de distorsion et la résolution de référence. L’[estimateur de pose](../src/infrastructure/vision/opencv_pose_estimator.py) les utilise avec la longueur réelle du marqueur pour calculer une translation en mètres.

Conserver le même ensemble caméra, objectif, mise au point, cadrage et résolution entre calibration et utilisation. Après un changement optique ou de mode de capture, vérifier à nouveau la calibration. Le YAML fourni concerne une configuration particulière ; son nom ne signifie pas qu’il convient à toutes les caméras Raspberry Pi.

## Dictionnaires et limitation actuelle

La CLI affiche `-d 16` par défaut et annonce une plage `0..16`. Pourtant, le [moteur de calibration](../src/infrastructure/vision/opencv_gridboard_calibration_engine.py) utilise la [table interne](../src/utils/common/aruco_dico_id_to_name.py) suivante, différente des constantes OpenCV que le collecteur emploie directement :

| `-d` | Dictionnaire du collecteur d’images | Dictionnaire du moteur de calibration |
| --- | --- | --- |
| 0 | `DICT_4X4_50` | `DICT_4X4_50` |
| 1 | `DICT_4X4_100` | `DICT_5X5_50` |
| 2 | `DICT_4X4_250` | `DICT_6X6_50` |
| 3 | `DICT_4X4_1000` | `DICT_7X7_50` |
| 4 | `DICT_5X5_50` | `DICT_ARUCO_ORIGINAL` |
| 5 à 16 | Constante OpenCV correspondante | Rejet à la construction du moteur |

**Utiliser explicitement `-d 0` avec une mire `DICT_4X4_50` pour le parcours actuel.** La valeur par défaut `16` provoque un `ValueError`. Changer seulement le motif imprimé ne résout pas la divergence pour les valeurs 1 à 4.

Le dictionnaire de la mire de calibration peut être différent de celui du marqueur d’atterrissage : les paramètres intrinsèques caractérisent la caméra. Une calibration obtenue avec une mire `DICT_4X4_50` peut donc servir au suivi d’une cible `DICT_ARUCO_ORIGINAL`.

## Préparer une mire

Le programme attend une **GridBoard ArUco**, avec le nombre de colonnes/lignes, le côté des marqueurs et leur espacement. Un seul grand marqueur d’atterrissage ne remplace pas cette mire.

Exemple de génération pour quatre colonnes, cinq lignes, des marqueurs de 30 mm et des espacements de 10 mm :

```bash
poetry run python - <<'PY'
import cv2

dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
board = cv2.aruco.GridBoard((4, 5), 0.03, 0.01, dictionary)
image = board.generateImage((750, 950), marginSize=0, borderBits=1)
image = cv2.copyMakeBorder(image, 50, 50, 50, 50, cv2.BORDER_CONSTANT, value=255)
if not cv2.imwrite("mire-calibration.png", image):
    raise RuntimeError("Échec de sauvegarde de la mire")
print("Mire enregistrée : mire-calibration.png")
PY
```

À l’impression, le rectangle comprenant la grille, sans la marge blanche extérieure, doit mesurer **150 × 190 mm**. Mesurer les carrés et les espaces sur le tirage ; ajuster l’échelle d’impression si nécessaire. Fixer la mire à plat sur un support rigide. Le PNG est un résultat local ignoré par `.gitignore`.

## Lancer la capture

Pour une webcam OpenCV :

```bash
poetry run calibrate_camera -w 4 -hm 5 -l 0.03 -s 0.01 -d 0 \
  --cam-id 0 --width 640 --height 480 --fps 25
```

Pour une caméra Raspberry Pi :

```bash
poetry run calibrate_camera -w 4 -hm 5 -l 0.03 -s 0.01 -d 0 \
  --picam --width 640 --height 480 --fps 25
```

La fenêtre OpenCV doit être visible et avoir le focus clavier. Une session SSH sans affichage ne suffit pas à cette interface ; aucun drapeau CLI de capture sans interface graphique n’est fourni.

1. Présenter la mire entière et vérifier les contours/identifiants dessinés.
2. Appuyer sur **`c`** pour conserver une image. La capture est ignorée si aucun marqueur n’est détecté.
3. Varier position dans l’image, distance et inclinaison, en gardant des images nettes et des marqueurs lisibles. Une série d’images quasi identiques renseigne peu sur l’optique.
4. Appuyer sur **Échap** pour terminer la collecte et calculer la calibration.
5. Relever le chemin du fichier et le rapport affiché dans le terminal.

Le code ne fixe pas un nombre minimal sérieux de vues : il rejette seulement l’absence de vue exploitable avant d’appeler OpenCV. La réussite numérique ne suffit donc pas à accepter la calibration.

## Référence des options

| Option | Description | Valeur par défaut |
| --- | --- | --- |
| `-w` | Nombre de marqueurs en largeur | Obligatoire |
| `-hm` | Nombre de marqueurs en hauteur | Obligatoire |
| `-l` | Côté d’un marqueur en mètres | Obligatoire |
| `-s` | Espacement entre marqueurs en mètres | Obligatoire |
| `-d` | Dictionnaire ; utiliser `0` dans le parcours actuel | `16`, actuellement incompatible |
| `--rs` | Raffinement des détections à partir de la mire | Désactivé |
| `--zt` | Fixer la distorsion tangentielle à zéro | Désactivé |
| `--pc` | Fixer le point principal pendant la calibration | Désactivé |
| `-a` | Fixer le rapport `fx/fy` | Non fixé |
| `--picam` | Utiliser Picamera2 | Désactivé |
| `--cam-id` | Index OpenCV | `0` |
| `--width`, `--height` | Résolution demandée | `640`, `480` |
| `--fps` | Cadence demandée | `30` |
| `-h`, `--help` | Afficher l’aide | — |

Les options de contraintes optiques sont facultatives ; les activer seulement si elles correspondent au modèle de caméra. La CLI de calibration n’a ni argument de configuration JSON ni option `--gz-simulation`.

## Résultats et formats

Le [service de calibration](../src/application/camera_calibration_service.py) enchaîne collecte, calcul et sauvegarde. Le [repository](../src/infrastructure/persistence/calibration_repository.py) écrit, dans le dossier de travail courant :

```text
calibration_results/calibration_AAAA-MM-JJ_HH-MM-SS.npz
```

Le rapport terminal contient la date, la résolution, les matrices, le rapport d’aspect éventuel et l’erreur de reprojection. Le NPZ ne conserve pas tous ces éléments : archiver aussi le rapport terminal dans la fiche d’essai.

| Format | Clés chargées |
| --- | --- |
| NPZ | `camera_matrix`, `camera_distortion_matrix` ou `dist_coeffs`, `camera_width` ou `width`, `camera_height` ou `height` |
| YAML OpenCV | `camera_matrix`, `dist_coeffs`, `resolution_width`, `resolution_height` |

La sortie NPZ écrit les deux variantes de noms pour les dimensions et la distorsion. Utiliser une extension `.npz` en minuscules ; le chargeur distingue cette extension exactement et traite les autres cas comme du YAML OpenCV. Un YAML ROS `CameraInfo` n’est pas directement ce format.

Le [YAML inclus](../calibration_results/pi_camera_calibration.yaml) indique `640 × 480` et une erreur d’environ `0,258 px`. Ce résultat concerne uniquement sa calibration d’origine. Le README propose comme repère une erreur ≤ 1 px ; cela ne garantit pas une précision d’atterrissage.

## Accepter et utiliser une calibration

Mettre `camera.calibration_filepath` à jour, puis faire le [contrôle de chargement](Configuration.md#vérifier-un-fichier-sans-connecter-de-matériel). Avec une cible de taille connue, comparer ensuite la profondeur et les déplacements latéraux estimés à des mesures physiques, au centre et sur les côtés de l’image.

Consigner la résolution réellement obtenue, le montage optique, l’erreur et les écarts mesurés. Pour une caméra virtuelle, consulter la section [calibration simulée](Simulation.md#calibration-de-la-caméra-simulée).
