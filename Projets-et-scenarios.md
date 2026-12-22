# Projets et scénarios

Un projet (Éclairage, Chauffage…) regroupe des scénarios et des règles. Les projets sont indépendants les uns des
autres.

```text
Projet
├── Scénarios  (un seul actif, toujours)
└── Règles     (indépendantes du scénario, ou selon le scénario)
    └── Actions  (entités, service, données)
```

## Projets

![Onglet Projets avec deux projets de chauffage et leurs scénarios](images/projets.png)

Dans le panneau, les projets sont affichés les uns sous les autres et se déplient : un seul est déplié à la fois (le
premier à l'ouverture).

- **Cibles** : ce sont les entités des actions des règles, sans liste à part. Une entité peut servir dans plusieurs
  règles d'un projet, mais **pas dans un autre projet** : l'enregistrement est refusé, même si la règle qui l'utilise
  déjà est désactivée. Elle redevient libre quand plus aucune règle ne l'utilise.
- **Projet coupé** : seules ses règles de sécurité restent évaluées.
- **Renommer** un projet ne change ni son identifiant ni ses `entity_id`.
- **Supprimer** un projet supprime ses règles, ses scénarios et ses entités Home Assistant, et libère ses cibles.
  C'est refusé tant qu'une règle de sécurité maintient une de ses cibles.

Chaque projet est un appareil dans Home Assistant (choix du scénario, interrupteur, capteur « Cibles hors de la règle »,
bouton « Reprendre ») : voir [Entités et services](Entites-et-services).

> **Limite** : si un groupe de lumières est une cible d'un projet et qu'une de ses lampes est une cible d'un autre,
> les deux projets peuvent agir sur la même lampe. Leurs identifiants sont différents, donc ce conflit n'est pas
> détecté. C'est aussi le cas des scripts, scènes et automatisations choisis comme cibles.

## Scénarios

Un scénario est un jeu de règles actives. Un seul scénario est actif à la fois dans un projet. Une règle est soit
**indépendante du scénario** (elle s'applique quel que soit le scénario actif), soit **selon le scénario** : elle
indique alors ceux où elle s'applique (voir [Règles et conditions](Regles-et-conditions#priorité)). Les règles de sécurité sont évaluées dans tous les scénarios de leur projet.

- Leur nom est unique dans le projet.
- Le scénario actif ne peut pas être supprimé : il faut d'abord en activer un autre.
- Supprimer un scénario désactive les règles qui ne servaient que dans celui-ci : le panneau les nomme avant de confirmer.
- Les options de la liste de choix du scénario dans Home Assistant sont les noms des scénarios : en renommer un
  oblige à adapter les automatisations qui le choisissent. Le service `project_rules.set_scenario` accepte aussi
  l'identifiant du scénario, qui ne change pas quand on le renomme (attribut `scenario_id` de la liste lorsqu'il est
  actif). Les identifiants d'avant la version 0.1.6 sont toujours acceptés (voir [Sauvegarde](Sauvegarde)).

### Planning des scénarios

![Planning des scénarios d'un projet](images/planning.png)

Chaque carte de l'onglet Projets affiche, au-dessus de ses règles, une ligne de 0 h à 24 h pour chaque règle qui a
une condition « Heure comprise entre », dans l'ordre des priorités.

- Les règles indépendantes du scénario ont leur propre carte, au-dessus des scénarios. Leur interrupteur est le même que
  dans l'onglet Règles ; celui d'une règle dans un scénario ne la coupe que dans ce scénario.
- Les règles sont dans l'ordre de priorité, comme dans l'onglet Règles.
- Une plage plus pâle dépend aussi d'autres conditions.
- Une plage hachurée est celle d'une règle désactivée, ou désactivée dans ce scénario.
- Le trait rouge marque l'heure actuelle, sur le scénario actif et sur les règles indépendantes.

## Choix automatique du scénario

![Choix automatique du scénario et notification des changements](images/choix-scenario.png)

Chaque projet a un mode **Manuel** (par défaut) ou **Automatique**, réglé dans l'onglet Projets, carte « Choix du
scénario » (repliée en haut du projet). En automatique, une liste ordonnée de lignes « Si conditions → scénario »
choisit le scénario :

- la **première ligne** dont les conditions sont remplies l'emporte (une ligne sans condition est toujours remplie) ;
- sinon, le **scénario par défaut** s'applique, ou le scénario actuel est gardé si aucun n'est choisi ;
- les conditions sont les mêmes que celles des règles (groupes, ET/OU, durée de stabilité, conditions natives de
  Home Assistant) ;
- un scénario choisi **à la main** (liste, service `project_rules.set_scenario`) reste actif jusqu'à ce que le choix
  automatique change ;
- rien n'est choisi pendant les 2 minutes qui suivent le démarrage, ni quand l'automatisation générale ou le projet
  est coupé ;
- chaque changement est inscrit au journal (« automatique » ou non).

Modifier la liste, le défaut ou le mode refait le choix au calcul suivant. Supprimer un scénario retire les lignes
qui le choisissaient.

Une notification peut être envoyée à chaque changement de scénario : voir [Notifications](Notifications).
