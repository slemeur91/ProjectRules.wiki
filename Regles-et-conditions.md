# Règles et conditions

## Priorité

![Liste des règles d'un projet de chauffage, la règle active encadrée en vert](images/regles.png)

Les règles sont classées par priorité dans chaque projet : la plus haute dans la liste l'emporte. On les réordonne par
glisser-déposer ou avec les flèches.

- Pour chaque cible, la **règle remplie la plus prioritaire** l'emporte. Elle peut l'emporter pour certaines de ses
  entités seulement.
- Une règle sans action ne s'applique à rien.
- Pour revenir à un état précis, ajoutez en bas de la liste une règle **sans condition, avec les actions voulues**.
  Elle ne s'applique pas quand le projet est coupé.

Dans la liste, chaque règle est encadrée : en vert quand elle l'emporte, en couleur principale quand son éditeur est
ouvert. Ses entités sont affichées en vert là où elle l'emporte, avec les attentes, les échecs, les pauses et le
bouton « Réarmer ». La liste se filtre par scénario et par cible.

## Conditions

![Éditeur d'une règle : nom, scénarios, conditions, actions, notifications et boutons](images/editeur-regle.png)

Les conditions se rangent en groupes reliés par ET / OU, et chacune peut être inversée (NON). Elles peuvent lire
n'importe quelle entité :

- soleil (élévation), température extérieure, météo ;
- heures (« Heure comprise entre »), aube, lever, coucher, crépuscule, avec un décalage en minutes ;
- état ou valeur d'une entité (sous le champ s'affichent son nom et son état actuel, ou « Entité introuvable ») ;
- jour de la semaine, jour ouvré ;
- toute **condition native de Home Assistant** (YAML).

Les capteurs utilisés (température extérieure, météo, jour ouvré) se choisissent dans **Paramètres › Capteurs**.

### Durée de stabilité et hystérésis

- **Durée de stabilité** (« depuis au moins N min ») : la condition ne compte qu'après être restée remplie aussi
  longtemps, comme le `for:` d'une condition native.
- **Hystérésis** : évite qu'une condition sur un seuil (température extérieure au-dessus / en dessous) change à chaque
  mesure quand la valeur reste proche du seuil.

### Quand les règles sont recalculées

- à chaque changement d'une entité lue ;
- toutes les 60 s ;
- à l'instant précis où une condition d'heure, de lever, de coucher, d'aube ou de crépuscule (décalage compris)
  change, à la fin exacte d'une durée de stabilité, ainsi qu'à minuit.

Les conditions natives de Home Assistant sur l'heure restent évaluées au plus tard à la minute suivante.

Les changements d'entités sont regroupés : deux calculs sont espacés d'au moins 1 seconde, donc un changement plus
bref peut passer inaperçu. Les interrupteurs et les changements de scénario sont pris en compte tout de suite.

### Durées de stabilité et redémarrage

- Une durée en cours continue après un redémarrage, le temps d'arrêt compris.
- Pendant les 2 minutes de démarrage, une entité pas encore disponible ne la remet pas à zéro ; si la condition n'est
  plus remplie ensuite, la durée repart de zéro.
- Renommer la règle ne la remet pas à zéro ; modifier la condition, si.
- Les durées des conditions natives de Home Assistant (« pendant ») repartent, elles, de zéro.

## « Ne rien faire »

On choisit les entités à laisser telles quelles. Quand la règle l'emporte, rien ne leur est envoyé et les règles
suivantes sont masquées pour elles.

## Règles de sécurité

Une règle de sécurité est évaluée dans tous les scénarios, même si l'automatisation ou le projet est coupé. Seul son
propre interrupteur la désactive.

- **Réarmement manuel** (option) : la règle garde les cibles qu'elle a prises même quand ses conditions ne sont plus
  remplies (détecteur de fumée revenu à « off »). Il faut les **réarmer** (panneau, service `project_rules.rearm`, bouton
  « Réarmer tout ») pour les rendre aux autres règles. C'est refusé tant que ses conditions sont encore remplies. Les
  cibles maintenues survivent à un redémarrage.
- Un changement manuel contre une règle de sécurité est seulement respecté : la cible n'est pas mise en pause (voir
  [Vérification et changements manuels](Verification-et-changements-manuels)).
- Même maintenue par un réarmement manuel, une règle de sécurité ne renvoie pas ses commandes après un changement
  manuel.
