# Interface web et télémétrie

[Accueil](Home.md) · [Utilisation réelle](Utilisation-reelle.md) · [MAVLink](MAVLink-ArduPilot.md)

## Se connecter

Après le démarrage réussi de `precision_landing`, ouvrir l’adresse HTTP de la machine qui exécute AUTOLANDER :

- Sur la même machine : `http://127.0.0.1:8085` avec les exemples du wiki.
- Depuis un autre poste : `http://ADRESSE_IP_DU_PI:8085` en remplaçant l’adresse.

Cliquer sur **Start** pour créer une session WebRTC. Le navigateur reçoit une piste vidéo et ouvre un canal de données nommé `telemetry`. **Stop** ferme uniquement cette session ; le serveur, le suivi et la liaison MAVLink continuent.

## Lire l’écran

| Zone | Contenu et portée |
| --- | --- |
| Vidéo | Dernière image avec contours ArUco et axes calculés |
| Marker ID / Tracking | Identifiant détecté et état `Locked` ou `Searching` |
| X, Y, Z | Position estimée de la cible dans le repère caméra, en mètres |
| Target map / UAV X, Y, Z | Représentation schématique de la pose convertie vers les axes véhicule |
| Geo metrics | Altitude relative, vitesse verticale, coordonnées et cap du contrôleur |
| Drone status | Mode, armement, vitesse sol, altitude, batterie, GPS et dates de signaux |
| Raw telemetry | Arbre du JSON reçu, utile pour vérifier les valeurs et les champs absents |
| Flight modes | Mise en évidence du mode reçu ; les boutons ne commandent aucun changement |

La carte est un dessin relatif dont les déplacements sont bornés à l’écran, pas une carte géographique. Le réticule central est un élément graphique fixe et ne prouve pas qu’un marqueur est détecté. La vidéo utilise `object-fit: cover`, ce qui peut recadrer son affichage selon les dimensions de l’écran ; le calcul de pose s’effectue sur l’image du serveur.

Roll, Pitch et Yaw sont prévus dans l’interface, mais le backend actuel ne transmet pas d’objet `attitude`. Les entrées latérales Cam, Track, Map, Cfg et Power n’ont pas de gestionnaires d’action. Aucun réglage de caméra, de cible ou de mode n’est réalisé depuis ces éléments.

## Format de télémétrie

Exemple de suivi détecté, sans l’objet optionnel `drone` :

```json
{
  "status": 1,
  "poses": {
    "estimated_pose_from_camera": { "x": 0.2, "y": -0.3, "z": 2.0 },
    "estimated_pose_to_uav": { "x": 0.3, "y": 0.2, "z": 2.0 }
  },
  "marker_id": 29
}
```

Sans cible :

```json
{
  "status": 2,
  "poses": {
    "estimated_pose_from_camera": null,
    "estimated_pose_to_uav": null
  },
  "marker_id": null
}
```

Les valeurs `1` et `2` viennent respectivement de `TrackingStatus.DETECTED` et `NOT_FOUND`. Le modèle a un champ `confidence`, mais `to_dict()` ne le transmet pas. La pose UAV du JSON conserve le `z` caméra ; le `z` envoyé au contrôleur peut différer à cause de la [règle des 4,5 m](MAVLink-ArduPilot.md#sélection-de-laltitude).

Quand disponible, `drone` est ajouté avec les champs de `DroneStatus` :

| Champ | Unité / origine actuelle |
| --- | --- |
| `mode`, `armed` | Heartbeat : nom du mode et booléen d’armement |
| `last_heartbeat_s` | Date Unix du dernier heartbeat reçu |
| `alt_m` | Altitude de `VFR_HUD.alt`, en mètres |
| `groundspeed_mps` | Vitesse sol de `VFR_HUD`, en m/s |
| `battery_voltage_v` | Tension de `SYS_STATUS` convertie en volts |
| `battery_remaining_pct` | Valeur de charge restante reçue ; peut comporter un indicateur d’inconnu |
| `gps_fix_type` | Type de solution GPS transmis par le contrôleur |
| `relative_altitude` | `GLOBAL_POSITION_INT.relative_alt / 1000`, en mètres |
| `relative_altitude_ms` | Malgré son nom, `GLOBAL_POSITION_INT.alt / 1000`, altitude absolue en mètres |
| `speed` | `GLOBAL_POSITION_INT.vz / 100`, vitesse verticale en m/s, convention MAVLink positive vers le bas |
| `latitude`, `longitude` | Coordonnées converties en degrés |
| `heading_deg` | Cap converti en degrés, ou `null` pour la valeur inconnue `65535` |
| `last_signal_gpio_s` | Date initialisée à zéro ; aucun capteur GPIO raccordé par la CLI |

Sources de sérialisation : [TrackingResult](../src/domain/tracking.py), [DroneStatus](../src/domain/drone.py), [réception MAVLink](../src/infrastructure/communication/mavlink/drone_mavlink_base.py) et [composition du JSON](../src/application/drone_autolanding_service.py).

## Fraîcheur des données

Le navigateur considère les données récentes si un JSON a été reçu il y a moins de trois secondes. Cela mesure la fraîcheur du **transport**, pas celle de la caméra ou de chaque message MAVLink. Le serveur peut transmettre à nouveau des valeurs déjà présentes dans ses buffers.

Consulter l’âge du heartbeat et observer un mouvement réel de la scène pour vérifier la continuité. Un état WebRTC `connected` n’établit pas que le contrôleur est encore joignable. L’interface conserve aussi le dernier objet `drone` lorsque le JSON suivant n’en contient pas.

Des conversions JavaScript de `null` vers le nombre zéro peuvent afficher des zéros pour des données absentes. Utiliser `marker_id`, les poses brutes et l’état de suivi pour distinguer une mesure de zéro d’une absence de mesure.

## Routes et réseau

| Route | Usage |
| --- | --- |
| `GET /` | Page HTML de l’interface |
| `GET /static/…` | CSS et modules JavaScript |
| `POST /offer` | Offre SDP du navigateur et réponse SDP du serveur |

Vidéo et télémétrie passent ensuite par WebRTC. Le port HTTP seul ne résume donc pas les besoins réseau de la session. Le code du navigateur configure un serveur STUN Google ; aucun serveur TURN n’est configuré explicitement dans le projet. Commencer les diagnostics avec les deux machines sur un même réseau.

Le serveur écoute sur toutes les interfaces et ne met en œuvre ni authentification ni configuration TLS. Pour l’usage prévu, tenir compte de cette exposition sur le réseau du banc ou de l’appareil. Les polices Google et les icônes Lucide sont chargées depuis Internet ; leur absence peut modifier la présentation hors ligne. Le logo référencé par le HTML n’est pas présent dans les fichiers versionnés.

Le projet ne prévoit pas d’enregistrement vidéo, d’export automatique de télémétrie ou de relecture. Archiver les journaux nécessaires avec les moyens d’essai retenus.

## Où modifier l’interface ?

Le [serveur WebRTC](../src/infrastructure/communication/webrtc_content_streamer.py) sert [index.html](../src/assets/index.html). [main.js](../src/assets/static/main.js) raccorde Start et Stop. Les modules [rtc.js](../src/assets/static/scripts/rtc.js), [telemetry.js](../src/assets/static/scripts/telemetry.js) et [ui.js](../src/assets/static/scripts/ui.js) gèrent respectivement la connexion, l’extraction des données et le rendu. Le style se trouve dans [main.css](../src/assets/static/main.css). Aucune compilation frontend Node n’est requise par ce dépôt.
