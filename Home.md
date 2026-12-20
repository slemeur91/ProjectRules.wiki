# Project Rules – documentation

Project Rules est une intégration Home Assistant : un moteur de règles générique, à adapter à tout type de besoin (éclairage,
chauffage, volets…). Pour chaque entité pilotée, le moteur détermine quelle **règle** l'emporte, puis envoie les
commandes de cette règle.

> **Version de développement**, testée avec Home Assistant 2026.9.1. Une règle active envoie ses actions dès qu'elle
> l'emporte : pour en préparer une sans rien envoyer, désactivez-la d'abord. Project Rules ne remplace pas un vrai système
> d'alarme.

> **Installation** : elle n'est pas reprise ici. Suivez le [README du dépôt](https://github.com/slemeur91/ProjectRules#installation),
> puis revenez à cette page.

## Sommaire

| Page | Ce que vous y trouvez |
|------|-----------------------|
| [Projets et scénarios](Projets-et-scenarios) | Organiser ses règles par projet, scénarios, planning, choix automatique du scénario |
| [Règles et conditions](Regles-et-conditions) | Priorité des règles, règles indépendantes du scénario, conditions, recalcul, durées de stabilité, règles de sécurité |
| [Actions](Actions) | Entités, service et données d'une action, valeurs lues dans une entité, quand elles sont envoyées, échecs |
| [Vérification et modifications hors de la règle](Verification-et-modifications-hors-de-la-regle) | Commande perdue renvoyée, cible laissée hors de la règle après une modification faite ailleurs |
| [Notifications](Notifications) | Canaux, notifications des règles et des changements de scénario |
| [Entités et services](Entites-et-services) | Ce que Project Rules crée dans Home Assistant, services disponibles |
| [État](Etat) | Voir d'un coup d'œil la règle et le statut de chaque cible, reprendre, renvoyer, réarmer |
| [Journal](Journal) | Savoir pourquoi une entité a reçu une commande, ou pas |
| [Sauvegarde](Sauvegarde) | Exporter et importer toute la configuration ou certains projets |
| [Développement](Developpement) | Organisation du code, tests, renommer l'intégration |

## Vue d'ensemble

```text
Projet
├── Scénarios  (un seul actif, toujours)
└── Règles     (indépendantes du scénario, ou selon le scénario)
    ├── Conditions
    └── Actions  (entités, service, données)
```

Le panneau Project Rules a cinq onglets : **État** (ouvert en premier), **Règles**, **Projets**, **Paramètres** et
**Journal**.

![En-tête du panneau Project Rules](images/entete.png)

> Les captures de ce wiki montrent deux projets de chauffage (RDC et étage) dans un panneau de test, avec des
> états d'entités simulés.

## Premiers pas

1. **Projets** – créez un projet (par exemple « Chauffage ») : il a déjà son premier scénario.
   → [Projets et scénarios](Projets-et-scenarios)
2. **Règles** – ajoutez vos règles, de la plus prioritaire (en haut) à la moins prioritaire. Celles qui ne dépendent pas
   du scénario (hors-gel…) vont dans « Indépendantes du scénario ». Terminez par une règle **sans condition**, tout en
   bas de « Selon le scénario », pour l'état par défaut. → [Règles et conditions](Regles-et-conditions)
3. **Actions** – dans chaque règle, choisissez les entités, le service et ses données. → [Actions](Actions)
4. **Paramètres › Automatisation** – réglez la vérification après l'envoi et ce que fait une modification hors de la règle.
   → [Vérification et modifications hors de la règle](Verification-et-modifications-hors-de-la-regle)
5. Suivez vos cibles dans l'onglet **État**, et regardez le **Journal** pendant une journée, puis affinez.
   → [État](Etat), [Journal](Journal)
