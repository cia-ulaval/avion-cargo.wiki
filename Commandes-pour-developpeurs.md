# Commandes pour développeurs

[Accueil](Home) · [Comment commencer ?](Comment-commencer-%3F) · [Structure du projet](Structure-du-projet)

Cette page regroupe les commandes utiles pour développer Autolander. Exécutez-les à la racine du dépôt de l’application, là où se trouvent `pyproject.toml` et `poetry.lock`.

Pour installer Python, Poetry ou les dépendances système, suivez d’abord [Comment commencer ?](Comment-commencer-%3F).

## Installer les dépendances

Sur un ordinateur de développement :

```bash
poetry install --with dev
```

Sur Raspberry Pi avec une caméra CSI, après avoir préparé Picamera2 et l’environnement Python selon le guide d’installation :

```bash
poetry install --with raspberry-pi
```

Pour développer et exécuter les tests sur le Pi, utilisez `poetry install --with raspberry-pi,dev`.

## Ajouter ou supprimer une dépendance

Remplacez `nom_du_paquet` et `nom_du_groupe` par les noms souhaités.

| Besoin | Commande |
| --- | --- |
| Ajouter une dépendance principale | `poetry add nom_du_paquet` |
| Ajouter une dépendance à un groupe | `poetry add --group nom_du_groupe nom_du_paquet` |
| Supprimer une dépendance principale | `poetry remove nom_du_paquet` |
| Supprimer une dépendance d’un groupe | `poetry remove --group nom_du_groupe nom_du_paquet` |

Par exemple, `poetry add --group dev flake8` ajoute Flake8 au groupe de développement. Ces commandes mettent à jour `pyproject.toml` et `poetry.lock` ; conservez les deux fichiers ensemble dans vos modifications.

## Exécuter les commandes du projet

Afficher les options des deux commandes principales :

```bash
poetry run calibrate_camera --help
poetry run precision_landing --help
```

La procédure et les paramètres de calibration sont décrits dans [Calibration de la caméra](Calibration-camera).

Lancer le suivi avec un fichier de configuration adapté à votre caméra, à votre cible et à votre liaison MAVLink :

```bash
poetry run precision_landing landing_config.json
```

Le chemin du JSON est obligatoire. `landing_config.json` est l’exemple Raspberry Pi du dépôt ; adaptez-le avant utilisation. Les champs et les chemins de calibration sont détaillés dans les [Annexes](Annexes).

Le lancement attend un contrôleur réel ou simulé. Pour préparer la liaison et la caméra, suivez [Utilisation réelle](Utilisation-reelle) ou [Simulation](Simulation). Autolander transmet la position de la cible sans sélectionner de mode de vol.

## Activer l’environnement Poetry dans le terminal

Sous Bash ou Zsh, activez l’environnement du projet pour utiliser ses commandes sans le préfixe `poetry run` :

```bash
eval "$(poetry env activate)"
```

Par exemple, une fois l’environnement activé :

```bash
calibrate_camera --help
```

Pour quitter cet environnement :

```bash
deactivate
```

## Formater et vérifier le code

Installez le groupe `dev` avant d’utiliser ces outils.

Appliquer le tri des imports avec isort et le formatage avec Black :

```bash
poetry run fmt
```

Vérifier le code sans le modifier :

```bash
poetry run fmt-check
```

Cette commande lance successivement isort, Black, Flake8 et Ruff, et s’arrête au premier échec. `poetry run flake8 .` permet de lancer Flake8 seul, mais ne remplace pas l’ensemble des vérifications.

## Exécuter les tests

Lancer la suite Python :

```bash
poetry run python -m pytest -q
```

Pour cibler les tests d’une commande, par exemple :

```bash
poetry run python -m pytest tests/ui/test_precision_landing_cli.py -q
```
