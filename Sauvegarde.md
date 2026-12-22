# Sauvegarde

## Export et import

![Paramètres de sauvegarde : export et import](images/parametres-sauvegarde.png)

Dans **Paramètres › Sauvegarde**, l'export et l'import ouvrent la même fenêtre : la **configuration générale** (paramètres et
canaux de notification) et chaque **projet** (règles et scénarios), tous cochés au départ. Décochez ce que vous ne voulez
pas, ou utilisez « Tout cocher / décocher ».

![Fenêtre d'import : projets nouveaux ou remplacés](images/parametres-import.png)

À l'import :

| Dans la fenêtre | Résultat |
|---|---|
| Projet coché, « nouveau » | Il est ajouté |
| Projet coché, « remplace l'existant » | Ses règles et scénarios actuels sont tous remplacés par ceux du fichier. Le projet est reconnu par son identifiant interne, même s'il a été renommé |
| Projet décoché, ou absent du fichier | Il reste tel quel |
| Configuration générale cochée | Les paramètres et les canaux du fichier remplacent les vôtres ; vos autres canaux sont conservés |
| Configuration générale décochée | Vos paramètres et vos canaux sont conservés |

### Canaux de notification

Sans la configuration générale, le fichier exporté ne contient que le **nom et le type** des canaux utilisés par les projets,
jamais leur destinataire ni leurs données. À l'import sans la configuration générale :

- un canal que vous avez déjà (même identifiant interne, ou même nom et même type) est utilisé tel quel ;
- les autres sont créés **désactivés** et marqués « À compléter » dans **Paramètres › Notifications**. Donnez-leur un
  destinataire, puis activez-les (voir [Notifications](Notifications)).

### Services

Les services `project_rules.export_config` et `project_rules.import_config` (voir
[Entités et services](Entites-et-services)) traitent toujours toute la configuration : l'import **remplace tout**, et un projet
absent du fichier est supprimé. Pour un fichier de quelques projets, utilisez le panneau.

### À savoir

- Le fichier de `export_config` se trouve toujours dans `/config/project_rules/`. Pour `import_config`, un chemin
  relatif (`project_rules_backup.yaml`) y est cherché d'abord, puis dans `/config`.
- Si deux projets utilisent la même entité (y compris un projet que vous ne remplacez pas), ou si le fichier est incohérent (projet inconnu, nom en double, projet
  sans scénario, action invalide, règle ou scénario sans nom), tout l'import est refusé et rien n'est modifié.
- Un service refusé (fichier introuvable, illisible ou incohérent, emplacement interdit) affiche la raison et s'arrête en
  erreur : une automatisation qui l'appelle s'arrête aussi, sauf avec `continue_on_error: true`.
- Après un import, rien n'est envoyé pour les projets importés : leurs règles qui l'emportent au premier calcul qui suit servent de point de
  départ. Les changements suivants envoient les actions.
- Un import efface l'état des cibles hors de la règle des projets importés.
- L'état d'exécution (cibles maintenues par une règle de sécurité, règles déjà appliquées) n'est pas exporté.

## Anciennes configurations

Jusqu'à la version 0.1.5, l'identifiant interne d'une règle ou d'un scénario ne contenait pas son projet. Il commence
maintenant par lui (`chauffage_rdc__confort`), ce qui permet d'utiliser les mêmes noms dans plusieurs projets. La
configuration enregistrée et les anciens exports sont convertis automatiquement, sans rien envoyer.

Une automatisation qui appelle `project_rules.set_scenario` avec un ancien identifiant de scénario continue de marcher,
même si un autre projet a depuis un scénario du même nom.

Les versions 0.1.6 et antérieures n'avaient pas de règles [indépendantes du scénario](Regles-et-conditions#priorité).
Dans un projet qui a plusieurs scénarios, les règles en tête de liste qui s'appliquent dans tous le deviennent. Une règle
placée sous une règle de certains scénarios seulement reste avec elles, pour que la règle qui l'emporte ne change pas.

Dans les premières versions, chaque projet déclarait ses cibles. La configuration enregistrée et les anciens exports
sont convertis automatiquement :

- les commandes par type de cible deviennent des actions ;
- une règle qui s'appliquait à toutes les cibles du projet reçoit la liste de celles qui existaient ;
- une cible sans commande ne peut pas être conservée (sauf dans une règle « Ne rien faire »). La règle ne l'emporte
  donc plus pour elle, et une autre peut prendre sa place. Chaque cas est indiqué dans les journaux de Home
  Assistant ;
- les identifiants qui ne sont pas des entités sont retirés ;
- rien n'est envoyé au premier calcul : les règles qui l'emportent à ce moment-là servent de point de départ. C'est
  aussi le cas si au moins un projet était en mode test (supprimé depuis).
