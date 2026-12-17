# Vérification et modifications hors de la règle

Réglages dans **Paramètres › Automatisation** ; chaque projet peut choisir son propre mode (onglet Projets,
« Modifications hors de la règle »).

## Vérification après l'envoi

Après l'envoi, Project Rules attend le délai de vérification (60 s par défaut, de 10 à 3600 s) puis compare l'état de la cible
avec ce que les commandes devaient donner :

| Constat | Résultat |
| --- | --- |
| État attendu | Rien. La cible reste suivie |
| Rien n'a bougé depuis l'envoi | Commande perdue : renvoyée, 2 fois au plus, puis « état jamais confirmé » |
| Autre valeur | Modifiée hors de la règle : la cible est laissée hors de la règle |
| Retour d'« indisponible » dans un autre état | Commandes renvoyées |
| Changement plus tard, alors que l'état avait été confirmé | Modifiée hors de la règle |

Seuls les services connus sont vérifiés : thermostats (consigne, mode), lumières (allumage, luminosité),
interrupteurs et entrées booléennes, volets et vannes (ouverture, position), listes, nombres, textes, serrures,
ventilateurs, humidificateurs. Les autres services (scripts, notifications…) ne sont jamais vérifiés.
Un volet ou une vanne encore en mouvement est vérifié quand il s'arrête, une lumière avec une `transition` après la fin de
celle-ci (le délai s'ajoute à la transition).
Quand une règle règle une consigne puis éteint la cible, seul l'état « éteint » est vérifié : un thermostat éteint
n'affiche souvent plus de consigne.

Un appareil peut arrondir la valeur à son pas de réglage : 19,3 °C devient 19,5 °C sur un thermostat au pas de 0,5. Un écart
d'un demi-pas au plus n'est donc pas une modification (thermostats, nombres, ventilateurs ; un thermostat qui
n'indique pas son pas est supposé au pas de 0,5).

> **Appareils sur pile** (thermostats Z-Wave…) : réglez le délai au-delà de leur intervalle de réveil, sinon la
> commande peut être renvoyée inutilement.

## Cible hors de la règle

![Règle active avec une cible hors de la règle et le bouton Reprendre](images/regle-hors-de-la-regle.png)

![Paramètres de vérification et des modifications hors de la règle](images/parametres-hors-de-la-regle.png)

Une cible est **hors de la règle** quand elle n'a plus l'état demandé par la règle, qu'elle ait été changée à la main
ou par une autre automatisation : Project Rules ne sait pas qui l'a changée. C'est la cible qui est laissée de côté, pas
la règle : la règle continue d'agir sur ses autres cibles, et la règle gagnante de la cible est suivie sans rien lui
envoyer.

La règle reprend la cible, selon le mode choisi (par défaut le premier des deux : 60 min ou changement de règle) :

- à la fin de la durée, ou quand une autre règle l'emporte ;
- quand la cible revient d'elle-même à l'état attendu (rien n'est envoyé) ;
- quand une règle de sécurité l'emporte (elle agit tout de suite) ;
- avec le bouton **Reprendre** de la règle, ou « Exécuter maintenant » ;
- avec le bouton **Reprendre** de l'appareil du projet dans Home Assistant (par exemple
  `button.chauffage_rdc_reprendre`), qui reprend toutes les cibles hors de la règle du projet. Il est refusé pendant
  les 2 minutes de démarrage.

La règle qui l'emporte alors est appliquée.

- Une modification contre une règle de sécurité est seulement respectée, jusqu'au changement de règle.
- Une cible hors de la règle le reste après un redémarrage (si l'heure de reprise est passée, elle est reprise après
  les 2 minutes de démarrage) ; un import efface cet état.
- L'ancien mode « Pas de pause » est devenu « Hors de la règle jusqu'au changement de règle » : la cible reste suivie,
  affichée et reprise si elle revient à l'état attendu.

## Être prévenu

Une notification de la règle peut partir quand une cible est **modifiée hors de la règle**, et quand la règle la
**reprend**, avec l'état constaté et l'état demandé. Voir [Notifications](Notifications#cibles-modifiées-hors-de-la-règle).

## Suivre les cibles hors de la règle

Le capteur **Cibles hors de la règle** du projet (par exemple `sensor.chauffage_rdc_cibles_hors_de_la_regle`) donne
leur nombre. Son attribut `targets` les liste : `entity_id`, `name`, `rule`, `mode` et `until` (heure de reprise en UTC,
vide quand la cible attend le changement de règle). Il permet de les afficher sur un tableau de bord ou de déclencher
une automatisation. Une installation existante garde son identifiant d'entité (`…_cibles_en_pause`) ; seul le nom
affiché change.

Dans le panneau, une cible hors de la règle est signalée dans sa règle, avec l'heure de reprise et un bouton
**Reprendre**.
