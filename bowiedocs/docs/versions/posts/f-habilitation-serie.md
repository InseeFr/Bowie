---
date: 2026-11-17
categories:
  - Pogues
authors: 
    - bowie_team
search:
  boost: 0.5
---

# ✨ Des habilitations pour sécuriser la modification des questionnaires

Aujourd'hui, tous les utilisateurs de Pogues peuvent consulter et modifier l'ensemble des questionnaires enregistrés dans l'outil. Si ce fonctionnement facilite le travail collaboratif, il présente aussi un risque : celui de modifier involontairement un questionnaire sur lequel on n'est pas amené à intervenir.

Avec l'augmentation du nombre d'utilisateurs, il devient nécessaire de mieux encadrer les droits de modification, sans remettre en cause la possibilité de consulter les questionnaires.

Un système d'habilitations est donc en cours de mise en place dans Pogues. Il permettra de réserver la modification des questionnaires aux concepteurs autorisés, en fonction des séries d'enquêtes sur lesquelles ils interviennent.

<!-- more -->

### Aujourd'hui, un classement par timbre, mais pas de restriction des droits

Lorsqu'un questionnaire est créé dans Pogues, un « timbre » lui est automatiquement attribué, en fonction du rattachement administratif de son créateur : unité Insee (par exemple : DG75-L501 ou DR59-SNDI) ou service statistique ministériel (par exemple : SSP/SRISE) ).

Ce timbre permet de classer et de retrouver les questionnaires d'une même équipe. En revanche, il ne détermine pas les droits d'accès : tout utilisateur de Pogues peut actuellement consulter et modifier n'importe quel questionnaire, quel que soit son timbre.

Des mécanismes existent déjà pour sécuriser la conception, notamment la possibilité de quitter un questionnaire sans enregistrer les modifications ou de retrouver les sauvegardes précédentes. Ils ne permettent toutefois pas d'empêcher une modification involontaire.

#### Demain, des droits définis par profil et par série

Pour mieux sécuriser les outils, le système d’information de la filière d'enquête disposera d’un système mutualisé d'habilitations, qui permettra de contrôler les droits des utilisateurs en fonction de leur rôle et des séries d'enquêtes sur lesquelles ils interviennent.

Ce dispositif a vocation à être déployé dans plusieurs outils, notamment Pogues et Platine.

Dans Pogues, le principe est simple : un concepteur sera habilité à modifier les questionnaires des séries pour lesquelles il dispose d'une autorisation.

Une habilitation correspond ainsi à l'association de deux éléments :

Un profil : celui de concepteur, qui donne accès aux fonctionnalités de conception et de modification des questionnaires.
Une série d'enquêtes : au sens de RMéS, qui définit le périmètre sur lequel le concepteur est autorisé à intervenir.
Par exemple, un agent pourra être habilité comme concepteur pour la série BDF, mais aussi pour plusieurs autres séries s'il intervient sur différents questionnaires. Un même agent pourra également cumuler plusieurs profils, selon les fonctions qu'il exerce dans les différentes séries auxquelles il est associé. 

#### Ce qui va changer dans Pogues

Avec la mise en place de ce dispositif, les droits de modification des questionnaires seront désormais liés à leur série de rattachement.

Concrètement :

Tous les questionnaires resteront consultables en lecture seule, y compris ceux qui ne sont pas rattachés à une série.
Seuls les concepteurs habilités pour une série pourront modifier les questionnaires qui lui sont rattachés.
Le rattachement d'un questionnaire à une série est d'ores et déjà possible dans Pogues. Il constitue une première étape dans la mise en place de ce nouveau fonctionnement.

#### Et le timbre ?

Le timbre ne disparaît pas ! Il conservera son rôle de classement, notamment pour retrouver les questionnaires d'une équipe, les questionnaires de test ou ceux qui ne sont pas encore rattachés à une série.

Les deux informations seront donc complémentaires : le timbre pour retrouver les questionnaires d'une équipe, la série pour définir les droits de modification.

L'interface de Pogues permettra de rechercher les questionnaires selon l'un ou l'autre de ces critères.

#### Prochaine étape : recenser les habilitations des concepteurs

Dans les prochains jours, les utilisateurs de Pogues seront sollicités pour indiquer les séries sur lesquelles ils doivent pouvoir concevoir et modifier des questionnaires.

Ces informations permettront à l'équipe filière d'enquête de constituer les groupes d'utilisateurs par série dans Sugoï, l'annuaire utilisé pour gérer les habilitations.

Ce travail sera réalisé en parallèle des derniers développements dans Pogues, afin que les droits soient prêts au moment de leur mise en service.

L'objectif est de disposer d'un système d'habilitations pleinement opérationnel dans Pogues début 2027.

Cette évolution permettra de mieux sécuriser les questionnaires tout en préservant leur consultation par l'ensemble des utilisateurs de l'outil.

Le système d'habilitations sera également décliné dans d'autres outils de la filière d'enquête, notamment Platine. Un prochain billet présentera les conséquences pour les utilisateurs de cet outil.