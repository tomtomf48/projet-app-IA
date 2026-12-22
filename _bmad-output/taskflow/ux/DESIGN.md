---
name: TaskFlow
description: Organisation des tâches sur mobile, UX validée le 22 décembre 2026
colors:
  primary: '#4338CA'
  pressed: '#312E81'
  selected: '#ECEBFF'
  canvas: '#F4F6FC'
  surface: '#FFFFFF'
  ink: '#182140'
  muted: '#52607A'
  success: '#11684B'
  danger: '#B42330'
  warning-surface: '#FFE9E9'
  disabled: '#E2E6EF'
  success-surface: '#E6F7EF'
  progress: '#75E7BB'
typography:
  title: {fontFamily: system-ui, fontSize: 29px, fontWeight: 700, lineHeight: 36px}
  heading: {fontFamily: system-ui, fontSize: 20px, fontWeight: 600, lineHeight: 26px}
  body: {fontFamily: system-ui, fontSize: 16px, fontWeight: 400, lineHeight: 24px}
  label: {fontFamily: system-ui, fontSize: 14px, fontWeight: 600, lineHeight: 20px}
rounded: {md: 12px, lg: 16px, xl: 22px}
spacing: {unit: 4px, gap: 12px, gutter: 20px}
components:
  primary-button: {backgroundColor: '{colors.primary}', color: '{colors.surface}', height: 48px, borderRadius: '{rounded.md}'}
  card: {backgroundColor: '{colors.surface}', borderRadius: '{rounded.lg}'}
---
# TaskFlow · Guide visuel

**UX validée le 22 décembre 2026 · Option A** · [Parcours et décisions](EXPERIENCE.md) · [PRD validé](../prd.md)

## Brand & Style

Une liste claire pour répondre d’un coup d’œil à « Qui fait quoi et pour quand ? ». La première ligne nomme l’action, la deuxième indique son état et la troisième situe la personne et la date. Les valeurs techniques en tête de fichier permettent de réutiliser les mêmes réglages partout.

## Colors

| Usage | Couleur | Règle |
|---|---|---|
| Action principale | Indigo #4338CA | Texte blanc. Au toucher, fond #312E81. |
| Sélection | Lavande #ECEBFF | Texte indigo, icône et état sélectionné annoncé à voix haute. |
| Page et cartes | #F4F6FC et blanc #FFFFFF | Garder les groupes distincts par l’espacement. |
| Texte | Encre #182140 et gris #52607A | Gris pour les précisions sur fond clair. |
| Réussite | Vert #11684B | Toujours écrire « Terminée ». Sur le panneau marine, anneau menthe #75E7BB. |
| Alerte | Rouge #B42330 | « En retard » sur blanc ou rose #FFE9E9. Réserver le bouton rouge plein à la suppression ou au retrait. |

## Typography

Police du téléphone, San Francisco sur iPhone et Roboto sur Android. Tailles en unités adaptées à l’écran. Titre 29 gras, section 20 demi-gras, tâche 17 demi-gras, texte 16, précision 14 minimum. Le pourcentage peut atteindre 54. Respecter le grossissement choisi sur le téléphone. Les titres longs passent à la ligne.

## Layout & Spacing

Une colonne, marges de 20, réduites à 16 sous 360 de largeur. Espaces de 8 entre commandes et 12 entre groupes, 20 à 24 entre sections. Deux colonnes de compteurs, puis une si les nombres ou libellés débordent. Laisser de la place aux bords du téléphone et au clavier. Faire défiler le contenu au-dessus des commandes fixes.

## Elevation & Depth

Cartes sans ombre. Les filtres montent du bas sur un fond assombri. Une confirmation occupe le centre, avec le nom de l’élément concerné et les conséquences de l’action.

## Shapes

Angles arrondis de 12 pour les commandes, 16 pour les cartes et 22 pour le résumé. Cercle réservé à l’avatar et à la progression.

## Components

| Élément | Présentation et réaction |
|---|---|
| Bouton principal | Hauteur minimale 48, texte 16 demi-gras. Un verbe précis. Pendant l’envoi, afficher « Enregistrement… » et bloquer le double appui. |
| Secondaire et danger | Annuler sur blanc avec contour gris. Supprimer en blanc sur rouge. Bouton indisponible sur fond #E2E6EF avec texte #52607A et raison écrite. |
| Champ | Libellé visible au-dessus, contour gris, intérieur blanc, hauteur minimale 48. Au focus, contour indigo de 2. Erreur sous le champ en rouge avec consigne. |
| Navigation | Retour aux projets à gauche. À droite, nom et roue dentée forment un seul bouton « Fiche et paramètres du projet ». En bas, icône et texte par destination. Fond lavande sur la destination active. |
| Carte de tâche | Toute la carte ouvre le détail. Trait de couleur doublé du statut écrit. Afficher « Sans responsable » ou « Sans échéance » selon le cas. Priorité haute écrite. Étiquettes visibles dans le détail. |
| Filtres | Choix actif indigo plein. Afficher le nombre de filtres appliqués et un moyen de les effacer. |
| Suivi | Pourcentage et fraction lisibles indépendamment de l’anneau. Chaque compteur ouvre la liste correspondante. |
| Assistant | Question blanche sur indigo, réponse sur blanc, citation sur lavande avec titre ouvrable. Flèche d’envoi nommée « Envoyer la question ». |
| Profil | Photo ronde ou initiales accompagnées du nom. |
| Date | Champ avec calendrier et date complète. Jour choisi en blanc sur indigo, aujourd’hui entouré. Proposer « Effacer » pour les dates facultatives. Dans la liste, écrire « Aujourd’hui » ou « Demain ». Pour une tâche ouverte en retard, afficher la date et « En retard » en rouge. |
| Responsable | Liste de lignes de 48 minimum avec initiales et nom. Une seule coche sur fond lavande. Placer « Sans responsable » en premier. |
| Priorité | Trois choix écrits Basse, Normale et Haute. Cocher le choix actif sur fond lavande. Empiler si besoin. La priorité haute reste distincte du retard. |
| Étiquettes | Petits libellés arrondis sur plusieurs lignes. Dans le sélecteur, une coche par choix, recherche par nom et commande « Créer ». Chaque retrait annonce « Retirer [nom] de cette tâche ». |
| Réussite et erreur | Sous le titre, coche verte sur #E6F7EF ou icône d’alerte rouge sur #FFE9E9 avec texte explicite. Annoncer le message au lecteur d’écran. Laisser l’erreur visible jusqu’à correction. |
| Chargement | Cercle indigo de 20 sur fond clair et verbe précis, par exemple « Recherche en cours… ». Garder le texte si les animations sont réduites. Bloquer uniquement les commandes concernées. |
| Lecture seule | Bandeau lavande sous le titre, cadenas et motif en encre. Masquer les actions interdites. Pour un projet clôturé, afficher « Rouvrir » au propriétaire uniquement. |
| Saisie de question | Flèche grise sur #E2E6EF si la saisie est vide ou ne contient que des espaces. Activer en indigo dès le premier caractère utile. Pendant la recherche, remplacer la flèche par un indicateur. |

## Do's and Don'ts

Prévoir 48 × 48 par cible tactile et un contour visible au clavier. Viser un contraste de 4,5 pour 1 pour le texte courant. Ne jamais signaler un retard par la couleur seule, masquer une erreur dans un message fugitif ou afficher une réussite avant confirmation du serveur.

**Choix visuel validé (H1)** — Thème clair indigo, police du téléphone et dimensions ci-dessus. Les trois maquettes illustrent ces règles. En cas d’écart, suivre ce guide pour l’apparence et EXPERIENCE.md pour les actions.
