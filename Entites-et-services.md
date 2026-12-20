# Entités et services

## Entités

**Par projet** (un appareil Home Assistant par projet) :

| Entité | Exemple | Rôle |
|---|---|---|
| Liste « Scénario » | `select.eclairage_scenario` | Choisir le scénario actif ; attribut `scenario_id` du scénario actif |
| Interrupteur « Automatisation » | `switch.eclairage_automatisation` | Couper ou rallumer le projet (seules ses règles de sécurité restent évaluées quand il est coupé) |
| Capteur « Cibles hors de la règle » | `sensor.chauffage_rdc_cibles_hors_de_la_regle` | Nombre de cibles hors de la règle ; attribut `targets` (voir [Vérification et modifications hors de la règle](Verification-et-modifications-hors-de-la-regle)) |
| Bouton « Reprendre » | `button.chauffage_rdc_reprendre` | Reprendre toutes les cibles hors de la règle du projet |

Les identifiants dépendent du nom du projet à sa création ; renommer un projet ne les change pas.

**Pour toute l'intégration** :

| Entité | Rôle |
|---|---|
| Capteur binaire « Sécurité à réarmer » | Allumé quand une règle de sécurité à réarmement manuel maintient des cibles |
| Bouton « Réarmer tout » | Réarme toutes les cibles maintenues (celles dont la règle est encore remplie sont refusées) |

## Services

| Service | Données | Rôle |
|---|---|---|
| `project_rules.set_scenario` | `scenario` (nom ou identifiant), `project` (facultatif) | Activer un scénario |
| `project_rules.rearm` | `target_id` (facultatif, une ou plusieurs entités) | Réarmer les cibles maintenues par une règle de sécurité (toutes sans `target_id`) |
| `project_rules.export_config` | `path` (par défaut `/config/project_rules/project_rules_backup.yaml`) | Exporter toute la configuration dans un fichier |
| `project_rules.import_config` | `path` (dans `/config` ; un chemin relatif est cherché d'abord dans `/config/project_rules/`) | Remplacer toute la configuration par celle d'un fichier |

Les noms des scénarios sont les options de la liste : en renommer un oblige à adapter les automatisations qui le
choisissent par son nom. L'identifiant, lui, ne change pas.

Voir aussi [Sauvegarde](Sauvegarde) pour l'export et l'import.
