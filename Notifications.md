# Notifications

## Canaux

![Paramètres des canaux de notification](images/parametres-notifications.png)

Les **canaux** se définissent une seule fois dans **Paramètres › Notifications** :

| Type | Cible | Appel |
|---|---|---|
| Service notify | `notify.xxx` (téléphone, mail, Telegram, Alexa Media Player…) | Ce service, avec `title` et `message` |
| Entité notify | Une ou plusieurs entités `notify.xxx` | `notify.send_message` |
| Vocal : enceinte | Un moteur `tts.xxx` et une ou plusieurs enceintes `media_player.xxx` | `tts.speak` |
| Vocal : satellite Assist | `assist_satellite.xxx` | `assist_satellite.announce` |
| Script | `script.xxx` | `script.turn_on` avec le titre et le message dans les variables choisies |
| Autre service | N'importe quel service | Ce service, avec seulement les données saisies |

Un canal n'appartient à aucun projet : le même script peut servir à tous les projets sans conflit de cibles.

Le formulaire **liste les éléments disponibles** dans Home Assistant pour le type choisi. Pour « Autre service », la
recherche se fait en tapant le nom ou le service. Un canal dont la cible n'existe plus est marqué « indisponible ».

### Tester un canal

Le bouton **Tester** envoie tout de suite un message d'essai (« Essai du canal … »), puis affiche s'il est parti ou
pourquoi il a échoué. L'essai est aussi inscrit au journal.

- Il utilise le canal tel qu'il est enregistré : enregistrez d'abord vos modifications.
- Il marche même quand l'automatisation est coupée ou pendant les 2 minutes qui suivent le démarrage.
- « Message envoyé » veut dire que Home Assistant a accepté l'envoi, pas que le message a été reçu ou entendu.

### Mails

Les adresses se définissent dans l'intégration **SMTP** de Home Assistant, pas dans Project Rules : chaque destinataire
ajouté à l'intégration devient une entité `notify.xxx`. Choisissez ensuite le type « Entité notify » :

- un canal par personne, pour choisir les destinataires dans chaque notification ;
- ou un canal avec plusieurs entités, pour écrire toujours au même groupe.

Si un destinataire est indisponible, les autres reçoivent quand même le message et le journal inscrit un échec avec le
nom de l'entité.

### Notifications vocales

- **Enceinte** : choisissez un moteur de synthèse vocale (Piper, Google Traduction…) puis une ou plusieurs enceintes.
- **Satellite Assist** : l'assistant vocal annonce le message. S'il en reçoit plusieurs, il les dit l'un après l'autre.
- **Alexa** : avec Alexa Devices, utilisez « Entité notify » ; avec Alexa Media Player, « Service notify » et les
  données `data: {type: tts}` et `target: [media_player.xxx]`.
- Seul le message est lu, pas le titre (types « Vocal »).

### Données supplémentaires

Facultatives, en YAML, elles sont ajoutées à l'appel : par exemple `language: fr` pour une enceinte, `preannounce: false`
pour un satellite, ou `data: {priority: high}` pour un téléphone. Pour un script, ce sont des variables en plus.

- Les modèles et les textes `{title}` et `{message}` sont acceptés.
- Elles ne remplacent jamais la cible ni le message du canal.

### Autre service

Le service est appelé avec **exactement** les données saisies : c'est à vous d'y placer `{title}` et `{message}`. Par
exemple, pour une notification dans Home Assistant, avec `persistent_notification.create` :

```yaml
title: "{title}"
message: "{message}"
```

## Ce qui est notifié

- **Règle** (section « Notifications » de l'éditeur) : envoi quand la règle commence à agir (elle l'emporte sur au
  moins une de ses entités, ou, sans entité, quand ses conditions sont remplies) et/ou quand elle s'arrête. Textes
  possibles : `{project}`, `{scenario}`, `{rule}`, `{targets}` et `{minutes}` (le délai au début, le temps pendant
  lequel la règle a agi à la fin). Si ce temps est inconnu (règle qui agissait déjà lors d'un import), un message de
  fin qui contient `{minutes}` est remplacé par le texte par défaut.
- **Projet** (carte « Choix du scénario ») : envoi à chaque changement de scénario, automatique ou à la main. Textes
  possibles : `{project}`, `{scenario}`, `{previous}`.

Un texte vide est remplacé par un texte par défaut dans la langue de Home Assistant.

### Plusieurs notifications par règle

![Notifications d'une règle : la seconde est envoyée si la règle agit toujours après 30 minutes](images/regle-notifications.png)

Une règle peut avoir jusqu'à 20 notifications. Chacune a :

- une ou plusieurs **destinations** (canaux), qui reçoivent toutes les mêmes textes ;
- ses moments : **Au début**, **À la fin**, ou les deux. Dans ce dernier cas, un message de fin différent est possible ;
- un **délai au début**, facultatif : « si la règle agit toujours après … min » ;
- son titre et son message.

### Délai au début

La notification de début part à la fin du délai (de 1 à 1440 minutes), seulement si la règle agit toujours, sans
interruption. Exemple : annoncer sur une enceinte qu'une règle « Ne rien faire » bloque les automatisations depuis
15 minutes.

- Si la règle s'arrête avant la fin du délai, rien n'est envoyé. Si elle reprend, le délai repart de zéro.
- **À la fin** n'a pas de délai : elle part tout de suite quand la règle s'arrête, que la notification de début soit
  partie ou non. Décochez-la si vous ne voulez pas d'annonce de fin après une courte interruption.
- Le délai ne retarde pas les actions de la règle. Pour retarder toute la règle, utilisez une durée de stabilité dans
  ses conditions.
- Le délai compte aussi pendant un arrêt de Home Assistant : s'il s'est terminé pendant l'arrêt et que la règle agit
  toujours, la notification part après le démarrage. Une règle coupée pendant le délai n'envoie rien, même une fois
  rallumée.

Pour envoyer un texte différent à une autre destination, ajoutez une notification, ou dupliquez-en une avec le bouton
de copie. Un canal choisi dans deux notifications reçoit les deux messages. Une notification sans destination ou sans
moment empêche l'enregistrement de la règle. Une notification repliée affiche un résumé.

Un export d'une version où une règle n'avait qu'une notification reste importable.

## Ce qui n'est pas envoyé

- Rien n'est envoyé au point de départ qui suit un import, pendant les 2 minutes qui suivent le démarrage, ni quand
  une règle ou un projet est coupé.
- L'état est conservé : un redémarrage ne renvoie pas les mêmes notifications.
- Les notifications suivent la règle qui l'emporte, pas l'envoi des commandes : une cible en pause n'empêche pas la
  notification de sa règle.

## Suivi

- Chaque envoi, réussi ou en échec (service absent, entité indisponible, erreur, pas de réponse après
  30 secondes, ou 2 minutes pour les types « Vocal » et « Autre service »), est inscrit au journal. Il n'y a pas de
  nouvel essai.
- Un canal supprimé alors qu'il est encore utilisé produit une erreur au journal au lieu d'un envoi.
