# Règles et conditions

## Priorité

![Liste des règles d'un projet de chauffage, la règle active encadrée en vert](images/regles.png)

Les règles sont classées par priorité dans chaque projet : la plus haute dans la liste l'emporte. On les réordonne par
glisser-déposer ou avec les flèches, à l'intérieur d'une même liste. Il y a deux parties :

- **Indépendantes du scénario** : elles s'appliquent quel que soit le scénario actif, et passent toujours avant les
  autres. Par exemple le hors-gel ou la commande de la chaudière. Elles n'agissent que si leurs conditions sont
  remplies, et pas quand le projet est coupé (sauf les règles de sécurité).
- **Selon le scénario** : elles s'appliquent seulement dans les scénarios choisis. Une règle valable dans deux scénarios
  sur trois va ici.

La partie « Selon le scénario » a un groupe par scénario, et l'actif est signalé :

- Une règle de plusieurs scénarios apparaît dans chacun d'eux. C'est la même règle : la modifier ou la déplacer dans un
  groupe vaut pour tous.
- Le bouton d'ajout d'un groupe crée la règle dans ce scénario. Les autres se cochent ensuite dans l'éditeur.
- Une règle sans aucun scénario se trouve dans le groupe « Sans scénario ».

Un seul bloc est déplié à la fois, les règles indépendantes ou celles d'un scénario : un clic sur un titre le déplie et
replie le précédent. À l'ouverture, c'est le scénario actif. Avec un filtre, tout ce qui est trouvé est déplié.

Le choix entre les deux parties se fait dans l'éditeur de la règle, ligne « Scénarios », et peut être changé à tout
moment dans les deux sens. La règle passe alors dans l'autre partie ; ses scénarios sont gardés, et retrouvés si elle
redevient « Selon le scénario ».

- Pour chaque cible, la **règle remplie la plus prioritaire** l'emporte. Elle peut l'emporter pour certaines de ses
  entités seulement.
- Une règle sans action ne s'applique à rien.
- Pour revenir à un état précis, ajoutez en bas de la partie « Selon le scénario » une règle **sans condition, avec les
  actions voulues**, dans tous les scénarios.
  Elle ne s'applique pas quand le projet est coupé.

Dans la liste, chaque règle est encadrée : en vert quand elle l'emporte, en couleur principale quand son éditeur est
ouvert. Ses entités sont affichées en vert là où elle l'emporte, avec les attentes, les échecs, les cibles hors de la règle et le
bouton « Réarmer ». La liste se filtre par scénario et par cible.

## Conditions

![Éditeur d'une règle : nom, scénarios, conditions, actions, notifications et boutons](images/editeur-regle.png)

Dans l'éditeur, une barre bleue sépare les conditions, les actions et les notifications. Chaque condition, action
ou notification est un bloc sur fond gris.

Les conditions se rangent en groupes reliés par ET / OU, et chacune peut être inversée (NON). Elles peuvent lire
n'importe quelle entité :

- soleil (élévation), température extérieure, météo ;
- heures (« Heure comprise entre »), aube, lever, coucher, crépuscule, avec un décalage en minutes ;
  une heure de début laissée vide vaut 00:00, une heure de fin vide 23:59 ; une heure illisible (par exemple
  « 25:00 » dans un fichier importé) rend la condition inconnue, ni remplie ni remplie avec NON ;
- état ou valeur d'une entité (sous le champ s'affichent son nom et son état actuel, ou « Entité introuvable ») ;
- jour de la semaine, jour ouvré ;
- toute **condition native de Home Assistant** (YAML). Ce que le formulaire ne sait pas montrer, par exemple une durée
  écrite comme un modèle (`for: {minutes: "{{ … }}"}`), se modifie en YAML.

Les capteurs utilisés (température extérieure, météo, jour ouvré) se choisissent dans **Paramètres › Capteurs**.

### Frise des plages horaires

![Frise d'une règle : deux conditions NON qui se chevauchent et le résultat de la règle](images/frise-regle.png)

Quand une règle a une condition « Heure comprise entre », une frise de 0 h à 24 h s'affiche au-dessus de ses
conditions et suit chaque modification :

- une ligne par condition horaire, avec sa plage telle qu'elle est saisie. Hachurée, c'est une condition avec NON :
  elle est remplie **en dehors** de sa plage ;
- une ligne **Règle** avec le résultat, opérateurs ET / OU, groupes et NON compris. Plus pâle, la règle dépend aussi
  d'autres conditions (une entité, le soleil…). Le trait rouge marque l'heure actuelle ;
- le résumé en heures. Exemple : « NON 18:00–23:00 OU NON 08:00–23:00 » donne « Active : 00:00–17:59, 23:01–23:59 »,
  c'est-à-dire tout sauf 18:00–23:00 (la minute de fin d'une plage en fait partie) ;
- les **chevauchements** : la partie commune de deux plages est en orange sur la frise, les conditions concernées
  sont encadrées en orange avec la mention « chevauche … », et une phrase les cite. C'est une simple indication : un
  chevauchement peut être voulu (ET entre deux plages), la règle s'enregistre quand même.

La frise ne lit que les conditions « Heure comprise entre » ; les heures de soleil (aube, coucher…) varient chaque jour
et n'y figurent pas. Le planning de l'onglet Projets montre le résultat de chaque règle pour comparer les règles entre
elles (voir [Projets et scénarios](Projets-et-scenarios#planning-des-scénarios)).

### Durée de stabilité et hystérésis

- **Durée de stabilité** (« depuis au moins N min ») : la condition ne compte qu'après être restée remplie aussi
  longtemps, comme le `for:` d'une condition native. Modifier cette condition la fait repartir ; ajouter une cible ou
  changer les autres conditions, non.
- **Hystérésis** : évite qu'une condition sur un seuil (température extérieure au-dessus / en dessous) change à chaque
  mesure quand la valeur reste proche du seuil.

### Quand les règles sont recalculées

- à chaque changement d'une entité lue ;
- toutes les 60 s ;
- à l'instant précis où une condition d'heure, de lever, de coucher, d'aube ou de crépuscule (décalage compris)
  change, à la fin exacte d'une durée de stabilité, ainsi qu'à minuit.

Les conditions natives de Home Assistant sur l'heure, et les modèles qui parcourent toutes les entités (`states` sans type),
restent évalués au plus tard à la minute suivante.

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
- Une modification contre une règle de sécurité est seulement respectée, jusqu'au changement de règle (voir
  [Vérification et modifications hors de la règle](Verification-et-modifications-hors-de-la-regle)).
- Même maintenue par un réarmement manuel, une règle de sécurité ne renvoie pas ses commandes après une modification
  hors de la règle.
