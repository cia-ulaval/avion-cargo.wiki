# Développement, tests et maintenance

[Accueil](Home.md) · [Architecture](Architecture.md) · [Dépannage](Depannage.md)

## Installer les outils

Depuis la racine, après vérification de l’environnement Python :

```bash
poetry install --without simulation
```

Le groupe `dev` contient pytest, pytest-cov, pytest-sugar, Black, Flake8, isort et Ruff. Ruff est déclaré, mais n’est pas exécuté par les scripts de formatage existants. Les dépendances principales et de simulation sont détaillées dans [Installation](Installation.md).

## Commandes disponibles

Les points d’entrée sont déclarés dans [pyproject.toml](../pyproject.toml) :

| Commande | Effet |
| --- | --- |
| `poetry run calibrate_camera --help` | Aide de calibration |
| `poetry run precision_landing --help` | Aide du suivi et de l’émission MAVLink |
| `poetry run fmt` | Exécuter isort puis Black sur le dépôt |
| `poetry run fmt-check` | Vérifier isort, Black puis Flake8 |
| `poetry run clean` | Supprimer récursivement des caches Python et répertoires vides |

[script.py](../script.py) raccorde les commandes de maintenance aux [scripts de formatage](../scripts/code-formatting.sh), de [vérification](../scripts/code-format-checking.sh) et au [nettoyeur](../scripts/project_cleaner.py).

`clean` est une commande de suppression, pas une vérification. Le nettoyeur saute `.git`, `.github` et `docs`, mais n’exclut pas explicitement `.venv`. Examiner son périmètre avant utilisation. Il n’est pas nécessaire pour exécuter les tests ou lire le wiki.

La configuration principale utilise des lignes de 120 caractères ; [isort.cfg](../isort.cfg) contient aussi un réglage historique de 88. Vérifier la configuration effectivement sélectionnée par isort avant de réorganiser le formatage du projet. Le script de vérification n’utilise pas `set -e` : lire les résultats des trois outils plutôt que le seul code final du script.

## Exécuter les tests

```bash
PYTHONPATH=src poetry run python -m pytest -q
```

Pour mesurer la couverture au besoin :

```bash
PYTHONPATH=src poetry run python -m pytest --cov=src --cov-report=term-missing
```

`PYTHONPATH=src` rend les imports `domain`, `application` et `infrastructure` disponibles depuis les sources. Il évite de dépendre uniquement d’une installation préalable du paquet. Si `.venv` est l’environnement préparé, on peut appeler explicitement `.venv/bin/python` à la place de `poetry run python` pour éviter la réutilisation d’un autre environnement déjà actif.

## Ce que couvrent les tests actuels

| Fichier | Vérifications principales |
| --- | --- |
| [test_models.py](../tests/domain/test_models.py) | Bornes des dictionnaires, longueur physique, angles de pose, matrice non finie |
| [test_configuration_validator.py](../tests/utils/validators/test_configuration_validator.py) | Configuration UDP, cohérence série, types booléens/entiers, clés inconnues et dictionnaires |
| [test_autolander_configuration_reader.py](../tests/infrastructure/persistence/test_autolander_configuration_reader.py) | Construction des dataclasses et résolution relative des chemins |
| [test_calibration_repository.py](../tests/infrastructure/persistence/test_calibration_repository.py) | Sauvegarde et rechargement NPZ |
| [test_camera_calibration_service.py](../tests/application/test_camera_calibration_service.py) | Ordre collecte → calcul → sauvegarde avec doublures |
| [test_tracking_service.py](../tests/application/test_tracking_service.py) | Absence de cible, première détection, annotations et conversion des axes |
| [test_drone_autolanding_service.py](../tests/application/test_drone_autolanding_service.py) | Choix de l’altitude autour de 4,5 m et composition de la télémétrie |

Les fixtures partagées se trouvent dans [conftest.py](../tests/conftest.py). Certains fichiers de calibration des fixtures sont de simples placeholders destinés au contrôle du chemin ; les tests qui les utilisent ne vérifient pas la validité optique d’un YAML.

La suite ne couvre pas une calibration OpenCV complète avec images, la détection réelle sur une caméra, les messages MAVLink encodés et reçus par un firmware, le serveur WebRTC en fonctionnement, ROS 2, ni le cycle d’arrêt complet.

### Vérifications réalisées pour ce wiki

Sur le dépôt consulté pendant la rédaction :

- **26 tests réussis**, avec `PYTHONPATH=src .venv/bin/python -m pytest -q`.
- Aides des deux modules CLI exécutées sans matériel.
- Chargement de la calibration YAML fournie vérifié : `640 × 480`.
- Trois configurations de `docs/examples` lues avec le validateur et le repository du projet.
- Exemples de génération exécutés dans un dossier temporaire : 20 marqueurs de mire et cible ID 29 redétectés, NPZ de caméra idéale rechargé.
- Liens internes et ancres vérifiés ; syntaxe des blocs Bash/Zsh, Python et JSON contrôlée.
- Rejet de `dictionary_id=16` par le moteur de calibration confirmé ; valeurs OpenCV comparées à la table interne.
- Dialectes Pymavlink `v10` et `v20` inspectés pour vérifier la présence des arguments de position étendus.

Environnement de ces vérifications : Python `3.12.3` et OpenCV `4.13.0`. Aucune nouvelle installation complète n’a été validée. L’import ROS 2 n’était pas utilisable dans le terminal de vérification tel qu’il était chargé. Aucun essai caméra, serveur WebRTC, Gazebo/SITL ou vol réel n’a été exécuté pour produire cette documentation.

## Ajouter ou modifier un composant

| Évolution | Points de départ |
| --- | --- |
| Nouvelle source vidéo | Implémenter `Camera`, puis adapter `build_camera` et sa configuration |
| Nouveau transport MAVLink | Implémenter l’initialisation de liaison et vérifier le schéma JSON |
| Algorithme de détection ou pose | Contrats `MarkerDetector` / `PoseEstimator`, puis fabrique `TrackingService.create` |
| Nouveau champ de télémétrie | Modèle, mise à jour MAVLink, `_build_telemetry_payload`, puis modules frontend |
| Paramètre utilisateur | Validateur, lecteur, dataclass, utilisation effective et documentation |
| Arrêt contrôlé et péremption | Boucles de `DroneAutolandingService`, buffers, cycle asyncio et adaptateurs |

Faire accompagner une modification de comportement par un test de son effet observable. Pour une évolution matérielle ou de protocole, ajouter un résultat d’intégration à la suite unitaire. Les principaux travaux identifiés sont regroupés dans [Dépannage et limites](Depannage.md#limites-à-traiter-dans-le-code).

## Dépendances et fichiers produits

Utiliser `poetry add` / `poetry remove` pour modifier les dépendances et conserver `pyproject.toml` avec `poetry.lock`. Le dépôt n’emploie ni `package.json` ni outil de compilation frontend.

[.gitignore](../.gitignore) exclut entre autres `.venv`, les caches, journaux, vidéos, images PNG/JPEG, tableaux NPZ/NPY et CSV. Les calibrations générées et preuves d’essai ne seront donc pas ajoutées automatiquement à Git. Prévoir leur archivage et consigner leur emplacement dans la [fiche d’essai](Fiche-essai.md).

## Maintenir le wiki

Les pages sont dans `docs`, avec des noms sans espaces pour simplifier les liens. Pour ajouter une page :

1. Créer un Markdown avec un titre et un lien vers `Home.md`.
2. Mettre à jour [README.md](README.md) et [_Sidebar.md](_Sidebar.md).
3. Utiliser des liens relatifs entre pages et vers les fichiers source.
4. Vérifier les commandes, les exemples JSON et les sections citées après une évolution de code.
5. Identifier les recommandations et les essais proposés séparément des résultats réellement obtenus.

Ce dossier est directement lisible dans GitHub. Un wiki GitHub hébergé séparément possède son propre dépôt : publier une copie demanderait d’adapter les liens `../src`, `../tests` et autres liens vers le dépôt principal, ainsi que les chemins de pages attendus par ce wiki. La présente tâche fournit la documentation dans `docs` ; aucune publication externe n’est requise pour la consulter.
