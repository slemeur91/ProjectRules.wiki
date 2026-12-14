# Vérification et changements manuels

Réglages dans **Paramètres › Automatisation** ; chaque projet peut choisir son propre mode de pause (onglet Projets,
« Changements manuels »).

## Vérification après l'envoi

Après l'envoi, Project Rules attend le délai de vérification (60 s par défaut, de 10 à 3600 s) puis compare l'état de la cible
avec ce que les commandes devaient donner :

| Constat | Résultat |
| --- | --- |
| État attendu | Rien. La cible reste suivie |
| Rien n'a bougé depuis l'envoi | Commande perdue : renvoyée, 2 fois au plus, puis « état jamais confirmé » |
| Autre valeur | Changement manuel : la cible est mise en pause |
| Retour d'« indisponible » dans un autre état | Commandes renvoyées, sans pause |
| Changement plus tard, alors que l'état avait été confirmé | Changement manuel : pause |

Seuls les services connus sont vérifiés : thermostats (consigne, mode), lumières (allumage, luminosité),
interrupteurs et entrées booléennes, volets et vannes (ouverture, position), listes, nombres, textes, serrures,
ventilateurs, humidificateurs. Les autres services (scripts, notifications…) ne sont jamais vérifiés ni mis en pause.
Un volet ou une vanne encore en mouvement est vérifié quand il s'arrête, une lumière avec une `transition` après la fin de
celle-ci (le délai s'ajoute à la transition).

Un appareil peut arrondir la valeur à son pas de réglage : 19,3 °C devient 19,5 °C sur un thermostat au pas de 0,5. Un écart
d'un demi-pas au plus n'est donc pas un changement manuel (thermostats, nombres, ventilateurs ; un thermostat qui
n'indique pas son pas est supposé au pas de 0,5).

> **Appareils sur pile** (thermostats Z-Wave…) : réglez le délai au-delà de leur intervalle de réveil, sinon la
> commande peut être renvoyée inutilement.

## Pause après un changement manuel

![Règle active avec une cible en pause après un changement manuel et le bouton Reprendre](images/regle-en-pause.png)

![Paramètres de vérification et de pause](images/parametres-pause.png)

Pendant une pause, la règle gagnante est suivie sans rien envoyer. La pause finit, selon le mode choisi (par défaut
le premier des deux : 60 min ou changement de règle) :

- à la fin de la durée, ou quand une autre règle l'emporte ;
- quand la cible revient d'elle-même à l'état attendu (rien n'est envoyé) ;
- quand une règle de sécurité l'emporte (elle agit tout de suite) ;
- avec le bouton **Reprendre** de la règle, ou « Exécuter maintenant » ;
- avec le bouton **Reprendre** de l'appareil du projet dans Home Assistant (par exemple
  `button.chauffage_rdc_reprendre`), qui reprend toutes les cibles en pause du projet. Il est refusé pendant les
  2 minutes de démarrage.

La règle qui l'emporte alors est appliquée.

- Le mode « Pas de pause » respecte le changement jusqu'à la règle suivante, comme sans vérification.
- Un changement manuel contre une règle de sécurité est seulement respecté.
- Les pauses survivent à un redémarrage (une pause échue se termine après les 2 minutes de démarrage) ; un import les
  efface.
- Une automatisation qui modifie une cible est vue comme un changement manuel.

## Suivre les pauses

Le capteur **Cibles en pause** du projet (par exemple `sensor.chauffage_rdc_cibles_en_pause`) donne leur nombre. Son
attribut `targets` les liste : `entity_id`, `name`, `rule`, `mode` et `until` (fin de la pause en UTC, vide quand elle
dure jusqu'au changement de règle). Il permet d'afficher les pauses sur un tableau de bord ou de déclencher une
automatisation.

Dans le panneau, une cible en pause est signalée dans sa règle, avec l'heure de fin et un bouton **Reprendre**.
