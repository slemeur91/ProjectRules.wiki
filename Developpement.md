# Développement

## Organisation du code

| Fichier (`custom_components/project_rules/`) | Rôle |
| --- | --- |
| `engine.py` | Évaluation des conditions et choix de la règle |
| `ha_condition.py` | Conditions natives de Home Assistant |
| `sun.py` | Position et horaires du soleil |
| `models.py` | Projets, scénarios, règles, conditions |
| `commands.py` | Validation des actions et services autorisés |
| `executor.py` | Envoi des commandes, attentes et nouveaux essais, vérification et cibles hors de la règle |
| `verify.py` | État attendu après chaque service |
| `notify.py` | Canaux et envoi des notifications |
| `target_notify.py` | Notifications des cibles modifiées hors de la règle et reprises |
| `coordinator.py` | Cycle d'évaluation, suivi des entités, journal |
| `latch.py` | Règles de sécurité à réarmement manuel |
| `storage.py` | Stockage, import et export |
| `transfer.py` | Canaux d'un export ou import partiel |
| `ids.py` | Identifiants des règles et scénarios, conversion des anciens |
| `independent.py` | Règles indépendantes du scénario des anciennes configurations |
| `entities.py` | Appareils et entités des projets |
| `select.py`, `switch.py` | Liste du scénario et interrupteur de chaque projet |
| `sensor.py`, `button.py`, `binary_sensor.py` | Capteur « Cibles hors de la règle », boutons « Reprendre » et « Réarmer tout », capteur « Sécurité à réarmer » |
| `api.py`, `services.py` | API WebSocket et services |
| `panel/` | Panneau : état, règles, projets et scénarios, paramètres, journal |
| `i18n.py`, `strings.json`, `translations/` | Textes envoyés par Home Assistant (journal, notifications, erreurs) |
| `brand/` | Icône et logo de l'intégration (`icon.png`, `logo.png` et leurs versions `@2x`), demandés par HACS |

## Tests

```bash
python -m pytest tests/
```

Le lint utilise ruff (`ruff.toml`) : erreurs, imports triés, `except Exception` justifiés, complexité limitée.

## Renommer l'intégration

Le domaine et le nom affiché sont définis dans `const.py` (`DOMAIN`, `NAME`). Ils sont aussi écrits en toutes lettres
dans :

- le nom du dossier `custom_components/project_rules/` ;
- `manifest.json`, `hacs.json`, `strings.json` et `translations/` ;
- `__init__.py` (`PANEL_URL_BASE`, `PANEL_MODULE`, nom de l'élément) ;
- `panel/` : `project-rules-panel.js`, commandes `project_rules/…`, titre, liens GitHub ;
- les classes `Rules…`, les tests et `.github/`.

Changer le domaine change les identifiants des entités et des services : les automatisations et tableaux de bord qui
les utilisent sont à adapter.

## Origine et licence

Le moteur vient de [CoverAutomatic](https://github.com/slemeur91/CoverAutomatic), fork du projet de
[crandler](https://github.com/crandler/CoverAutomatic). Licence MIT.
