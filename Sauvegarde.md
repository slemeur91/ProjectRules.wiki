# Sauvegarde

## Export et import

![Paramètres de sauvegarde : export et import](images/parametres-sauvegarde.png)

L'export contient toute la configuration (projets, scénarios, règles, paramètres, canaux de notification) ; l'import
la remplace entièrement. Ils se font depuis **Paramètres › Sauvegarde**, ou avec les services `project_rules.export_config`
et `project_rules.import_config` (voir [Entités et services](Entites-et-services)).

- Le fichier de `export_config` se trouve toujours dans `/config/project_rules/`. Pour `import_config`, un chemin
  relatif (`project_rules_backup.yaml`) y est cherché d'abord, puis dans `/config`.
- Si deux projets utilisent la même entité, ou si le fichier est incohérent (projet inconnu, nom en double, projet
  sans scénario, action invalide), tout l'import est refusé et rien n'est modifié.
- Un service refusé (fichier introuvable, illisible ou incohérent, emplacement interdit) affiche la raison et s'arrête en
  erreur : une automatisation qui l'appelle s'arrête aussi, sauf avec `continue_on_error: true`.
- Après un import, rien n'est envoyé : les règles qui l'emportent au premier calcul qui suit servent de point de
  départ. Les changements suivants envoient les actions.
- Un import efface l'état des cibles hors de la règle.
- L'état d'exécution (cibles maintenues par une règle de sécurité, règles déjà appliquées) n'est pas exporté.

## Anciennes configurations

Dans les versions précédentes, chaque projet déclarait ses cibles. La configuration enregistrée et les anciens exports
sont convertis automatiquement :

- les commandes par type de cible deviennent des actions ;
- une règle qui s'appliquait à toutes les cibles du projet reçoit la liste de celles qui existaient ;
- une cible sans commande ne peut pas être conservée (sauf dans une règle « Ne rien faire »). La règle ne l'emporte
  donc plus pour elle, et une autre peut prendre sa place. Chaque cas est indiqué dans les journaux de Home
  Assistant ;
- les identifiants qui ne sont pas des entités sont retirés ;
- rien n'est envoyé au premier calcul : les règles qui l'emportent à ce moment-là servent de point de départ. C'est
  aussi le cas si au moins un projet était en mode test (supprimé depuis).
