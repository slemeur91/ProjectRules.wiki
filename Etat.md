# État

L'onglet **État** s'ouvre en premier. Il montre d'un coup d'œil, pour chaque projet, quelle règle pilote chaque cible et
si ses commandes ont été appliquées.

![Onglet État : deux projets de chauffage, l'état de chaque cible, sa règle et son statut](images/etat.png)

## Résumé

En haut, le nombre de cibles par statut : appliquées, hors de la règle, en cours, en anomalie, sans règle. Seuls les
statuts présents sont affichés.

## Un bloc par projet

L'en-tête d'un projet montre :

- le scénario actif et depuis quand (l'heure, ou la date pour un changement d'un autre jour) ;
- le nombre de cibles ;
- l'interrupteur du projet, le même que dans les autres onglets.

Un clic sur le nom replie ou déplie le projet. Un projet désactivé est replié à l'ouverture, avec la mention « Projet
désactivé » : seules ses règles de sécurité s'appliquent.

## Une ligne par cible

| Colonne | Contenu |
|---------|---------|
| **Cible** | Nom de l'entité (son identifiant au survol) |
| **État** | État actuel dans Home Assistant. Thermostat : consigne et mode, avec la température mesurée en dessous. Volet : position. Lumière allumée : luminosité. Quand la cible n'a pas ce que demande sa règle, la valeur **attendue** s'affiche en dessous |
| **Règle** | Numéro et nom de la règle qui pilote la cible, avec un bouclier pour une règle de sécurité. Un clic ouvre l'onglet Règles du projet sur cette règle, mise en évidence (son groupe se déplie s'il était replié). « Aucune règle » quand aucune ne l'emporte |
| **Statut** | Voir ci-dessous |

Les cibles sont regroupées selon la règle qui les pilote : **indépendantes du scénario**, **selon le scénario** actif, puis
**aucune règle**. Dans un groupe, elles suivent l'ordre des règles, puis leur nom.

## Statuts

| Statut | Signification | Bouton |
|--------|---------------|--------|
| **Appliquée** | La règle l'emporte et ses commandes ont été envoyées. En dessous : depuis combien de temps cette règle pilote la cible | – |
| **Hors de la règle** | La cible a été modifiée hors de la règle. En dessous : jusqu'à quand (voir [Vérification et modifications hors de la règle](Verification-et-modifications-hors-de-la-regle)) | **Reprendre** |
| En cours (envoi, attente de la cible, nouvel essai prévu…) | Les commandes ne sont pas encore toutes passées (voir [Actions](Actions#échecs)) | – |
| **Échec** ou **état jamais confirmé** | Les commandes ont échoué, ou la cible n'a jamais pris l'état demandé | **Renvoyer** |
| **Sécurité verrouillée** | Une règle de sécurité à réarmement manuel retient la cible | **Réarmer** |
| **Entité introuvable** | L'entité n'existe plus dans Home Assistant | – |
| **Libre** | Aucune règle ne l'emporte : Project Rules ne touche pas à la cible | – |

**Renvoyer** envoie à nouveau les commandes de la règle qui pilote la cible, à cette seule cible, comme « Exécuter
maintenant » dans l'éditeur de la règle (qui, lui, les envoie à toutes les cibles de la règle).

« Depuis » et « il y a » sont gardés après un redémarrage de Home Assistant. Ils ne font pas partie de l'export.

## Sur mobile

Le tableau n'a plus que deux colonnes : la cible, avec en dessous son état et sa règle, puis le statut.
