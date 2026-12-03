---
date: 2026-11-10
categories:
  - Bowie
authors: 
    - bowie_team
search:
  boost: 0.31
---

# 🚀 Bowie 1.31.0 

Cette nouvelle version des outils de conception de questionnaire comporte de nouvelles fonctionnalités et quelques corrections de bugs et de sécurité avec en particulier :

- Création de questionnaires : le timbre et la série associés aux questionnaires peuvent être définis dès la création du questionnaire
- le timbre est obligatoire et est pré-rempli avec le timbre de l'organisation de l'utilisateur
- la série est facultative
- Page d'accueil des questionnaires : la série associée à un questionnaire apparaît désormais sur la page d'accueil des questionnaires.

_Ces nouvelles fonctionnalités sont un pas de plus vers la sécurisation des questionnaires : en effet, à l'avenir, si tous les questionnaires dans Pogues resteront accessibles en lecture seule, seules les personnes qui auront été autorisés à accéder à une série pourront modifier les questionnaires de cette série. Mais on vous en dira plus bientôt via un billet de blog !  
Si vous souhaitez dès à présent affecter votre questionnaire à une série, n'hésitez pas. Et si vous ne trouvez pas la série adéquate pour votre questionnaire, contactez l'unité qualité afin de créer la série._

<!-- more -->


<table>
    <tr>
        <th>Application</th>
        <th>Version</th>
        <th>Librairie de composants</th>
    </tr>
    <tr>
        <th colspan="3">Conception de questionnaires</th>
    </tr>
    <tr>
        <td>Pogues</td>
        <td> 3.8.4 ➡️ 3.11.1 </td>
        <td/>
    </tr>
    <tr>
        <td>Pogues-Back-Office </td>
        <td> 5.4.0 ➡️ 5.9.0 </td>
        <td/>
    </tr>
     <tr>
        <th colspan="3">Génération de questionnaires</th>
    </tr>
    <tr>
        <td>Java (Eno WS-Java) </td>
        <td> 3.65.1 ➡️ 3.67.0 </td>
        <td/>
    </tr>
    <tr>
        <td>Xml (Eno WS-Xml)</td>
        <td> 2.32.1 ➡️ 2.32.2 </td>
        <td/>
    </tr>
    <tr>
        <td>Support PDF (Lunatic-pdf-api) </td>
        <td>1.6.5 ➡️ 1.6.8 </td>
        <td>3.13.4  </td>
    </tr>
     <tr>
        <th colspan="3">Personnalisation de questionnaires</th>
    </tr>
    <tr>
        <td>Personnalisation de questionnaires API</td>
        <td> 3.5.1 ➡️ 3.5.2 </td>
        <td/>
    </tr>
    <tr>
        <th colspan="3">Visualisation de questionnaires</th>
    </tr>
    <tr>
        <td>Questionnaires enquêteurs (Queen)</td>
        <td> 3.7.2 ➡️ 3.7.8</td>
        <td> 3.13.4 ➡️ 4.0.2 </td>
    </tr>
        <tr>
        <td>Questionnaires web (Stromae-dsfr)</td>
        <td> 2.10.1 ➡️ 2.12.2  </td>
        <td> 3.13.4 ➡️ 4.0.2 </td>
    </tr> 
    <tr>
        <td>API pour questionnaires web et enquêteurs</td>
        <td> 5.4.0 ➡️ 6.2.0 </td>
        <td/>
    </tr> 
    <tr>
        <td>Questionnaires Coltrane (V1 Orbeon)  </td>
        <td> 5.0.3 </td>
        <td/>
    </tr> 
    <tr>
        <td>API pour questionnaires Coltrane (V1 Exist-db)  </td>
        <td> 2.1.4 ➡️ 2.2.0 </td>
        <td/>
    </tr> 
    <tr>
        <td>Orchestrateur de saisie papier</td>
        <td> 1.0.2 ➡️ 1.1.1 </td>
        <td> 3.13.4 ➡️ 4.0.2 </td>
    </tr>
    <tr>
        <th colspan="3">Mise à disposition</th>
    </tr>
    <tr>
        <td>Registre de questionnaires API</td>
        <td> 2.10.3 ➡️ 2.11.1 </td>
        <td/>
    </tr>
</table>
_______________________________________________________________________________________________________________________________________

## 🔐 Sécurité

- Correction de failles critiques identifiées sur l'orchestrateur de saisie papier

## 🐞 Bugs
### **Pogues**
- Lors de la duplication de questionnaire, le bouton "Annuler" est de nouveau fonctionnel.
- Sur la page de gestion du Détail d'un questionnaire, le bouton "Annuler" est de nouveau fonctionnel.
- Le bug empêchant d'associer un timbre à un questionnaire qui n'en avait pas est résolu.
- Le bouton Référence au TCM est de nouveau fonctionnel : il permet de proposer la liste des questionnaires ayant comme série associée "TCM".

### **Questionnaires enquêteur**
- Les raccourcis clavier pendant un remplissage de questionnaire enquêteur ont été réparés, il n'y a plus de sauts de page involontaires.

### **Questionnaires enquêteur et web**
-  Les contrôles de rond-point qu'ils soient de niveau occurrence ou de niveau rond-point de même que les contrôles de tableaux qu'ils soient de niveau ligne ou de niveau tableau ne se déclenchaient qu'une seule fois quand on utilise isnull dans la description de la condition de contrôle. La correction permet que le contrôle se déclenche à nouveau autant que nécessaire.

## ✨ Fonctionnalités Utilisateurs

### **Pogues**
- ⭐ Nouvelle page de gestion des boucles :
 Maintenant, les formulaires liés à la gestion des boucles (création, modification) s'ouvrent dans une page dédiée plutôt que dans une modale. Le fonctionnel associé est inchangé. 
- ⭐ Création de questionnaire : le timbre et la série associés aux questionnaires peuvent être définis dès la création du questionnaire 
    - le timbre est obligatoire et est pré-rempli avec le timbre de l'organisation de l'utilisateur
    - la série est facultative
- Page d'accueil des questionnaires : la série associée à un questionnaire apparaît désormais sur la page d'accueil des questionnaires.

### **Questionnaires web**
- Evolution du cleaning : 
    - Le cleaning ne se déclenche désormais qu'au changement de page ou à l'enregistrement des données de façon à ne pas effacer les données pré-remplies si l'utilisateur se trompe avant l'enregistrement des données. Cette logique existe déjà pour les questionnaires enquêteur.
    - Les filtres continuent de se mettre à jour instantanément pour respecter la logique de navigation lorsqu'on présente plusieurs questions sur la même page.


### **Orchestrateur de saisie papier**
- On filtre désormais le questionnaire permettant de réaliser la saisie d'un questionnaire papier dans les mêmes conditions que le pdf produit pour l'enquêté : les filtres reposant uniquement sur des données externes sont mis en œuvre de la même façon que sur le pdf reçu par l'enquête. Jusqu'ici on ne filtrait rien et le gestionnaire qui réalisait la saisie pouvait voir plus de questions que ce qu'il y avait sur le pdf rempli par l'enquêté. Pensez à re-génerer le questionnaire au format json Lunatic pour disposer de cette nouvelle fonctionnalité.
