# Résumé

[Accueil](Home) · [Utilisation réelle](Utilisation-reelle) · [Simulation](Simulation)

Cette page sert de rappel avant et pendant un essai. Pour une première utilisation, suivez d’abord les guides d’[installation](Comment-commencer-%3F), de [calibration](Calibration-camera) et d’[utilisation réelle](Utilisation-reelle).

## Avant le premier essai

- [ ] Installer Autolander et vérifier que les deux commandes `poetry run calibrate_camera --help` et `poetry run precision_landing --help` fonctionnent.
- [ ] Faire un essai avec un contrôleur simulé pour comprendre le démarrage, la détection et l’interface.
- [ ] Calibrer la caméra dans la résolution et avec l’objectif utilisés pour l’essai. Conserver le fichier obtenu et contrôler les distances sur un exemple mesuré.
- [ ] Préparer le marqueur : bon dictionnaire, bon identifiant, impression plane et côté mesuré en mètres, bordure noire comprise, marge blanche exclue.
- [ ] Adapter le JSON : caméra, chemin de calibration, cible, montage `camera.mount`, liaison MAVLink et accès web. Les [Annexes](Annexes) expliquent chaque champ.
- [ ] Sur le Pi, vérifier la caméra et la liaison au contrôleur au banc, hélices retirées. Confirmer les axes et les signes des positions en déplaçant une cible à des endroits connus.
- [ ] Préparer les paramètres d’atterrissage et le comportement en cas de perte de cible dans le contrôleur de vol. Autolander ne règle pas ces paramètres.

## Avant chaque utilisation réelle

- [ ] Vérifier l’alimentation, les connecteurs, la fixation et l’orientation de la caméra.
- [ ] Vérifier que la cible est visible dans les conditions du jour : éclairage, distance, reflets et obstacles.
- [ ] Connecter le poste au sol et le Pi au réseau prévu, puis ouvrir la session SSH.
- [ ] Confirmer le fichier JSON utilisé et la présence de sa calibration. Un changement de caméra, d’objectif ou de résolution peut demander une nouvelle calibration.
- [ ] Vérifier la liaison Pi–contrôleur : périphérique ou adresse, débit série et MAVLink 2.
- [ ] Confirmer qui pilote, qui observe l’interface et quelle action effectuer si la cible ou une liaison est perdue.

## Démarrer et vérifier

Depuis le poste au sol, connectez-vous au Pi avec l’utilisateur et l’adresse préparés dans le guide d’utilisation réelle. Dans cette session :

```bash
cd ~/autolander
poetry run precision_landing local-real.json
```

`local-real.json` désigne votre configuration adaptée au matériel. Pour une session qui doit rester ouverte en cas de coupure SSH, utilisez `tmux` comme indiqué dans le guide.

1. Attendez la connexion MAVLink, le démarrage du suivi et le message indiquant que le serveur web est prêt. Le contrôleur doit être allumé avant le lancement.
2. Ouvrez `http://ADRESSE_DU_PI:8085` sur le poste au sol, en adaptant l’adresse et le port. Le JSON doit autoriser l’accès réseau avec `streaming.host` ; la valeur par défaut `127.0.0.1` limite l’accès à la machine locale.
3. Cliquez sur **Start stream**. Vérifiez que l’image se renouvelle, que le bon marqueur est détecté et que les distances affichées sont plausibles.
4. Vérifiez séparément l’état MAVLink et la réception des positions côté contrôleur. Une vidéo visible ne prouve pas que le contrôleur utilise la cible.
5. Le pilote ou la mission du contrôleur peut ensuite déclencher la phase de vol prévue. Lancer Autolander ne lance pas l’atterrissage.

## Pendant l’utilisation

Surveillez la détection de la cible, la cohérence des positions et la liaison au contrôleur. Les coordonnées caméra et véhicule utilisent des repères différents ; une valeur qui semble inversée se vérifie avec le montage décrit dans les [Annexes](Annexes).

| Ce que vous observez | Ce qu’il faut retenir |
| --- | --- |
| La cible sort du champ | Autolander continue la capture et la recherche, mais n’envoie plus de position de cible valide. Le contrôleur applique ses propres réglages de perte de cible. |
| L’image se fige ou devient noire | Vérifiez la caméra, le processus et le réseau. Les images et positions trop anciennes sont invalidées ; une panne d’acquisition peut arrêter le programme. |
| La liaison MAVLink est perdue | La publication est suspendue lorsque le heartbeat expire. Vérifiez le contrôleur et la liaison ; le navigateur peut encore être connecté. |
| Vous cliquez sur **Stop stream** ou fermez le navigateur | Vous fermez seulement la visualisation de ce navigateur. Le suivi et la publication MAVLink continuent. |
| Vous devez interrompre la manœuvre | Utilisez les commandes du contrôleur de vol prévues pour cela. Arrêter Autolander ne commande ni maintien en vol ni désarmement. |

## Après l’essai

1. Une fois le véhicule posé et désarmé, arrêtez Autolander avec `Ctrl+C` dans son terminal et vérifiez les messages de fermeture.
2. Conservez la configuration, la calibration, la révision du logiciel et les journaux utiles. Le logiciel n’archive pas automatiquement les vidéos ni l’ensemble des données d’essai.
3. Notez le résultat et les problèmes observés avant de modifier les réglages.

Une note courte suffit pour retrouver un essai : date, matériel, révision Git (`git rev-parse HEAD`), fichier JSON, calibration, paramètres du contrôleur, conditions, résultat attendu et résultat obtenu. Pour mesurer la précision, indiquez aussi le point physique de référence et l’écart final à la cible.
