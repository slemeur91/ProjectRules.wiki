# Actions

Comme dans [Local Agenda](https://github.com/slemeur91/local_agenda), chaque action d'une règle contient ses
**entités**, son **service** et ses **données** :

```text
Règle « Soirée »
├── 1. Salon            → light.turn_on (brightness_pct: 60)
├── 2. Cuisine, Entrée  → light.turn_on (brightness_pct: 10)
└── 3. Mode chauffage   → input_select.select_option (option: Eco)
```

Contrairement à Local Agenda, une action ne peut agir que sur ses entités : les délais, notifications et conditions
ne sont pas possibles dans une action.

## Écrire une action

![Formulaire d'une action climate.set_temperature avec une température lue dans un input_number](images/actions-formulaire.png)

- Les entités d'une action sont toutes du même type, et le service aussi. Il doit déclarer une cible dans Home
  Assistant (`light.turn_on`, mais pas `script.reload` ni `homeassistant.turn_on`).
- Chaque entité reçoit sa propre commande, et seulement si la règle l'emporte pour elle. Pour une même entité, les
  actions sont envoyées dans l'ordre ; l'ordre entre des entités différentes n'est pas garanti.
- `entity_id`, `device_id`, `area_id`, `floor_id`, `label_id` et `group_members` sont refusés dans les données, à
  tous les niveaux.
- **Formulaire** au lieu du YAML pour les services courants :

  | Service | Champs |
  |---|---|
  | `light.turn_on` | Luminosité (%) |
  | `climate.set_temperature` | Température, Mode (facultatif, « Inchangé » par défaut) |
  | `climate.set_hvac_mode` | Mode |
  | `cover.set_cover_position` | Position |
  | `number.set_value`, `input_number.set_value` | Valeur |
  | `select.select_option`, `input_select.select_option` | Option |

  « Modifier en YAML » donne accès aux autres données. En YAML, les dates doivent être entre guillemets.
- Un champ numérique accepte un nombre (virgule ou point). Une valeur hors limites ou qui n'est pas un nombre est
  signalée et bloque l'enregistrement.

En bas de l'éditeur :

- **Annuler** abandonne les modifications (avec confirmation) et referme la règle ;
- **Enregistrer** les garde ;
- **Exécuter maintenant**, à gauche, renvoie tout de suite les actions **enregistrées** aux entités pour lesquelles
  la règle l'emporte. Il est refusé tant que la règle a des modifications non enregistrées.

## Valeurs lues dans une entité

Une valeur des données peut être lue dans une entité au moment de l'envoi. Dans les champs numériques du formulaire,
on saisit simplement l'entité, par exemple `input_number.chauffage_consigne_confort_etage` : les entités
`input_number`, `number` et `sensor` sont proposées pendant la frappe. Sous le champ s'affichent le nom de l'entité et
sa valeur actuelle (par exemple « Consigne confort chambre étage · 19 °C »), ou « Entité introuvable ». Elle est
enregistrée comme le modèle `{{ states('input_number.chauffage_consigne_confort_etage') }}`, et un modèle plus complet
peut aussi être saisi dans le champ.

Pour les autres données, le modèle s'écrit en YAML :

```yaml
temperature: "{{ states('input_number.chauffage_consigne_confort_etage') }}"
```

- Il est calculé juste avant chaque envoi. Un texte qui se lit comme un nombre devient un nombre (`"20.5"` → `20.5`),
  comme dans les actions de Home Assistant. Le journal montre la valeur envoyée.
- Tant que la même règle l'emporte, Project Rules suit les entités lues par le modèle : si la valeur calculée change, les
  commandes de la règle sont **renvoyées** (« Nouvelle valeur, renvoyée » au journal). Une valeur identique ne renvoie
  rien.
- Après un redémarrage ou un import, la valeur du moment sert de point de départ : seul un changement ultérieur
  renvoie les commandes.
- Si l'entité lue est indisponible, inconnue ou absente, **rien n'est envoyé** : la cible garde sa dernière valeur. La commande
  part au retour de l'entité, si la règle l'emporte encore et si la valeur a changé ou n'avait pas encore été envoyée. Une règle
  qui commence à l'emporter sans valeur affiche « En attente d'une valeur ».
- Un modèle en erreur (calcul impossible) compte comme un échec de la commande, avec les nouveaux
  essais habituels. Après un échec, la commande est renvoyée dès que la valeur change. Un modèle ne peut pas non plus produire `entity_id` ni les autres clés de cible.

## Quand elles sont envoyées

Les commandes sont envoyées **une fois** à une entité, quand la règle commence à l'emporter pour elle.

| Situation | Résultat |
| --- | --- |
| Une autre règle l'emporte | Ses commandes sont envoyées, même si elles sont identiques |
| La même règle continue de l'emporter | Rien, sauf si la vérification trouve la commande perdue ; une modification hors de la règle laisse la cible hors de la règle |
| Plus aucune règle ne s'applique | Rien : la cible reste dans son état |
| La règle s'applique de nouveau | Ses commandes sont renvoyées |
| Le service ou les données d'une action changent | Rien ; « Exécuter maintenant » envoie la version enregistrée. Une action avec modèle est renvoyée si sa valeur calculée change |
| Une entité lue par un modèle change de valeur | Les commandes de la règle qui l'emporte sont renvoyées |
| Une entité est ajoutée à la règle qui l'emporte | Les actions sont envoyées à cette entité seulement |
| Une entité est retirée de la règle qui l'emporte | La règle suivante qui l'emporte pour elle envoie ses actions, s'il y en a une |
| Redémarrage ou rechargement | Attente de 2 minutes, puis envoi seulement si la règle a changé ou si l'envoi n'était pas terminé (il reprend alors du début) |
| Import | Rien pour les projets importés : les règles qui l'emportent au premier calcul qui suit servent de point de départ |

## Échecs

- **Cible indisponible** : la commande part à son retour, si la même règle l'emporte encore. Les règles sont
  réévaluées juste avant l'envoi.
- **Erreur, ou pas de réponse après 30 secondes** : la suite s'arrête. Project Rules réessaie 2 fois, à 1 minute
  d'intervalle, à partir de la commande qui a échoué, puis abandonne. Après 30 secondes sans réponse, la commande peut
  quand même avoir pris effet. L'erreur est affichée dans la règle et le journal.
- **Autre règle pendant l'envoi** : la commande en cours se termine (elle peut déjà avoir pris effet) et les suivantes
  sont abandonnées. Les commandes d'une même cible ne se chevauchent pas, mais les nouvelles peuvent attendre jusqu'à
  30 secondes.
- **Commandes modifiées pendant l'attente ou un nouvel essai** : c'est la nouvelle version qui est envoyée, depuis le
  début.
- Pour les services connus, l'état est vérifié après l'envoi et une commande perdue est renvoyée : voir
  [Vérification et modifications hors de la règle](Verification-et-modifications-hors-de-la-regle). Pour les autres, si Home Assistant ne
  signale pas d'erreur, Project Rules ne peut pas savoir que l'appareil n'a pas réagi.
