# TaskFlow · Utilisation sur téléphone

**UX validée le 22 décembre 2026 · Option A** · [PRD 1.0 approuvé](../prd.md) · [Guide visuel](DESIGN.md)

## Les trois maquettes

Exemple au 22 décembre 2026 à Paris. Ouvrir les images pour les voir en grand. Les commandes sont illustrées, sans interaction.

| [1 · Tâches](taches.svg) | [2 · Suivi](suivi.svg) | [3 · Assistant](assistant.svg) |
|---|---|---|
| ![Quatre tâches dont Préparer la salle en retard](taches.svg) | ![Deux tâches sur quatre terminées, soit 50 %](suivi.svg) | ![Salle Azur avec l’extrait de la description](assistant.svg) |

## Repères

Après connexion, **Mes projets** donne accès au profil et aux projets autorisés. Ouvrir Lancement affiche ses tâches. Trois onglets, les boutons en bas de l’écran, permettent de passer des tâches au suivi et à l’assistant du même projet. Toucher le nom du projet ou la roue dentée ouvre sa fiche et donne accès aux membres. « Projets » ramène à la liste.

## Parcours clés

1. **Entrer et partager.** Léa crée son compte, complète son profil et crée Lancement avec ses dates et la description « La présentation aura lieu salle Azur ». Elle touche Lancement → Membres → Ajouter, saisit l’adresse du compte de Sami et vérifie son apparition. Sami retrouve le projet après actualisation.
2. **Distribuer et terminer.** Léa choisit Nouvelle tâche → Préparer la salle → Responsable → Sami → Enregistrer. Sami ouvre Pour moi, touche la tâche et choisit Démarrer. Il peut modifier ses détails avant de choisir Terminer. La confirmation explique « Une fois terminée, cette tâche ne pourra plus être modifiée ni supprimée individuellement. » Annuler conserve la tâche ouverte. Terminer définitivement la verrouille après enregistrement.
3. **Vérifier l’avancement.** Léa revient dans Suivi ou touche Actualiser. Sur la maquette, toucher En retard retrouve Préparer la salle. Si Sami la termine, le résumé passe à 0 à faire, 1 en cours, 3 terminées, 0 en retard et 75 %. Les filtres personnels ne modifient jamais le résumé collectif.
4. **Vérifier une réponse.** Sami demande où se tient la démo, lit « salle Azur » et touche Description du projet pour vérifier le passage. Pour une question sur un budget absent, afficher « Je n’ai pas assez d’informations dans ce projet pour répondre. » Si la description change, écarter immédiatement l’ancien passage.
5. **Retirer un accès.** Léa choisit Membres → Sami → Retirer. Avant confirmation, expliquer que ses tâches ouvertes deviendront sans responsable et que ses tâches terminées garderont son nom. Dès le prochain refus d’accès, vider les écrans du projet, questions et sources comprises, puis revenir à Mes projets avec « Vous n’avez plus accès à ce projet. »
6. **Clôturer et gérer les suppressions.** Léa clôture le projet. Un bandeau « Projet clôturé · Lecture seule » remplace les commandes d’écriture. Seule Léa voit Rouvrir. Sur projet actif, elle peut supprimer une tâche ouverte ou le projet. Afficher son nom, proposer Annuler en premier et préciser pour le projet « Ses tâches, ses étiquettes et les accès de l’équipe seront supprimés définitivement. » Attendre la confirmation du serveur avant de revenir à la liste.

## Contenu et états de chaque écran

« Vide » indique le premier pas possible. « Chargement » décrit l’attente. « Erreur » indique comment reprendre. « Complet » montre ce que l’on voit quand les données sont disponibles. Les actions dépendent des droits.

| Écran | Vide | Chargement | Erreur | Complet |
|---|---|---|---|---|
| Démarrage | Sans session, ouvrir Connexion | Vérification de la session… | Renouvellement impossible, demander de se reconnecter | Session valide, ouvrir Mes projets |
| Inscription | Prénom, nom, email, mot de passe, Créer mon compte | Création en cours… | Préciser le champ à corriger | Profil créé, indiquer si une confirmation par email est requise |
| Connexion | Email, mot de passe, Se connecter, S’inscrire | Connexion… | « Vérifiez votre email et votre mot de passe. » | Ouvrir Mes projets |
| Profil | Initiales et Ajouter une photo | Envoi de la photo… | Conserver l’ancienne image et réessayer | Prénom, nom, email, avatar facultatif, modifier le nom ou la photo, se déconnecter |
| Mes projets | « Aucun projet pour le moment » et Créer un projet | Chargement des projets… | Réessayer | Noms, dates, rôle, actif ou clôturé, accès au profil et création |
| Créer ou modifier un projet | Nom, description, début et fin | Enregistrement… | « Choisissez une fin le jour du début ou après. » | Enregistrer puis afficher la fiche |
| Fiche projet | « Aucune description » | Ouverture du projet… | Recharger ou revenir aux projets | Nom, dates, description, statut, membres. Propriétaire seul pour modifier, clôturer, rouvrir ou supprimer selon le statut |
| Membres | Propriétaire seul, proposer Ajouter | Mise à jour de l’équipe… | « Vérifiez que le compte existe et que cette personne ne figure pas déjà dans la liste. » | Noms et rôles. Ajout par email et retrait réservés au propriétaire sur projet actif. Aucun retrait de soi |
| Tâches | « Aucune tâche » et Nouvelle tâche si autorisé. Si filtre actif, « Aucun résultat » et Tout afficher | Actualisation… | « Impossible de charger les tâches. Réessayer » | Nombre, Toutes, Pour moi, filtres, tri, cartes et création |
| Filtrer et trier | Aucun filtre, échéance croissante | Application… | Conserver les choix et réessayer | Sélections, ordre, nombre de résultats, Appliquer et Réinitialiser |
| Créer ou modifier une tâche | Titre obligatoire, description, à faire, priorité normale, sans responsable ni date, étiquettes | Enregistrement… | « Donnez un titre à la tâche » ou « Choisissez un membre actuel du projet » | Responsable unique facultatif, priorité basse, normale ou haute, date facultative, plusieurs étiquettes du projet, Enregistrer |
| Détail de tâche | Si disparue, retour à la liste | Ouverture… | Si déjà terminée, recharger en lecture seule | Tous les champs, modifier, démarrer ou terminer selon l’état. Suppression réservée au propriétaire sur tâche ouverte dans un projet actif |
| Confirmation | Action en attente, Annuler | Commandes bloquées pendant l’envoi | « Action non confirmée. Vérifiez l’état avant de réessayer. » | Fermer la fenêtre et montrer l’état enregistré |
| Suivi | Quatre zéros, 0 %, « Aucune tâche » | Calcul en cours… | « Suivi indisponible » et Actualiser | Avancement, fraction, quatre compteurs ouvrables, Actualiser |
| Assistant | « Posez une question sur ce projet » et champ de saisie | Recherche dans Lancement… | « Recherche impossible. Réessayez. » Conserver la question si accès valide | Question, réponse et extraits ouvrables ou message d’information insuffisante |
| Source | Si supprimée, proposer de reposer la question | Vérification de la source… | Si accès refusé, quitter le projet | Ouvrir la fiche projet ou le détail de tâche au passage concerné, retour à la réponse |

## Règles communes

- **Filtrer** réduit la liste. **Trier** change son ordre. Proposer séparément les deux opérations pour état, priorité, membre, étiquette et échéance. Pour moi sélectionne le membre connecté. Afficher les filtres actifs. Les compteurs du suivi ouvrent une liste filtrée sur le critère choisi, sans reprendre les autres filtres.
- **Compter** à partir de toutes les tâches enregistrées du projet. Diviser le nombre terminé par le total et arrondir le pourcentage à l’entier le plus proche. Seule une tâche ouverte datée avant aujourd’hui à Paris est en retard. Ce retard recoupe les autres catégories.
- **Actualiser** au retour sur la liste, en tirant vers le bas ou via une commande accessible. En cas de coupure, afficher « Connexion indisponible. Reconnectez-vous puis réessayez. » Ne jamais remplacer une erreur par une liste vide. Après déconnexion, effacer l’historique de navigation privée.
- **Protéger les données** en vérifiant les droits à chaque lecture ou modification, y compris pour les sources. L’assistant s’appuie exclusivement sur la description et les tâches à jour du projet ouvert. Ne jamais montrer d’extrait interdit, même brièvement.
- **Rendre les commandes accessibles** en lisant les titres puis les commandes dans l’ordre visuel. Annoncer la sélection, la progression, les erreurs et la réussite. Placer le curseur sur la première erreur, puis rendre le focus au bouton d’origine après annulation. Permettre le retour sans appliquer les filtres.

## Parcours détaillés

### Profil et session

Depuis Mes projets → Profil, modifier prénom ou nom, puis Enregistrer. Pour l’avatar, toucher Ajouter ou Changer la photo, choisir une image et vérifier l’aperçu. Annuler conserve la photo précédente. Si le téléphone refuse l’accès, proposer « Ouvrir les réglages » et « Continuer sans changer la photo ». Après confirmation du serveur, annoncer « Profil enregistré ». Vérifier le nom et la photo après reconnexion.

Se déconnecter ramène à Connexion. Le bouton retour ne doit plus révéler de données privées. En cas d’expiration pendant la saisie, tenter de renouveler la session. Si cela échoue, masquer les données et prévenir « Session expirée. Reconnectez-vous. Les modifications non enregistrées risquent d’être perdues. » Après connexion, vérifier à nouveau les droits avant toute réouverture.

### Projet et équipe

Dans un projet actif, toucher le nom ou la roue dentée → Modifier. Le propriétaire retrouve les valeurs actuelles. Corriger le nom, les dates ou la description. Si la fin précède le début, indiquer le problème sous la date et garder les valeurs saisies. Enregistrer ramène à la fiche avec « Projet mis à jour ». Annuler applique la règle de sortie ci-dessous.

Sur la fiche, choisir Membres → Ajouter. Distinguer « Ce compte est déjà membre » et « Aucun compte trouvé pour cette adresse ». Après succès, afficher le nom dans la liste. Si un simple membre tente une action réservée, afficher « Seul le propriétaire peut gérer l’équipe ». Conserver l’accès aux informations qu’il peut encore consulter.

### Tâche et étiquettes

1. Ouvrir une tâche ouverte → Modifier. Tout membre du projet actif retrouve les valeurs en cours.
2. Choisir un membre actuel ou « Sans responsable ». Choisir Basse, Normale ou Haute. Sélectionner une échéance dans le calendrier ou l’effacer.
3. Dans Étiquettes, rechercher et cocher plusieurs noms du projet. Si aucun ne convient, saisir un nom non vide puis toucher Créer. Réutiliser une étiquette existante si son nom correspond. Décocher retire le lien avec cette tâche uniquement.
4. Enregistrer, attendre « Tâche mise à jour » puis relire les valeurs. Si le responsable vient de quitter le projet, demander un nouveau choix. Annuler suit la règle de sortie.
5. Pour changer l’état depuis le détail, toucher Démarrer ou directement Terminer. Une tâche déjà en cours propose Terminer. Après confirmation définitive, afficher « Tâche terminée · Lecture seule ». La consultation reste possible.

### Filtres et tris

Dans Tâches → Filtrer et trier, choisir les critères, puis un seul ordre de tri et son sens. Appliquer ferme le panneau et affiche le nombre de résultats. Annuler conserve la liste précédente. Réinitialiser puis Appliquer rétablit Toutes et le tri par échéance croissante.

| Critère | Exemple de filtre | Ordre croissant |
|---|---|---|
| État | En cours | À faire, En cours, Terminée |
| Priorité | Haute | Basse, Normale, Haute |
| Membre | Sami ou Sans responsable | Nom de A à Z |
| Étiquette | Logistique | Première étiquette par ordre alphabétique |
| Échéance | Jour, période incluse ou Sans échéance | Date la plus proche dans l’ordre chronologique |

Inverser le sens inverse les valeurs renseignées. Les valeurs absentes restent à la fin. Départager les égalités par titre de A à Z. Les critères se cumulent. Par exemple, Pour moi et Haute affichent uniquement mes tâches de priorité haute. Si le résultat est vide, proposer Tout afficher. Pour vérifier le PRD, essayer chaque ligne seule en filtre, puis en tri sur deux valeurs distinctes.

## Cas particuliers et messages

| Situation | Comportement attendu |
|---|---|
| Retour ou annulation après modification du profil, projet ou tâche | « Quitter sans enregistrer ? Vos modifications seront perdues. » Proposer « Continuer la modification » puis « Quitter sans enregistrer ». Sans changement, revenir directement. |
| Envoi en cours ou incertain | Empêcher le double envoi. Si la connexion coupe pendant l’enregistrement, vérifier la version enregistrée avant de recommencer. Annoncer la réussite seulement après confirmation. |
| Autre membre ayant enregistré une modification | « Cette tâche a changé depuis son ouverture. » Préserver la saisie tant que les droits le permettent. Montrer les valeurs récentes et laisser l’utilisateur reprendre sa modification sans écraser automatiquement le travail de l’autre. |
| Tâche terminée pendant la saisie | Bloquer l’enregistrement, recharger le détail et afficher « Un autre membre a terminé cette tâche. Elle ne peut plus être modifiée. » |
| Projet clôturé pendant la saisie | Bloquer toute écriture et afficher la dernière version enregistrée avec « Projet clôturé · Lecture seule ». Après réouverture, recharger les droits et les données. |
| Retrait d’accès ou suppression du projet | Fermer aussi les formulaires et confirmations. Effacer les données du projet, y compris les brouillons, et revenir à Mes projets. Le retrait d’accès prime sur la confirmation de sortie. |
| Dates relatives | Selon la date à Paris, écrire Aujourd’hui ou Demain. Au changement de jour, recalculer les libellés et les retards. Une tâche terminée ne porte jamais la mention En retard. |
| Question vide ou déjà envoyée | Désactiver l’envoi pour une saisie vide ou composée d’espaces. Pendant la recherche, empêcher un second envoi. En cas d’échec, proposer Réessayer si l’accès reste valide. |
| Source modifiée ou supprimée | Revérifier les droits et la version avant d’afficher une réponse et à l’ouverture de sa source. Retirer toute réponse devenue obsolète dès que le changement est connu. Pendant la mise à jour, afficher « Les informations du projet sont en cours de mise à jour. Réessayez dans quelques instants. » Relancer la recherche sur les sources à jour. |
| Projet clôturé et assistant | Autoriser les questions en lecture seule. La réponse reste consultable avec sa source durant la consultation. Ne pas conserver d’historique de conversation. |

## Décisions UX validées le 22 décembre 2026

L’option A confirme les douze choix ci-dessous et les corrections de l’audit. Les règles du PRD restent inchangées.

| Référence UX | Décision |
|---|---|
| H1 | Thème clair indigo et vert, police du téléphone. |
| H2 | Trois onglets Tâches, Suivi et Assistant, illustrés par les maquettes. |
| H3 | Toutes les tâches à l’ouverture, avec le raccourci Pour moi. |
| H4 | Nom du projet et roue dentée pour accéder à sa fiche et à ses paramètres. |
| H5 | Confirmation avant de terminer définitivement une tâche. |
| H6 | Passage direct de À faire à Terminée autorisé. |
| H7 | Échéance croissante par défaut, valeurs absentes en dernier. |
| H8 | Filtres cumulables et tri dans les deux sens. |
| H9 | Nom et dates du projet obligatoires, descriptions facultatives. |
| H10 | Création des étiquettes depuis la tâche. |
| H11 | Assistant consultable dans un projet clôturé. |
| H12 | Aucun historique de conversation enregistré. |

## Vérification prévue sur téléphone

Essayer les parcours à 360 et 430 de largeur, puis avec texte agrandi et clavier ouvert. Vérifier les titres longs, les commandes du bas et la lecture à voix haute. Simuler une perte de réseau, un retrait d’accès et une tâche terminée par un autre membre. Ces essais restent à réaliser sur l’application.
