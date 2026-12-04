# Stabilité du QuadPlane dans Gazebo

Cette page décrit le diagnostic et la correction du retournement au décollage dans le scénario `compose-full-mission.yaml`, avec le modèle `vtol`, Gazebo Harmonic et ArduPlane `quadplane-tilttrivec`.

La correction et ses tests sont publiés dans le [commit `8275ff0`](https://github.com/cia-ulaval/avion-cargo/commit/8275ff04f55855aa81ebe53edd5b799fa79882b5), sur la branche `feat/implement-states-of-sm`.

La vérification complémentaire du retour en avion, avec approche, toucher et roulage sur piste, est documentée dans [Atterrissage avion sur piste](Atterrissage-avion-sur-piste).

## Symptôme et diagnostic

Lors du décollage en mode avion, le modèle restait près du sol, prenait une forte inclinaison et finissait sur le dos. Gazebo pouvait alors répéter :

```text
ODE Message 2: Trimesh-trimesh contach hash table bucket overflow
```

Ce message concerne la déduplication des points de contact entre deux surfaces triangulées. Il ne signifie pas que le coefficient d'adhérence des pneus est trop faible. Le calcul des contacts était trop complexe, mais les essais ont également montré des défauts de roulement, de suivi des servos et de portance.

La reproduction utilise simultanément la pose réelle du modèle publiée par Gazebo, les positions/vitesses des articulations et la télémétrie MAVLink. Elle ne se contente pas de vérifier que SITL est connecté : le test échoue si le modèle bascule ou ne quitte pas le sol.

## Séparer l'apparence des collisions

Un élément SDF `<visual>` décrit ce que l'on voit. Un élément `<collision>` décrit les surfaces utilisées par le moteur physique. Une même pièce peut conserver son maillage CAO pour l'affichage et utiliser une forme simple pour ses contacts.

Le fuselage utilisait environ 151 000 faces pour sa collision. Les supports, hélices et gouvernes utilisaient eux aussi leurs maillages détaillés. Ces géométries mobiles pouvaient entrer en contact avec le maillage du terrain, notamment lorsque l'avion penchait.

La correction utilise :

- des boîtes composées pour le fuselage, les ailes, l'empennage et les jambes du train ;
- des boîtes pour les supports et les gouvernes ;
- des disques cylindriques pour les enveloppes des hélices ;
- les cylindres déjà présents pour les quatre pneus.

Les poses des nouvelles collisions sont exprimées dans le repère de leur lien. Elles ne doivent pas reprendre automatiquement les décalages des maillages CAO, dont les sommets étaient exportés dans un autre repère.

Les pneus restent les points bas du modèle en position de roulage. Le fuselage et le cadre de direction conservent une garde au sol. Les maillages visuels, les masses et les tenseurs d'inertie existants sont conservés ; aucune inertie n'est recalculée à partir des boîtes simplifiées.

Le moteur physique reste DART avec son détecteur ODE habituel. Changer de moteur ou masquer les avertissements n'est pas la correction retenue.

## Un seul sol physique

Le modèle `paradise_field` représentait une photographie plane. Il possédait une collision maillée à `z = 0`, avec une échelle différente de son affichage, tandis que le monde ajoutait un second plan à `z = -0,02 m`.

La photographie devient un décor visuel. Le monde fournit désormais un seul plan de collision analytique à `z = 0`, à la hauteur de l'image. Cela évite les contacts triangulaires du décor, les supports à deux hauteurs et les changements de comportement au bord de la collision photographique.

## Des roues qui peuvent rouler

L'idée d'utiliser des cylindres pour les roues est appropriée, mais le modèle en possédait déjà. Le problème supplémentaire était leur amortissement d'articulation.

Pour un amortissement visqueux `b`, un rayon `r` et une vitesse `v` :

```text
vitesse angulaire : omega = v / r
couple résistant  : tau = b * omega
effort de freinage demandé : F = tau / r = b * v / r²
```

Avec quatre roues de rayon `0,03 m`, `b = 0,001 N·m·s/rad` et `v = 15 m/s`, l'effort visqueux théorique cumulé atteint environ `66,7 N`, plusieurs fois le poids du modèle. Les contacts peuvent saturer et glisser ; cette valeur n'est donc pas un effort effectivement mesuré de 66,7 N. Elle montre que le réglage demande un freinage permanent excessif pour des roues passives.

L'amortissement est réduit à `0,00001`, soit environ `0,67 N` dans le même calcul. La limite déclarée de vitesse des roues passe de `100` à `1000 rad/s` : une roue de 30 mm nécessite environ `833 rad/s` à 25 m/s. Les essais ne supposent pas que l'ancienne limite était parfaitement imposée par le solveur : des vitesses supérieures à 100 rad/s ont été observées.

L'adhérence de contact n'est pas annulée. Le roulement provient de la rotation libre des roues autour de leurs axes ; remplacer un pneu par une surface presque sans friction masquerait le freinage sans corriger le modèle.

## Suivi des gouvernes et aérodynamique

### Servos des pièces légères

Les mesures montraient un mauvais suivi des angles demandés aux gouvernes avec le PID de couple utilisé sur leurs petites inerties. Les gouvernes et la direction du train utilisent le mode natif `use_velocity_commands` du `JointPositionController` de Gazebo :

```xml
<use_velocity_commands>true</use_velocity_commands>
<cmd_max>3</cmd_max>
```

Dans ce mode, `cmd_max` plafonne la consigne de vitesse en rad/s, et non le couple. Ce plafond vaut 3 rad/s pour les gouvernes et 2 rad/s pour la direction. La commande reste une consigne de position, atteinte progressivement. Une impulsion de contact peut produire un pic de vitesse mesurée ; le test vérifie donc l'atteinte et la stabilisation de la position, plutôt qu'un plafond absolu sur les pics de vitesse physique.

Les deux servos qui basculent les moteurs conservent leur commande de couple d'origine. Leur dynamique intervient directement dans le contrôle VTOL et ne doit pas être remplacée par celle d'une gouverne légère sans revalider le stationnaire.

### Portance au point de fonctionnement fourni

Le fichier [`aerodynamic_stuff.png`](https://github.com/cia-ulaval/avion-cargo/blob/feat/implement-states-of-sm/simulation/config/real_plane_sim_aero_params/aerodynamic_stuff.png) indique :

| Grandeur | Valeur de référence |
| --- | --- |
| Vitesse | 12,96 m/s |
| Angle d'attaque | −0,486° |
| Coefficient de portance `CL` | 0,867 |
| Coefficient de traînée `CD` | 0,073 |

Dans la partie linéaire du plugin `LiftDrag`, avec des gouvernes neutres :

```text
CL = cla * (a0 + alpha)
a0 = CL / cla - alpha
```

Avec `cla = 4,2`, on obtient `a0 ≈ 0,2149 rad`. L'ancien `a0 = 0,035` donnait seulement `CL ≈ 0,111` au même angle. Le modèle était donc très loin de son point de sustentation attendu. Les deux ailes utilisent maintenant le décalage calculé à partir de la référence du dépôt.

Le seuil `alpha_stall` est exprimé dans cet angle effectif, qui inclut `a0`. Il est décalé à `0,46 rad` pour conserver un angle physique de décrochage d'environ 14°, proche de l'ancien réglage. Ce seuil reste une hypothèse du modèle, pas une mesure de décrochage issue de l'image de référence.

Le test statique vérifie que les ailes produisent une portance proche du poids total au point documenté, ainsi qu'un coefficient de traînée cohérent avec la référence.

### Effet des commandes sur les surfaces porteuses

Les ailerons modifient désormais le coefficient de portance de leur demi-aile via `control_joint_name` et `control_joint_rad_to_cl`. La profondeur agit sur une surface d'empennage complète de `0,0168 m²`, avec son centre de pression à l'arrière du fuselage. Les petits volets ne sont plus comptés comme des ailes indépendantes supplémentaires.

Cette formulation, utilisée dans les exemples de véhicules Gazebo, représente l'effet de la déflexion sur la cambrure et la portance de la surface porteuse. Elle évite que l'autorité de commande dépende seulement de la petite surface géométrique du volet et se dégrade artificiellement lorsque ce volet seul atteint son angle de décrochage.

## Validation reproductible

### Résultats du 4 décembre 2026

| Essai | Résultat observé |
| --- | --- |
| Modèle initial, décollage avion | Retournement reproduit avant une hauteur de 0,3 m ; test interrompu au dépassement de 60° d'inclinaison. |
| Modèle corrigé, cycle VTOL | Montée au-dessus de 10 m, maintien 8 s, descente `QLAND`, contact et désarmement au sol. Hauteur maximale 10,71 m ; roulis maximal absolu 3,93°. |
| Modèle corrigé, décollage avion | Montée au-dessus de 10 m, puis observation pendant 30 s simulées ; aucun retour au sol ni retournement. |
| Commandes de gouvernes et direction | Les consignes positives, négatives et de retour au neutre sont atteintes et stabilisées. |
| Journaux Gazebo des deux vols corrigés | Aucun message `hash table bucket overflow`. |
| Vérifications rapides du modèle, du lanceur et des états de mission | 47 tests réussis. |

L'essai avion a atteint environ 70,7 m pour une cible `TKOFF_ALT` de 30 m avant de redescendre. Ce dépassement transitoire est une limite observée du réglage de navigation actuel, distincte du retournement corrigé. Une observation prolongée de développement a confirmé le retour vers l'altitude cible ; la précision de montée doit être évaluée séparément.

### Exécuter les vérifications

Les fichiers de test sont :

- `tests/vtol/simulation/test_gazebo_airframe.py` : géométries de collision, axes et vitesse des roues, freinage, garde au sol, unicité du sol et point de portance ;
- `tests/vtol/integration/test_gazebo_takeoff.py` : vrais processus Gazebo/ArduPlane, décollages, contact au sol et suivi des servos.

Depuis la racine du dépôt, avec le conteneur préparé :

```bash
docker compose exec -T dev poetry run pytest \
  tests/vtol/simulation/test_gazebo_airframe.py -q

docker compose exec -T -e GAZEBO_SITL_TESTS=1 dev poetry run pytest \
  tests/vtol/integration/test_gazebo_takeoff.py -v \
  --basetemp=/tmp/avion-gazebo-physics-tests
```

Les tests physiques utilisent une partition Gazebo dédiée, l'instance SITL 43, le port MAVLink TCP 6190 et le port FDM UDP 9432. Ils copient les SDF dans leurs répertoires temporaires, isolent les paramètres et journaux SITL, et retirent seulement les plugins de transport UART D3K de ces copies afin de ne pas remplacer les PTY d'une simulation utilisateur. Les masses et la physique du véhicule restent celles du modèle testé. Une instance occupée fait échouer le test ; elle n'est pas arrêtée.

L'armement passe par les contrôles normaux d'ArduPilot. Aucun `ARMING_CHECK=0` ou armement forcé n'est nécessaire. Les traces `trace.json`, `gazebo.log` et `sitl.log` sont conservées dans les dossiers temporaires de pytest.

Les essais concernent la stabilité de ce scénario simulé. Le recalage aérodynamique utilise le point de fonctionnement fourni et un modèle équivalent des gouvernes, pas une identification complète à partir de mesures de vol. L'absence de retournement n'est pas une garantie de précision altimétrique ni une qualification du véhicule réel.

## Recharger la correction dans la simulation interactive

Les SDF sont montés dans le conteneur : une reconstruction de l'image Docker n'est pas nécessaire pour charger cette correction. Il faut arrêter puis relancer Gazebo et SITL pour repartir d'un état initial cohérent.

Après avoir arrêté la session du lanceur avec `Ctrl+C` :

```bash
bash scripts/prepare-x11.sh
docker compose -f compose.yaml -f compose-full-mission.yaml \
  -f compose-x11-auth.yaml up -d dev

COMPOSE_FILE=compose.yaml:compose-full-mission.yaml:compose-x11-auth.yaml \
  bash scripts/launch-simulation.sh
```

Le profil lance Gazebo, le pont caméra ROS, les applications VTOL/payload et SITL. Il ne faut pas ajouter une seconde application qui lit le même port MAVLink.

Pour ouvrir une console de commandes supplémentaire :

```bash
docker compose exec dev mavproxy.py --master=tcp:127.0.0.1:5761
```

Pour essayer le décollage vertical, utiliser `QHOVER`. Dans l'application de mission, une présence continue de cinq secondes en `QLOITER` déclenche la phase d'atterrissage et une demande `QLAND` ; ce comportement applicatif doit être distingué de la physique de Gazebo.

## Références techniques

- [Géométrie des robots : visuels et collisions, Gazebo Harmonic](https://gazebosim.org/docs/harmonic/building_robot/).
- [Moteurs et détecteurs physiques de Gazebo Sim 8](https://gazebosim.org/api/sim/8/physics.html).
- [Code du calcul de portance `LiftDrag`, Gazebo Sim 8](https://github.com/gazebosim/gz-sim/blob/gz-sim8/src/systems/lift_drag/LiftDrag.cc).
- [Mode de position à vitesse limitée du contrôleur d'articulation](https://github.com/gazebosim/gz-sim/blob/gz-sim8/src/systems/joint_position_controller/JointPositionController.cc).
- [Exemple ArduPilot : gouvernes couplées aux ailes](https://github.com/ArduPilot/ardupilot_gazebo/blob/main/models/zephyr_with_ardupilot/model.sdf).
