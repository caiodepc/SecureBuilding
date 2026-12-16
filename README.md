# SecureBuilding

Projet académique de modélisation UML — ISMIN 2A, Mines Saint-Étienne — Sujet C : logiciel de gestion d'un bâtiment sécurisé (matériel et logiciel).

**Échéance : 7 janvier 2027, 16 h.** Équipe de trois étudiants. Langue de travail documentaire : français.

## Objectif
Modéliser un système centralisé de contrôle d'accès RFID, gestion des utilisateurs, badges et permissions, zones, surveillance des portes, alarmes, administration, traçabilité et urgences. Le projet est un modèle académique accompagné d'un squelette C++ compilable, pas un produit industriel certifié.

## Organisation
- `docs/00-definition/` : définition préliminaire et roadmap.
- `docs/01-specifications/` : cahier des charges V1.1, référence de travail.
- `docs/02-acteurs-exigences/` : étape 02 V1.0, acteurs, exigences, cas candidats et matrices.
- `docs/03-cas-utilisation/` : étape 03 V1.0, descriptions, traçabilité et guide StarUML.
- `docs/archive/` : cahier des charges V1.0, remplacé par V1.1.
- `uml/` : modèles StarUML (.mdj) à réaliser et exports des diagrammes ; [diagramme de cas d'utilisation SVG](uml/use-case/SecureBuilding_E03_UseCase.svg).
- `cpp/` : futur squelette C++ (en-têtes, sources, main.cpp).
- `report/` : futur rapport final.

Les fichiers .txt sont des extractions textuelles des PDF, utiles pour la recherche et les assistants. Les PDF originaux des étapes 00 à 02 sont présents et priment pour la mise en page et les tableaux. Les deux PDF de l'étape 03 restent à déposer (document dans `docs/03-cas-utilisation/`, diagramme dans `uml/use-case/`).

## Avancement
| Étape | Statut |
|---|---|
| 01 — Spécifications fonctionnelles V1.1 | Document produit, validation collective en attente |
| 02 — Acteurs et exigences V1.0 | Document produit, validation collective en attente |
| 03 — Cas d'utilisation V1.0 | Diagramme SVG et documentation produits ; reproduction StarUML et validation collective en attente |
| 04 — Analyse du domaine | À faire |
| 05 — Classes | À faire |
| 06 — Séquences | À faire |
| 07 — États-transitions | À faire |
| 08 — Diagrammes complémentaires | À faire |
| 09 — Génération et adaptation C++ | À faire |
| 10 — Compilation et validation croisée | À faire |
| 11 — Rapport final | À faire |

## Référentiel et contraintes
19 exigences fonctionnelles actives, 7 non fonctionnelles, 4 acteurs candidats (3 humains et 1 interface des équipements), 9 cas d'utilisation conservés dans le modèle de l'étape 03, 16 associations, sans include, extend ni généralisation. Le regroupement des équipements et le retrait du capteur de présence optionnel restent à valider. Aucun nouveau besoin sans justification et accord du groupe.

Rapport final PDF de 1 500 mots maximum, 200 mots maximum par explication de diagramme ; archive C++ compilable. Diagrammes obligatoires : cas d'utilisation, classes, séquence **ou** communication, états-transitions. Déploiement envisagé compte tenu du matériel. Ne pas ajouter de diagrammes inutiles. Voir les consignes officielles du cours, conservées séparément.

Consulter [AGENTS.md](AGENTS.md) avant toute modification assistée par IA.
