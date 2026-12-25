# Modèle de Roadmap & Gantt multi-niveaux

**Excel · Piloté par formules · Sans macro · Pilotage de programme**

## Le problème

Les roadmaps de programme vivent souvent dans trois endroits déconnectés : une liste de tâches, un Gantt sur diapositives et un reporting d'avancement. La progression est ressaisie à la main, les hiérarchies sont rigides, et personne ne peut garantir que les chiffres sont cohérents.

## La solution

Un seul registre de tâches alimente tout. Une unique colonne `Parent ID` définit la hiérarchie, et le classeur calcule seul la progression, le statut, le Gantt trimestriel, l'action map et le dashboard, puis contrôle sa propre cohérence.

## Fonctionnement

- **Source unique de vérité** : les tâches sont saisies une seule fois dans `TASKS` ; toutes les autres vues sont calculées.
- **Hiérarchie libre** : jusqu'à 12 niveaux, avec une profondeur différente possible pour chaque thème.
- **Consolidation** : pondération égale entre enfants directs, remontée de la micro-tâche jusqu'au thème et au dashboard, sans référence circulaire.
- **Gantt sans macro** : couleur par thème, nuance selon le statut, filtres et déploiement / repli par branche, uniquement par formules.
- **26 contrôles intégrés** : doublons d'ID, parents introuvables, trimestres invalides, écarts de consolidation, alertes de capacité, etc., résumés en un statut global.

## Choix de conception

- Formules uniquement : le fichier reste auditable, portable et sûr à ouvrir en environnement d'entreprise.
- Des contrôles de recalcul indépendant (E08, T02, G03) comparent les valeurs consolidées à un second chemin de calcul.
- La capacité est explicite (environ 1 800 tâches, 100 thèmes, 60 trimestres) et surveillée par un seuil d'alerte.

## Résultat

Un modèle réutilisable, validé sur plus de 262 000 formules sans aucune erreur, livré avec un programme fictif de cyber-résilience (62 éléments, 5 thèmes, 3 niveaux de détail) pour illustrer la structure.

## Compétences mobilisées

Modélisation Excel avancée, suivi de programme et de portefeuille, conception de contrôles (approche GRC), documentation, assurance qualité des données.

**Liens** : dépôt GitHub (à ajouter) · Télécharger le modèle · [Portfolio](https://ndoudinimrod.github.io)

*Toutes les données présentées sont fictives.*
