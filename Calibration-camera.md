# Calibration de la caméra

La calibration apprend au logiciel comment votre caméra forme une image. Elle permet notamment de tenir compte de la focale et de la déformation due à l’objectif. AUTOLANDER combine ces informations avec la taille réelle du marqueur pour estimer sa position en mètres.

Faites cette opération avant la première utilisation, puis à nouveau si vous changez la caméra, l’objectif, la mise au point ou le cadrage. Gardez la même configuration optique pour la calibration et les essais. Une calibration trouvée dans le dépôt sert d’exemple : elle ne remplace pas celle de votre caméra.

## 1. Préparer la caméra et le poste de travail

Terminez d’abord l’[installation du projet](Comment-commencer-%3F). Il vous faut une caméra fonctionnelle, une imprimante, une règle précise et un support rigide pour la mire. Cette procédure fonctionne avec une webcam prise en charge par OpenCV ou, sur Raspberry Pi, une caméra prise en charge par Picamera2.

Le programme ouvre une fenêtre et attend des touches du clavier. Lancez-le depuis un bureau graphique ; sur le Pi, prévoyez un écran et un clavier ou une session graphique distante fonctionnelle. Une connexion SSH en mode texte suffit pour faire tourner AUTOLANDER, mais pas pour cette collecte interactive.

Depuis le dossier du projet, vérifiez que la commande est disponible :

```bash
cd ~/autolander
poetry run calibrate_camera --help
```

Pour une caméra Pi, vous pouvez aussi vérifier sa détection après l’installation de Picamera2 et de ses dépendances système :

```bash
poetry run python -c 'from picamera2 import Picamera2; print(Picamera2.global_camera_info())'
```

Installez la caméra dans des conditions proches de l’utilisation prévue. Évitez de modifier sa mise au point entre la collecte et les essais. La commande actuelle ne propose pas de réglage de mise au point : si votre caméra possède un autofocus, vérifiez comment le maintenir stable avec ses outils de configuration.

## 2. Créer et imprimer la mire

La mire attendue est une **GridBoard ArUco** : une grille de petits marqueurs dont on connaît les dimensions et l’espacement. Le grand marqueur posé au sol pour l’atterrissage sert à une autre étape. Le principe de la calibration avec cette grille est décrit dans la [documentation OpenCV](https://docs.opencv.org/4.x/da/d13/tutorial_aruco_calibration.html).

Voici une mire de **4 colonnes et 5 lignes**, avec des marqueurs de **30 mm** séparés par **10 mm**. Elle utilise le dictionnaire `DICT_ARUCO_ORIGINAL`, soit `16` dans les commandes du projet. Les dictionnaires disponibles sont expliqués dans les [Annexes](Annexes).

```bash
poetry run python - <<'PY'
import cv2

dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_ARUCO_ORIGINAL)
board = cv2.aruco.GridBoard((4, 5), 0.03, 0.01, dictionary)
image = board.generateImage((750, 950), marginSize=0, borderBits=1)
image = cv2.copyMakeBorder(image, 50, 50, 50, 50, cv2.BORDER_CONSTANT, value=255)
if not cv2.imwrite("mire-calibration.png", image):
    raise RuntimeError("Impossible d’enregistrer la mire")
print("Mire enregistrée dans mire-calibration.png")
PY
```

Imprimez le PNG en conservant ses proportions. **Le rectangle de la grille doit mesurer 150 × 190 mm, sans compter la marge blanche extérieure.** Le format en pixels du PNG ne règle pas à lui seul la taille d’impression.

Mesurez plusieurs côtés de marqueurs et plusieurs espaces sur le tirage. Le côté comprend la bordure noire, sans la marge blanche. Ajustez l’impression si vous ne retrouvez pas les 30 mm et 10 mm attendus, puis fixez la feuille bien à plat. Une feuille courbée ou un tirage redimensionné fausse les dimensions de référence.

Si vous utilisez une autre GridBoard, les paramètres de la commande doivent correspondre à cette grille, y compris son dictionnaire et ses identifiants. La commande construit une grille avec les identifiants successifs à partir de 0 ; elle ne propose pas de liste d’identifiants personnalisée.

## 3. Collecter les images

Pour une webcam, avec l’exemple de mire ci-dessus :

```bash
poetry run calibrate_camera -w 4 -hm 5 -l 0.03 -s 0.01 -d 16 \
  --cam-id 0 --width 640 --height 480 --fps 25
```

Pour une caméra Raspberry Pi :

```bash
poetry run calibrate_camera -w 4 -hm 5 -l 0.03 -s 0.01 -d 16 \
  --picam --width 640 --height 480 --fps 25
```

La résolution `640 × 480` est un exemple. Choisissez celle que vous comptez utiliser pour le suivi, dans les capacités de votre caméra.

1. Placez la mire face à la caméra. Vérifiez que l’image est nette et que des contours et identifiants apparaissent sur les marqueurs.
2. Cliquez dans la fenêtre pour lui donner le focus clavier, puis appuyez sur **`c`** pour conserver une image. Le compteur de captures augmente. Sans marqueur détecté, la capture est ignorée.
3. Déplacez la mire vers les différents coins et le centre de l’image. Faites varier la distance et inclinez-la dans plusieurs directions, en conservant des marqueurs lisibles et sans flou de mouvement.
4. Constituez une série variée, par exemple une quinzaine à une vingtaine de vues nettes. Gardez autant que possible toute la mire visible.
5. Appuyez sur **Échap** pour terminer la collecte et lancer le calcul.

Le calcul exige **au moins six vues exploitables et distinctes**, avec **au moins quatre marqueurs de la grille par vue**. Les vues presque identiques et celles qui ne contiennent pas assez de marqueurs utiles sont écartées. Le compteur de captures peut donc être supérieur au nombre de vues retenues. Toutes les images doivent avoir la même résolution.

Si le terminal indique `Not enough usable frames for calibration`, recommencez en variant davantage les positions et en montrant mieux la mire. Les captures restent en mémoire pendant la session ; cette commande ne crée pas de dossier de photos à reprendre ultérieurement.

## 4. Lire et conserver le résultat

Le terminal affiche un rapport et le chemin d’un fichier de ce type :

```text
calibration_results/calibration_AAAA-MM-JJ_HH-MM-SS_microsecondes.npz
```

Ce dossier est créé dans le répertoire depuis lequel vous avez lancé la commande, ici `~/autolander`.

| Résultat | Comment le lire |
| --- | --- |
| `Image size` | Résolution réellement utilisée pour les images de calibration. |
| `Camera matrix (K)` | Paramètres qui relient les coordonnées de l’image à la géométrie de la caméra. |
| `Distortion coefficients (D)` | Paramètres du modèle de déformation de l’objectif. |
| `Average reprojection error` | Écart de reprojection rapporté par OpenCV, exprimé en pixels. Une valeur plus faible indique un meilleur ajustement aux images collectées. |
| `Aspect ratio` | Rapport `fx/fy` imposé, uniquement si vous avez utilisé l’option `-a`. |

Le README du projet propose une erreur de reprojection **au plus égale à 1 pixel** comme repère. Ce n’est pas une garantie de précision d’atterrissage : des vues peu variées peuvent donner un bon score tout en décrivant mal la caméra. Une erreur élevée invite à revoir la netteté, les dimensions de la mire, sa planéité et la diversité des vues.

Le fichier NPZ contient les matrices, les dimensions, la date, l’erreur et le rapport d’aspect éventuel. Conservez aussi une note avec la caméra, l’objectif, la mise au point, la mire utilisée et les conditions de collecte. Les structures NPZ et YAML prises en charge sont décrites dans les [Annexes](Annexes).

## 5. Utiliser la calibration dans AUTOLANDER

Dans votre fichier JSON, remplacez `camera.calibration_filepath` par le chemin du NPZ créé. Par exemple, si le JSON se trouve directement dans `~/autolander` :

```json
"calibration_filepath": "calibration_results/calibration_AAAA-MM-JJ_HH-MM-SS_microsecondes.npz"
```

Remplacez ce nom illustratif par le vrai nom du fichier. **Un chemin relatif est calculé à partir du dossier contenant le JSON.** Si vous rangez le JSON ailleurs, adaptez le chemin ou utilisez un chemin absolu.

Lors du suivi, AUTOLANDER demande à la caméra la résolution enregistrée dans la calibration. Si les images reçues ont une autre taille, le suivi s’arrête avec une erreur. Certaines webcams ne respectent pas toutes les résolutions demandées ; le rapport de calibration et les dimensions réellement capturées font foi.

Avant un essai de vol, placez le marqueur d’atterrissage à plusieurs distances connues. Vérifiez que les distances estimées restent cohérentes, au centre comme sur les côtés de l’image, avec la bonne taille de marqueur dans le JSON. La page [Utilisation réelle](Utilisation-reelle) décrit cette vérification au banc. Pour la caméra virtuelle de Gazebo, suivez la page [Simulation](Simulation).

## Options de la commande

| Option | Rôle | Valeur par défaut |
| --- | --- | --- |
| `-w` | Nombre de colonnes de marqueurs. | Obligatoire |
| `-hm` | Nombre de lignes de marqueurs. | Obligatoire |
| `-l` | Côté d’un marqueur, en mètres. | Obligatoire |
| `-s` | Espace entre deux marqueurs, en mètres. | Obligatoire |
| `-d` | Dictionnaire de la mire, de `0` à `16`. | `16` |
| `--cam-id` | Index de la webcam OpenCV. | `0` |
| `--picam` | Utiliser Picamera2. | Désactivé |
| `--width`, `--height` | Résolution demandée. | `640`, `480` |
| `--fps` | Cadence demandée. | `30` |
| `--rs` | Affiner les détections avec la géométrie de la mire. | Désactivé |
| `--zt` | Imposer une distorsion tangentielle nulle. | Désactivé |
| `--pc` | Fixer le point principal pendant le calcul. | Désactivé |
| `-a` | Imposer un rapport `fx/fy`. | Non imposé |
| `-h`, `--help` | Afficher l’aide. | — |

Pour une première calibration, gardez les contraintes optiques `--zt`, `--pc` et `-a` désactivées, sauf si vous avez une raison liée à votre caméra de les imposer. Cette commande reçoit ses paramètres directement ; elle ne lit pas le JSON d’atterrissage.
