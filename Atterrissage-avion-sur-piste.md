# Atterrissage avion sur la piste de Paradise

Ce scénario utilise le QuadPlane du monde `paradise_vtol_payload_faruco.sdf` : décollage en roulant, circuit, approche et atterrissage en avion sur la piste photographiée. Le fichier de mission et les paramètres sont dans la branche `feat/implement-states-of-sm` du dépôt principal.

La mission, les réglages et le test sont publiés dans le [commit `2696898`](https://github.com/cia-ulaval/avion-cargo/commit/2696898d751c1223b5206135fa449ff891d89397).

## Ce que le premier essai a révélé

Les collisions et les roues simplifiées permettent déjà de reprendre contact avec le sol sans le débordement ODE des collisions maillées. L'essai d'atterrissage a toutefois révélé un problème distinct de pilotage.

La configuration QuadPlane habituelle utilise `Q_ASSIST_SPEED=15`, exactement la vitesse de croisière demandée. Chaque passage sous ce seuil peut réactiver les rotors de sustentation. Dans le premier circuit enregistré, ces réactivations ont provoqué des remontées d'altitude. L'approche finale a commencé vers 69 m au lieu des 20 m prévus ; le premier toucher était à environ 273 m au nord de l'origine, après la fin de la piste située vers 155 m. Après ce toucher, les rotors ont encore repris de la puissance et l'appareil est remonté à plus de 20 m.

Une mission se terminant par `NAV_LAND` ne garantit donc pas à elle seule un vol sans assistance VTOL. Il faut distinguer la commande de mission, l'état de vol et les sorties réelles des moteurs.

La suite des essais a montré que le roulage devait aussi être réglé : une reprise de contact pouvait provoquer un pivotement, et une approche trop rapide laissait très peu de marge à l'extrémité nord. Le sens de la direction a été vérifié au sol ; il est conservé. La correction porte sur ses gains et sa réduction de débattement avec la vitesse, puis sur la vitesse d'approche et l'attitude d'arrondi.

## Fichiers à charger

- `simulation/missions/paradise_fixed_wing.waypoints` : mission au format QGC WPL 110, chargeable dans MAVProxy ou QGroundControl.
- `simulation/config/gazebo_fixed_wing_landing.parm` : paramètres complémentaires pour cet essai, à charger au sol après la configuration QuadPlane habituelle.

Le complément utilise :

| Paramètre | Rôle |
| --- | --- |
| `Q_OPTIONS=1030` | Conserve le basculement des moteurs à l'arrêt et autorise les commandes de décollage et d'atterrissage conventionnels : bits 10, 1 et 2. |
| `Q_ASSIST_SPEED=-1` | Désactive l'assistance automatique en avion pour cet essai. Les modes VTOL explicites et les transitions restent des fonctions distinctes. |
| `RTL_AUTOLAND=2` | Rend le marqueur `DO_LAND_START` utilisable ; un retour RTL rejoint directement la séquence d'atterrissage. Avec ce marqueur et `RTL_AUTOLAND=0`, ArduPlane refuse normalement l'armement. |
| `TECS_LAND_ARSPD=12` | Demande une approche à 12 m/s, au-dessus de la vitesse de décrochage configurée de 11 m/s, pour réduire la distance de roulage. |
| `LAND_PITCH_DEG=3` | Demande une attitude minimale à cabrer en fin d'arrondi. Ce paramètre est en degrés dans cette révision du firmware. |

Ces paramètres complètent ceux de `gazebo_vtol.parm`. Ils ne remplacent pas les paramètres du modèle, des moteurs et des gouvernes.

La direction est corrigée dans `gazebo_vtol.parm`, donc aussi dans le scénario QuadPlane habituel. L'empattement d'environ 0,292 m et le braquage maximal de 30° donnent un diamètre de virage lent d'environ `2 * 0,292 / tan(30°) = 1,01 m`. Le gain `STEER2SRV_P` est adapté à cette dimension (`1,0`), suivant la convention du contrôleur ArduPilot.

`STEER2SRV_DRTSPD=2`, `STEER2SRV_DRTFCT=20` et `STEER2SRV_DRTMIN=50` réduisent le débattement au-dessus de 2 m/s. Le minimum est exprimé en centi-degrés de sortie servo : 50 correspond ici à environ 0,33° sur la roue, car la conversion Gazebo transforme les ±45° de sortie en ±30° physiques. Le braquage important reste disponible pour le roulage lent, tandis que les corrections sont limitées pendant le roulement rapide. Cette correction ne rajoute pas de frein permanent aux roues.

## Trajectoire

Dans ce monde, X correspond à l'est et Y au nord. L'origine géographique est `-35.363262, 149.165237`, à 584 m d'altitude absolue. Les hauteurs de mission sont relatives au point de départ.

| Séquence | Commande | Est / nord approximatifs (m) | Hauteur (m) |
| --- | --- | --- | --- |
| 0 | Home | 0 / 0 | 584 absolus |
| 1 | `NAV_TAKEOFF` | −6 / 200 | 40 |
| 2 | Waypoint de sortie | −10 / 350 | 60 |
| 3 | Entrée en vent arrière | 250 / 350 | 60 |
| 4 | Fin de vent arrière | 250 / −600 | 50 |
| 5 | `DO_LAND_START` | 18,6 / −600 | 40 |
| 6 | Préapproche | 18,6 / −600 | 40 |
| 7 | Alignement final | 9,7 / −320 | 20 |
| 8 | `NAV_LAND` | 0 / −15 | 0 |

Les deux derniers segments laissent le temps de terminer le virage puis de descendre sur un axe proche du nord, légèrement vers l'ouest. Le dernier segment descend de 20 m sur environ 305 m, soit une pente géométrique de 6,6 % (3,8°). Le point de toucher visé est dans la partie sud de la piste pour laisser de la longueur au roulage.

Le terrain physique reste le plan unique décrit dans [Stabilité du QuadPlane dans Gazebo](Stabilite-du-QuadPlane-dans-Gazebo). La photographie sert à définir les limites de piste contrôlées par le test ; elle n'ajoute pas de collision maillée.

La transformation des UV du maillage photographique place les extrémités de l'asphalte vers Y = −50 m et Y = 164 m. Le test utilise une bande intérieure de Y = −45 m à Y = 160 m, large de 12 m, centrée sur l'axe estimé dans l'image. Ces limites gardent une marge par rapport au bord visible du revêtement. Le repère du modèle est à environ Z = 0,132 m lorsque les roues reposent au sol ; sa hauteur brute Gazebo ne devient donc pas zéro au toucher.

## Commandes pour reproduire l'essai

Depuis la racine du dépôt, avec les fichiers Compose d'affichage habituels :

```bash
export COMPOSE_FILE=compose.yaml:compose-full-mission.yaml:compose-x11-auth.yaml
bash scripts/prepare-x11.sh
docker compose up -d dev
bash scripts/launch-simulation.sh
```

Le terminal du lanceur devient la console MAVProxy. Pour ouvrir une autre console sur la sortie MAVLink de cette simulation :

```bash
docker compose exec dev mavproxy.py --master=tcp:127.0.0.1:5761
```

Attendre que GPS/EKF soit prêt. Dans MAVProxy, appareil au point de départ, posé et désarmé :

```text
param load /workspace/avion-cargo/simulation/config/gazebo_vtol.parm
param load /workspace/avion-cargo/simulation/config/gazebo_fixed_wing_landing.parm
wp load /workspace/avion-cargo/simulation/missions/paradise_fixed_wing.waypoints
wp list
param show Q_ASSIST_SPEED
param show Q_OPTIONS
param show RTL_AUTOLAND
rc 1 1500
rc 2 1500
rc 3 1000
rc 4 1500
mode FBWA
wp set 1
arm throttle
mode AUTO
```

Attendre la confirmation des paramètres et le message de réception de la mission avant d'armer. Garder les manches centrés ; le gaz bas n'empêche pas la commande automatique des moteurs en `AUTO`. Le circuit commence par le décollage et se poursuit jusqu'au toucher et au roulage. La séquence finale doit annoncer `Mission: 8 Land` puis l'arrondi (`Flare`).

Il n'y a pas de commande `mode LAND` à envoyer pour cet essai : `NAV_LAND` est un élément de mission exécuté en `AUTO`. `QLAND` et `NAV_VTOL_LAND` demanderaient un atterrissage vertical. La machine à états laisse l'atterrissage `AUTO` en état `FIXED_WING` au contrôleur ArduPlane ; le guidage de précision FArUco est réservé à ses conditions VTOL.

Pour revenir au scénario QuadPlane habituel, après l'arrêt au sol, recharger ses paramètres et vider cette mission :

```text
param load /workspace/avion-cargo/simulation/config/gazebo_vtol.parm
param set RTL_AUTOLAND 0
param set TECS_LAND_ARSPD -1
param set LAND_PITCH_DEG 0
wp clear
```

Les paramètres SITL sont mémorisés. Un redémarrage seul ne constitue pas une remise à zéro de ceux chargés dans MAVProxy.

Pour répéter le même circuit depuis sa position initiale, arrêter le lanceur avec `Ctrl+C`, puis relancer `scripts/launch-simulation.sh` avant de recharger la mission.

## Validation physique

Le test automatique démarre un Gazebo et un ArduPlane distincts de la simulation interactive, avec des ports et une partition Gazebo dédiés. Il charge exactement les deux fichiers fournis ci-dessus. Les plugins UART sont retirés de ses copies de modèles pour préserver les terminaux D3K de la simulation interactive.

```bash
docker compose exec -T -e GAZEBO_SITL_TESTS=1 dev poetry run pytest \
  tests/vtol/integration/test_gazebo_takeoff.py::test_gazebo_fixed_wing_runway_landing \
  -vv -s --basetemp=/tmp/avion-runway-tests
```

Il vérifie le circuit complet, le maintien du mode `AUTO` et de l'état `FIXED_WING`, l'arrêt du moteur arrière, le toucher et le roulage dans les limites conservatrices de la piste, l'absence de retournement, un écart de cap inférieur à 20° au roulage et le désarmement automatique. L'observation continue jusqu'à une vitesse sol inférieure à 0,1 m/s, puis pendant trois secondes simulées. La pose réelle Gazebo sert de référence physique, en plus de la télémétrie MAVLink. Les fichiers `trace.json`, `gazebo.log`, `sitl.log` et le journal DataFlash sont conservés dans le répertoire d'essai.

Les délais du banc sont exprimés en temps réel et la durée d'observation en temps simulé. Plusieurs Gazebo actifs, notamment avec le rendu logiciel des caméras, peuvent ralentir la simulation. Allonger le délai maximal d'attente ne change pas la vitesse du vol ou de la descente.

## Résultats du 4 décembre 2026

Le test complet a réussi avec armement normal, exécution de `NAV_LAND` en `AUTO`, toucher sur l'asphalte, roulage aligné et désarmement automatique. L'observation s'est poursuivie jusqu'à moins de 0,1 m/s, puis pendant trois secondes simulées supplémentaires.

| Mesure | Résultat |
| --- | --- |
| Position au toucher, est / nord | 0,91 / −42,52 m |
| Vitesse sol au toucher | 11,02 m/s |
| Position en fin d'observation, est / nord | −6,08 / 157,95 m |
| Vitesse sol finale | 0,092 m/s |
| Écart latéral maximal à l'axe pendant le roulage | 0,59 m |
| Écart de cap maximal pendant le roulage | 1,43° |
| Roulis maximal pendant le roulage | 0,063° |
| Désarmement automatique après le toucher | 61,0 s simulées |
| Observation totale après le toucher | 138,9 s simulées |

La fin d'observation reste à environ 6 m de l'extrémité visible de l'asphalte et à 2 m de la limite nord conservatrice du test. Le toucher est repéré par le premier passage sous Z = 0,18 m, puis confirmé par le roulage à la hauteur d'appui des roues.

L'état MAVLink reste `FIXED_WING` pendant l'atterrissage et le roulage. La sortie du moteur arrière reste à 1000 µs et sa vitesse réelle Gazebo reste négligeable, inférieure à `1e-9 rad/s`. Aucun débordement de contacts ODE n'est présent dans le journal.

![Trajectoire, approche et décélération du vol validé](images/Atterrissage-avion-sur-piste.png)

Le désarmement coupe la propulsion ; les roues passives poursuivent leur décélération. Le test continue donc longtemps après le désarmement pour contrôler la longueur totale de roulage.

Les trois autres tests physiques — décollage avion, cycle décollage/stationnaire/atterrissage VTOL et suivi des servos — réussissent également. Les 34 tests ciblés du modèle et des machines à états passent.

### Limites observées

Le décollage conventionnel conserve un dépassement transitoire d'altitude important : environ 140 m pour un objectif de 40 m dans cette mission. Le circuit laisse le temps de retrouver les hauteurs de vent arrière et d'approche avant la finale. La précision longitudinale du toucher reste aussi à affiner : le contact observé se produit environ 27 m avant le point `NAV_LAND` visé. Les résultats de cette page concernent le modèle et le monde versionnés avec les paramètres fournis.

## Références

- [Atterrissage automatique ArduPlane](https://ardupilot.org/plane/docs/automatic-landing.html) : approche, pente, arrondi et toucher.
- [Missions AUTO QuadPlane](https://ardupilot.org/plane/docs/quadplane-auto-mode.html) : choix entre atterrissage avion et VTOL.
- [Assistance en vol avion](https://ardupilot.org/plane/docs/assisted_fixed_wing_flight.html) : seuil `Q_ASSIST_SPEED`.
- [Gestion des waypoints MAVProxy](https://ardupilot.org/mavproxy/docs/uav_configuration/waypoints.html).
- [Source ArduPlane : paramètres RTL](https://github.com/ArduPilot/ardupilot/blob/master/ArduPlane/Parameters.cpp) et [assistance VTOL](https://github.com/ArduPilot/ardupilot/blob/master/ArduPlane/VTOL_Assist.cpp).
- [Contrôleur de direction de la révision utilisée](https://github.com/bertrand-awz/ardupilot/blob/54208571c3e8ece7f80d13e52e83648acbee6c07/libraries/APM_Control/AP_SteerController.cpp) : gain lié au diamètre de virage, réduction du débattement et unités.
