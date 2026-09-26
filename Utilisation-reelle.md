# Utilisation réelle

[Accueil](Home) · [Comment commencer ?](Comment-commencer-%3F) · [Calibration de la caméra](Calibration-camera) · [Résumé](Resume)

Cette page accompagne la préparation d’un Raspberry Pi embarqué, sa connexion au contrôleur de vol et l’utilisation d’Autolander depuis le sol. L’environnement de développement actuel est Ubuntu ; **Raspberry Pi OS est la plateforme embarquée visée**. Les étapes matérielles restent à vérifier sur le Pi, la caméra et le contrôleur effectivement choisis.

Autolander observe la cible et transmet sa position. Le pilote ou la mission du contrôleur de vol gère l’armement, les modes et l’atterrissage. L’interface web permet de suivre la vidéo et les mesures.

## 1. Réunir le matériel

| Élément | Ce qu’il faut préparer |
| --- | --- |
| Raspberry Pi | Raspberry Pi OS, stockage, alimentation adaptée et installation Python décrite dans [Comment commencer ?](Comment-commencer-%3F). |
| Caméra | Caméra CSI compatible Picamera2 avec la bonne nappe, ou webcam USB compatible OpenCV ; fixation rigide et vue dégagée vers le sol. |
| Contrôleur de vol | Firmware prenant en charge les mesures de précision MAVLink. Les paramètres ci-dessous concernent ArduCopter ; une intégration QuadPlane ou autre firmware demande sa propre procédure. |
| Liaison Pi–contrôleur | UART aux niveaux compatibles ou câble USB de données, selon les ports disponibles. |
| Cible | Marqueur ArUco plan, au bon dictionnaire et ID, dont le côté a été mesuré. |
| Poste au sol | Terminal SSH, navigateur compatible WebRTC et moyen de commander le véhicule : radiocommande ou station sol adaptée. |
| Réseau Pi–sol | Réseau local Wi-Fi ou Ethernet permettant au poste de joindre le Pi. Pour les essais embarqués, prévoir la couverture nécessaire. |

```mermaid
flowchart LR
    C[Caméra] -->|CSI ou USB| P[Raspberry Pi : Autolander]
    P <-->|MAVLink par UART ou USB| F[Contrôleur de vol]
    S[Poste au sol] -->|SSH : démarrage et arrêt| P
    P -->|Réseau local : vidéo et télémétrie| S
    R[Commande pilote ou station sol] --> F
```

La liaison de télémétrie du contrôleur et le réseau vidéo du Pi sont distincts. Une radio MAVLink ne transporte pas automatiquement le flux WebRTC d’Autolander. Commencez les vérifications au banc, appareil désarmé et hélices retirées.

## 2. Préparer le Pi et l’accès SSH

Installez Raspberry Pi OS et configurez un nom de machine, un utilisateur et le réseau. Activez SSH dans Raspberry Pi Imager lors de la préparation, ou depuis les réglages du Pi. Le [guide d’accès distant Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html#ssh) détaille ces possibilités. Ne supposez pas que le compte s’appelle `pi` : utilisez celui que vous avez créé.

Sur le Pi, `hostname -I` affiche ses adresses réseau. Depuis le poste au sol, en remplaçant les deux valeurs :

```bash
ssh UTILISATEUR@ADRESSE_DU_PI
```

Dans cette session, suivez [Comment commencer ?](Comment-commencer-%3F) pour préparer `~/autolander`, Poetry et les dépendances caméra. Toutes les commandes Autolander de la suite se lancent **sur le Pi**, dans ce dossier.

Pour garder une session de travail malgré une coupure SSH, installez `tmux` sur le Pi :

```bash
sudo apt install tmux
```

## 3. Relier le Pi au contrôleur de vol

### Choisir et configurer la liaison

Avec **USB**, branchez un câble de données et identifiez le périphérique exposé, par exemple `/dev/ttyACM0`. Un nom dans `/dev/serial/by-id/`, lorsqu’il existe, permet de mieux identifier l’appareil qu’un numéro susceptible de changer.

Avec **UART**, reliez TX du Pi à RX du contrôleur, RX du Pi à TX du contrôleur, et leurs masses. Consultez le brochage des deux modèles avant de préparer le câble ; le port de télémétrie ne constitue pas une alimentation universelle pour le Pi. Le [guide de connexion ArduPilot–Raspberry Pi](https://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html) présente ce montage.

Les UART du Pi utilisent des signaux **3,3 V**. Le port disponible et ses broches dépendent du modèle, notamment sur le Pi 5 : ne supposez pas que `/dev/serial0` désigne toujours les mêmes broches. Suivez la [configuration UART de Raspberry Pi](https://www.raspberrypi.com/documentation/computers/configuration.html#configuring-uarts).

Sur Raspberry Pi OS, lancez :

```bash
sudo raspi-config
```

Dans les options d’interface série, désactivez la console de connexion sur le port série et activez le matériel UART. Redémarrez le Pi si demandé, puis reconnectez-vous en SSH.

Vérifiez le périphérique que vous comptez utiliser, par exemple :

```bash
ls -l /dev/serial0
id
```

Si l’accès est réservé au groupe `dialout` et que votre utilisateur n’en fait pas partie :

```bash
sudo usermod -aG dialout "$USER"
```

Déconnectez-vous puis reconnectez-vous pour que le groupe soit pris en compte. Adaptez le nom du groupe aux permissions affichées ; il n’est pas nécessaire de lancer Autolander avec `sudo`.

### Préparer ArduCopter

Dans la station sol, identifiez le port du contrôleur réellement relié au Pi. Configurez ce port pour **MAVLink 2** et choisissez un débit supporté aux deux extrémités. Le débit du JSON est en bauds, par exemple `921600` ; l’interface de paramètres ArduPilot peut employer une valeur abrégée, à vérifier pour le paramètre `SERIALx_BAUD`. Le `x` dépend du contrôleur et du connecteur utilisés.

Pour l’atterrissage de précision ArduCopter :

1. Réglez `PLND_ENABLED = 1`, puis redémarrez le contrôleur pour faire apparaître les paramètres.
2. Réglez `PLND_TYPE = 1` pour recevoir les mesures MAVLink d’Autolander.
3. Vérifiez le montage et les compensations de position/orientation. Autolander transforme déjà la mesure avec `camera.mount` ; évitez d’appliquer deux fois la même correction.
4. Définissez le comportement en cas de perte de cible, notamment `PLND_STRICT`, puis vérifiez-le en simulation avant les essais réels.

Suivez la [documentation Precision Landing and Loiter](https://ardupilot.org/copter/docs/precision-landing-and-loiter.html) correspondant au firmware installé pour les autres conditions et paramètres. Autolander ne configure pas ces réglages à votre place.

## 4. Préparer la caméra et le JSON

Avec Picamera2, vérifiez que la caméra est visible :

```bash
cd ~/autolander
poetry run python -c 'from picamera2 import Picamera2; print(Picamera2.global_camera_info())'
```

Effectuez ensuite la [calibration](Calibration-camera) depuis une session graphique, avec la résolution et l’optique prévues. Le lancement courant d’Autolander pourra, lui, se faire par SSH sans bureau graphique.

Créez une configuration locale à partir de l’exemple de l’application :

```bash
cd ~/autolander
cp landing_config.json local-real.json
```

Ouvrez `local-real.json` dans votre éditeur et adaptez les champs suivants :

| Réglage | Valeur à mettre pour votre montage |
| --- | --- |
| `camera.use_picamera` | `true` pour CSI/Picamera2 ; `false` pour une webcam OpenCV. |
| `camera.id` | Index OpenCV si vous utilisez une webcam. |
| `camera.calibration_filepath` | Votre fichier NPZ ou YAML ; chemin relatif au dossier du JSON. |
| `camera.mount` | Rotation et décalage de votre caméra par rapport au véhicule, selon les [Annexes](Annexes#montage-de-la-caméra-et-repères). |
| `vision.targeted_marker` | Dictionnaire, ID et côté réel du marqueur en mètres. |
| `drone_connection.use_serial` | `true` pour UART ou USB série. |
| `drone_connection.address` | Périphérique identifié, par exemple `/dev/serial0` ou `/dev/ttyACM0`. |
| `drone_connection.port` | `null` pour la liaison série. |
| `drone_connection.baud_rate` | Débit convenu avec le contrôleur. |
| `streaming.host` | Ajoutez `"host": "0.0.0.0"` dans `streaming` pour accéder à l’interface depuis le poste au sol. |
| `streaming.port` | Par exemple `8085`. |

Le réglage réseau mérite attention : sans `streaming.host`, le serveur écoute sur `127.0.0.1` et n’est accessible que depuis le Pi. Réservez l’accès distant au réseau prévu pour l’essai. Les possibilités d’authentification et de HTTPS sont expliquées dans les [Annexes](Annexes#interface-et-streaming).

Vous pouvez laisser `camera.gz_simulation` absent et lancer sans `--gz-simulation`. Avant de brancher le matériel, utilisez le [contrôle du JSON et de la calibration](Annexes#vérifier-le-fichier-avant-de-brancher-le-matériel) avec `local-real.json`.

## 5. Lancer au banc depuis le poste au sol

Allumez le contrôleur et le Pi. Connectez-vous par SSH, puis ouvrez une session persistante :

```bash
tmux new -s autolander
cd ~/autolander
poetry run precision_landing local-real.json
```

Autolander valide les fichiers, ouvre MAVLink et attend le heartbeat du contrôleur avant d’ouvrir la caméra et le serveur web. Sans heartbeat, la connexion échoue après environ dix secondes. Le code utilise déjà MAVLink 2 : aucune variable `MAVLINK20` n’est nécessaire.

Pour quitter la session tmux tout en laissant le programme actif, faites **Ctrl+B**, puis **D**. Après reconnexion SSH, retrouvez-la avec :

```bash
tmux attach -t autolander
```

### Ouvrir l’interface

Dans le navigateur du poste au sol, ouvrez `http://ADRESSE_DU_PI:8085`, en adaptant l’adresse et le port, puis cliquez sur **Start stream**. Avec une configuration TLS, utilisez l’adresse HTTPS correspondante.

Le poste et le Pi doivent pouvoir échanger les flux WebRTC directement. L’accès à la page HTTP ne suffit pas : des règles de pare-feu ou l’isolation entre clients Wi-Fi peuvent bloquer la vidéo et les données. Aucun serveur STUN/TURN n’est configuré. Un tunnel SSH limité au port HTTP ne transporte pas à lui seul l’ensemble du flux vidéo.

### Vérifier les mesures

1. Présentez la bonne cible. Vérifiez l’ID, une image qui se renouvelle et des distances cohérentes avec les mesures au banc.
2. Déplacez la cible selon des directions connues. Contrôlez les signes des coordonnées caméra et véhicule, particulièrement après un changement de fixation.
3. Masquez puis retrouvez la cible. Le suivi doit passer à `NOT_FOUND`, puis reprendre sans relancer le programme.
4. Vérifiez le heartbeat et les données du contrôleur dans l’interface. La connexion WebRTC et la connexion MAVLink sont deux états distincts.
5. Confirmez la réception et l’utilisation des messages de cible côté contrôleur, avec la station sol ou les journaux appropriés au firmware. Une cible dessinée sur l’image confirme seulement la détection locale.

## 6. Opérer pendant un essai réel

Avant de passer au vol, reprenez les points de la page [Résumé](Resume). Les mesures et leur réception doivent déjà être vérifiées au banc, et le comportement du contrôleur en cas de perte de cible doit être connu.

Démarrez Autolander et son affichage avant la manœuvre. Le pilote ou la mission place ensuite le véhicule dans la situation prévue et engage le mode d’atterrissage approprié. L’observateur suit la visibilité de la cible, les positions et la télémétrie. Les indicateurs de modes dans l’interface sont en lecture seule.

Si la cible disparaît, Autolander continue à la chercher et cesse de publier sa position. Les positions trop anciennes expirent après une seconde ; la liaison MAVLink est considérée perdue après trois secondes sans heartbeat. Une panne de capture ou d’une tâche peut arrêter le service avec une erreur dans le terminal. Dans tous ces cas, la réaction du véhicule dépend du contrôleur et des commandes du pilote.

## 7. Terminer l’utilisation

Une fois le véhicule posé et désarmé, retrouvez le terminal Autolander et appuyez sur **Ctrl+C**. Le programme demande la fermeture de la caméra, du serveur web et de MAVLink ; vérifiez les messages de fermeture et l’absence d’erreur. Il ne s’arrête pas automatiquement lorsque le drone atterrit.

**Stop stream** ferme seulement la visualisation du navigateur. Fermer l’onglet ou se détacher de tmux laisse le traitement actif. Pour interrompre une manœuvre en cours, utilisez le moyen de commande du véhicule prévu pour cela : l’arrêt du programme ne commande ni maintien en vol ni désarmement.

Conservez le JSON utilisé, la calibration, la révision du logiciel, les paramètres du contrôleur et les observations utiles. Notez l’éclairage, les pertes de cible, les interruptions et l’écart final au marqueur. Les vidéos et journaux d’essai ne sont pas tous enregistrés automatiquement.

## Si le démarrage ou l’affichage bloque

| Symptôme | Première vérification |
| --- | --- |
| Aucun heartbeat | Contrôleur allumé, bon périphérique, droits d’accès, débit, MAVLink et TX/RX. |
| Erreur sur la taille de l’image | Résolution réellement fournie par la caméra comparée à la calibration. |
| Aucune cible reconnue | Dictionnaire, ID, netteté, éclairage et cible entièrement visible. |
| Distance incohérente | Taille physique du marqueur, calibration et montage caméra. |
| Page inaccessible depuis le sol | Processus démarré, bonne adresse du Pi, port et `streaming.host`, réseau et pare-feu. |
| Page visible mais vidéo absente | Bouton Start stream, état du terminal, chemin réseau WebRTC et isolation Wi-Fi. |
| Session SSH perdue | Reconnexion puis `tmux attach -t autolander` ; vérifier l’état du programme et du véhicule. |
