# Gestion des non-conformités

Une application Power Apps qui suit chaque non-conformité d'un laboratoire accrédité ISO/IEC 17025, du signalement au rapport signé.

Retrouver le projet sur mon portfolio : **[Gestion des non-conformités](https://sebastienoger.ca/projets/nonconformity-management)**

![Écran d'accueil de l'application : non-conformités ouvertes, actions en cours, vérifications planifiées et rapports à finaliser](images/accueil.png)

**Voir l'application en vidéo :** présentation générale, en [français](https://youtu.be/54l2evrDRsg) ou en [anglais](https://youtu.be/oWrh44XMF6M) · traitement d'un dossier, en [français](https://youtu.be/7p1tBGSLCGk) ou en [anglais](https://youtu.be/DaTqv29k_VU)

**13 écrans · 3 flux automatisés · aucune licence Premium**

Toutes les données montrées sont fictives. Le code de l'application n'est pas publié.

## Le problème

Une cliente demande des comptes au laboratoire : ses éprouvettes ont été prélevées dans le mauvais sens. Il faut isoler la plaque, refaire les essais, trouver la cause, corriger la fiche de préparation, puis prouver que l'erreur ne revient pas. Deux mois plus tard, le rapport est refusé à la signature : rien n'indique que la cliente a été informée de l'issue.

Ce seul dossier fictif compte six actions, sept preuves et deux versions de rapport. Dans un classeur Excel, sur un seul poste, ces pièces se dispersent. Le jour de l'audit, il faut pourtant montrer qui a fait quoi, et quand.

## La solution

L'application réunit le dossier au même endroit et le conduit jusqu'à sa clôture.

| Étape | Ce que fait l'utilisateur | Ce que l'application assure |
|---|---|---|
| Déclarer | Décrit l'écart, désigne un responsable | Un numéro attribué, jamais modifié |
| Analyser | Saisit les causes et leurs « 5 pourquoi » | Plusieurs analyses possibles par dossier |
| Agir | Planifie les actions, joint les preuves | Des preuves rangées dans un espace partagé |
| Vérifier | Juge si les actions ont été efficaces | Un retour aux actions si la réponse est non |
| Rapporter | Génère le rapport PDF, l'envoie à signer | Chaque version conservée |
| Clore | Dépose le rapport signé, ferme le dossier | Des enregistrements figés |

Le statut du dossier n'est jamais saisi : il se calcule d'après les faits enregistrés. Les jugements, eux, restent humains : approuver, rejeter, signer, clore.

## Mon rôle

J'ai défini le besoin, les règles métier et le modèle de données, tranché les choix de conception et validé les écrans à l'usage. Claude Code, un agent de programmation, a écrit les formules, les scripts et les tests sous ma direction.

La [chronologie du projet](docs/Chronologie.md) raconte les six semaines de développement, incidents compris.

## Construction

![Les sept statuts d'une non-conformité : ouverte, en analyse, CAPA définie, CAPA en cours, en vérification d'efficacité, en signature, close. Sans action corrective, le dossier passe de l'analyse à la signature. Une efficacité non démontrée le ramène en CAPA ; un rapport refusé ou révisé, en vérification d'efficacité.](images/cycle-statuts.svg)

*CAPA : actions correctives et préventives.* Le détail se lit dans le [logigramme complet](diagrammes/Logigramme-NC.svg) et la [règle de calcul des statuts](diagrammes/Statut-NC.svg), [expliqués ici](diagrammes/README.md) et [en anglais](diagrammes/en/README.md).

- **Power Apps** porte les 13 écrans, selon une [charte de design](docs/Charte-Design.md).
- **SharePoint** garde les données dans 11 listes et bibliothèques : non-conformités, analyses, actions, suivis, réunions, preuves, registre des rapports, rapports PDF, employés, sources de détection et causes racines. Un script PowerShell les crée.
- **Power Automate** exécute trois flux : déposer une preuve, générer le rapport PDF, déposer le rapport signé.

Deux choix structurent le modèle. Chaque enregistrement porte un lien direct vers sa non-conformité, parce que Power Fx ne fait pas de jointure. Aucun total n'est stocké : tout se recalcule à l'affichage, pour qu'un chiffre ne contredise jamais les dossiers.

## Vérification

Un contrôle qui partage l'angle mort de ce qu'il contrôle ne fait que confirmer. Quatre contrôles indépendants appliquent cette règle :

- avant chaque compilation, un script refuse la version qui ferait disparaître un écran ou un contrôle ;
- avant chaque chargement, les données sont confrontées au schéma relevé sur le site ;
- les statuts sont recalculés par un second programme, distinct de l'application ;
- le PDF généré est comparé à une maquette produite sans code commun.

Le projet compte 151 tests automatisés. Le premier contrôle est [publié ici](garde-fous/Garde-Compilation.py) avec ses 32 tests, qui se lancent avec Python seul :

```
cd garde-fous
python -m unittest test_garde_compilation
```

La démonstration repose sur [douze histoires de non-conformités](jeu-fictif/Douze-Histoires-Non-Conformites.md), écrites pour un laboratoire d'essais imaginaire selon un [contrat narratif](jeu-fictif/Contrat-Narratif-Histoires.md) et avec des [employés fictifs](jeu-fictif/Referentiel-Employes-Fictifs.md).

## Limites

- L'application constate le dépôt d'un rapport signé ; elle ne vérifie pas la signature.
- Une action corrective rejetée compte encore dans le calcul du statut : si c'est la seule, le dossier reste en CAPA.
- Le dépôt du rapport signé, éprouvé de bout en bout en septembre 2026, reste à rejouer depuis la refonte visuelle d'octobre.
- L'analyse des données sous Power BI, prévue au départ, est sortie du périmètre.

## Contact

[Sébastien Oger sur LinkedIn](https://www.linkedin.com/in/s%C3%A9bastien-oger-49009382)
