---
title: "TaskFlow — première version mobile"
template: prd
status: approved
version: '1.0'
approved_at: '2026-12-22'
created: "2026-12-22"
updated: "2026-12-22"
sources: ["cahier-des-charges.txt"]
---

# TaskFlow — document des exigences produit (PRD)

**Version 1.0 · Validée le 22 décembre 2026** | [Cahier des charges original](cahier-des-charges.txt)

Ce document décrit ce que l’application doit permettre de faire et comment le vérifier. **E** désigne une exigence du cahier des charges. **H** désigne une hypothèse validée pour compléter une règle ou choisir une option. Les scénarios de vérification sont approuvés. Les tests de l’application restent à effectuer.

## Sommaire

[Utilisateurs](#utilisateurs-et-besoins) · [Objectifs](#objectifs-mesurables) · [Périmètre](#périmètre) · [Règles](#règles-métier) · [Données](#données-et-responsabilités) · [Parcours](#parcours) · [Vérifications](#critères-de-réussite) · [Lots](#lots-fonctionnels) · [Validation](#décisions-et-risques)

## Utilisateurs et besoins

**E** Depuis un smartphone, une équipe TaskFlow doit pouvoir savoir qui fait quoi, suivre le travail restant et retrouver une information fiable dans un projet autorisé.

| Utilisateur | Besoin |
|---|---|
| E — Collaborateur avec un compte | Retrouver sa session, gérer son profil et voir ses projets. |
| E — Membre du projet | Consulter et organiser les tâches, repérer ses échéances et interroger les sources du projet. |
| E — Propriétaire | Gérer le projet, contrôler les accès et suivre l’avancement collectif. |

**H** Le créateur devient l’unique propriétaire et reste membre. Une même personne peut être propriétaire ici et simple membre ailleurs. Aucun administrateur global dans cette version.

## Objectifs mesurables

**H — Seuils retenus pour accepter la démonstration**

1. Deux comptes réalisent le parcours d’attribution jusqu’à la fin de la tâche. Après redémarrage, les deux retrouvent le même état.
2. Les quatre compteurs et le pourcentage correspondent exactement au jeu d’essai, y compris pour un projet vide.
3. L’assistant réussit les trois cas prévus ci-dessous, avec zéro passage interdit dans les résultats, réponses et sources.

## Périmètre

**E** Le MVP est la première version complète utilisable. Elle doit fonctionner sur appareil ou simulateur avec des données réellement lues et enregistrées dans Supabase. Tous les parcours du tableau de vérification sont obligatoires, y compris l’assistant IA.

**H** Retenir React Native avec Expo, déjà présent dans le projet. Afficher une synthèse par projet, actualiser la liste au retour sur l’écran et par geste manuel. Utiliser la description et les tâches du projet ouvert pour l’IA.

**H — Hors première version** Notifications, messagerie, import de fichiers, notes indépendantes, fonctionnement hors connexion, recherche simultanée dans plusieurs projets et publication sur les boutiques. Le temps réel automatique et le thème sombre restent optionnels.

## Règles métier

| Action | Règle obligatoire E | Précision validée H |
|---|---|---|
| Voir un projet | Seuls ses membres accèdent à ses données, y compris via l’IA. | Un compte sans projet voit une liste vide et peut créer un projet. |
| Gérer l’équipe | Seul le propriétaire ajoute ou retire un membre. | Ajout par email d’un compte existant, sans doublon. Le propriétaire ne peut pas se retirer. Au retrait, les tâches ouvertes de la personne deviennent sans responsable. Les tâches terminées conservent leur historique. |
| Gérer le projet | Respecter les droits, protéger la suppression, gérer dates et statuts actif et clôturé. | Seul le propriétaire modifie, clôture, rouvre ou supprime. Fin au plus tôt le jour du début. Projet clôturé en lecture seule sauf réouverture. Suppression du projet actif après confirmation indiquant la perte des données associées. |
| Organiser une tâche | Rattachement à un projet, assignation à un membre de ce projet, état, priorité, échéance et étiquettes (tags). | Tout membre crée et modifie les tâches ouvertes. Titre obligatoire. Zéro ou un responsable, échéance facultative, plusieurs étiquettes du même projet. Priorité basse, normale par défaut ou haute. |
| Terminer ou supprimer | Interdire la modification d’une tâche clôturée et protéger les suppressions. | « Terminée » vaut clôture définitive. Aucun changement ni suppression individuelle ensuite. Seul le propriétaire supprime une tâche ouverte après confirmation. |

**H — Calculs** Une tâche commence « à faire », peut passer « en cours » puis « terminée ». Une tâche non terminée est aussi en retard si son échéance précède la date du jour à Paris. Une tâche due aujourd’hui ou sans date ne l’est pas. Le retard ne s’ajoute pas au total. Avancement = tâches terminées divisées par toutes les tâches du projet, multipliées par 100, arrondi à l’entier le plus proche. Projet vide = 0 %.

## Données et responsabilités

**E** Supabase est le service qui gère les comptes, les données et les droits. Dans sa base PostgreSQL, chaque compte Auth reçoit un profil (profiles) à l’inscription. Les adhésions (project_members) relient profils et projets (projects). Les tâches (tasks) appartiennent à un projet. La liaison task_tags associe tâches et étiquettes (tags). Prévoir identifiants uniques, liens contrôlés, contraintes, valeurs par défaut et index pour accélérer les recherches.

**E** Les règles RLS vérifient les droits directement dans la base, même si une requête contourne l’écran. Stocker les sessions de façon sécurisée et les avatars facultatifs dans Supabase Storage. Séparer écrans, règles métier et accès aux données, avec une gestion cohérente de l’état affiché.

**E** Pour chaque projet, découper les textes en passages. Un embedding est une liste de nombres représentant le sens d’un passage. Conserver texte, embedding, informations sur la source et identifiant du projet dans une table Supabase avec pgvector et un index vectoriel adapté. Une fonction de recherche par similarité limite les passages aux projets autorisés et au projet demandé.

**E** Un service serveur (Supabase Edge Function ou équivalent) produit les embeddings et appelle le modèle. Aucune clé secrète ou de service dans l’application. L’assistant utilise les passages retrouvés pour répondre avec des sources, méthode appelée RAG. Si les passages sont insuffisants, il le dit clairement.

## Parcours

**H — Exemple de démonstration des exigences**

1. Léa ouvre son compte, crée « Lancement », ajoute Sami et lui attribue « Préparer la salle ». Sami filtre sur son nom, passe la tâche en cours puis la termine. Léa actualise son tableau de bord.
2. Sami demande où se déroule la présentation. Il vérifie la réponse en lisant la source. Léa le retire du projet. Dès la requête suivante, Sami ne peut plus consulter les tâches ni interroger ce projet.

## Critères de réussite

Chaque ligne décrit une vérification à effectuer lors du développement. Les valeurs d’exemple et modalités marquées H servent à rendre le test reproductible.

| Fonction exigée E | Action et résultat observable |
|---|---|
| Authentification et profil | S’inscrire par email et mot de passe, retrouver prénom et nom sans avatar, ajouter une image et la retrouver après reconnexion. Relancer avec session valide conserve l’accès. Une session expirée est renouvelée ou conduit à la connexion. Après déconnexion, retour arrière sans données privées. |
| Projets et membres | Créer, consulter et modifier un projet daté. Ajouter Sami, vérifier sa présence et la liste de ses projets. Clôturer et vérifier le statut. H — Rouvrir, annuler une suppression puis confirmer sur un projet d’essai. Seule la confirmation le fait disparaître. |
| Tâches | Créer et relire une tâche, modifier priorité, échéance et tags, assigner Sami puis changer l’état. Refuser un responsable extérieur. Tenter de modifier une tâche terminée directement dans la base avec un compte utilisateur, vérifier que les données restent inchangées. Tester la suppression protégée sur une autre tâche ouverte. |
| Filtres, tris et synchronisation | Pour chacun des cinq critères (état, priorité, membre, tag, échéance), tester séparément filtre puis tri sur des valeurs différentes. Vérifier la sélection et l’ordre. Une modification de Sami apparaît chez Léa après actualisation sans redémarrage. |
| Tableau de bord | H — Sur quatre tâches, une à faire due hier, une en cours due aujourd’hui et deux terminées dont une due hier, lire 1 à faire, 1 en cours, 2 terminées, 1 en retard et 50 %. Terminer la première donne 75 % et aucun retard. Vérifier aussi le projet vide. La synthèse provient de requêtes ou vues Supabase. |
| IA avec source | Inscrire « La présentation aura lieu salle Azur » dans la description. Demander « Où se tient la démo ? ». Vérifier la recherche pgvector réelle dans les traces serveur, la réponse « salle Azur » et la référence à la description. |
| IA sans réponse | Sans budget renseigné, demander le montant prévu. L’écran indique que les informations sont insuffisantes, sans inventer de chiffre. |
| Isolation et droits | Créer un second projet privé de Léa avec un mot témoin unique. Depuis le compte de Sami, vérifier son absence des listes, requêtes directes, passages IA et citations. Tenter un ajout de membre sans droit. Après retrait de Sami du premier projet, répéter les contrôles sur celui-ci. |
| Qualité mobile | Sur deux tailles d’écran, vérifier texte lisible, libellés accessibles et commandes atteignables. Observer chargement et succès. Simuler réseau coupé, formulaire invalide et accès refusé. Chaque cas affiche une explication compréhensible sans fausse confirmation. |

## Lots fonctionnels

**H — Découpage retenu** Un lot regroupe des fonctions que l’on peut montrer ensemble.

| Lot | Résultat à montrer | Dépend de |
|---|---|---|
| 1. Compte | Entrer, gérer son profil et sortir en sécurité | Supabase Auth |
| 2. Projets | Partager un espace et retirer un accès | 1 |
| 3. Tâches | Répartir, retrouver et terminer le travail | 2 |
| 4. Suivi | Lire l’avancement depuis les tâches réelles | 3 |
| 5. Assistant | Obtenir une réponse vérifiable limitée au projet | 2 et 3 |

**E — Livrables futurs** Fournir l’application exécutable, les migrations SQL (scripts qui reproduisent la base), les variables d’environnement documentées, les données de démonstration avec deux comptes et les tests mobiles et RLS avec plusieurs profils. Utiliser Git et GitHub. À chaque petite évolution, décrire l’intention, rédiger une consigne courte pour l’IA, générer, comprendre et relire, tester, corriger puis enregistrer la version. Tenir un journal des consignes importantes, décisions, erreurs, corrections et vérifications humaines.

## Décisions et risques

**H — Décisions validées** Suppression individuelle réservée au propriétaire sur tâche ouverte, projet clôturé consultable et réouvrable, assistant limité aux descriptions et tâches du projet affiché.

**H — À préciser lors de la conception** Choisir le modèle et régler le seuil de pertinence avec des questions connues et sans réponse. Pour éviter les réponses périmées, écarter les passages supprimés ou obsolètes dès la modification de la source, puis actualiser l’index. Vérifier qu’une ancienne salle ne ressort plus après changement de lieu.

**Validation du 22 décembre 2026** L’utilisateur a choisi l’option A et approuvé le PRD et toutes ses hypothèses sans modification. La validation de ce document ne lance pas le développement.
