# Instructions de collaboration — SecureBuilding

## Références et priorité
1. Consignes officielles de l'enseignant (Projets2027.pdf).
2. Conventions du cours (CoursUML_etudiant.pdf, guide_starUML.pdf).
3. Décisions explicitement approuvées par les trois étudiants.
4. Étape 03 V1.0 pour le diagramme de cas d'utilisation, Étape 02 V1.0 pour les exigences consolidées, cahier des charges V1.1 pour les règles et scénarios.
5. Définition initiale ; V1.0 du cahier des charges uniquement pour historique.

Les documents de référence sont en français. Les fichiers texte sont des extractions, non une nouvelle version validée. Consulter les PDF pour les tableaux et figures.

## Règles de travail
- Ne pas étendre le périmètre sans besoin démontré, justification et validation du groupe.
- Préserver les identifiants RM, SC, BF, ENF, HD, ACT et UC ; consigner toute modification.
- Ne pas considérer les hypothèses proposées comme approuvées.
- Garder une frontière logicielle explicite et distinguer acteurs externes, classes métier et matériel.
- ACT-04 (interface des équipements) est conservé dans le modèle de l'étape 03 comme rôle externe de communication avec le matériel, sans contrôleur autonome supplémentaire ; validation collective en attente.
- BF-SUR-004 (présence optionnelle) est proposé hors du noyau actif ; ne pas le réintroduire implicitement.
- Conserver les 19 exigences actives, 7 ENF et 9 UC conservés à l'étape 03 comme base de l'analyse du domaine. Le diagramme utilise 16 associations simples et aucune relation include, extend ou généralisation.
- Utiliser include, extend, généralisation, héritage ou interfaces seulement si leur sémantique le justifie.
- Maintenir une correspondance rigoureuse entre exigences, diagrammes et C++.
- Ne pas créer de diagrammes définitifs ni de code avant les étapes correspondantes.
- Décrire explicitement les changements, limites et décisions en attente.
- Respecter les consignes sur l'utilisation modérée de l'IA. Les étudiants doivent comprendre, vérifier et justifier chaque modèle.
- Ne pas ajouter de documents de cours non autorisés, données personnelles ou secrets au dépôt public.

## Livrables
StarUML : conserver le modèle éditable et les exports lisibles dans uml/. C++ : en-têtes et sources correspondant au modèle, main.cpp instanciant les objets concrets pertinents, compilation sans dépendances superflues. Rapport final : 1 500 mots maximum et 200 mots maximum par explication de diagramme.

## État
Étapes 01, 02 et 03 documentées, non déclarées validées collectivement. Le SVG de l'étape 03 est disponible ; aucun .mdj natif n'a été validé. Prochaine étape : analyse du domaine, après revue collective et reproduction du modèle dans StarUML.
