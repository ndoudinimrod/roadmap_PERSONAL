# 🟦🟩🟨🟥 Modèle Excel de Roadmap & Gantt multi-niveaux


[ 🇬🇧 English](README.md) | **🇫🇷 Français**


Classeur Excel piloté par formules qui transforme un unique registre de tâches en **Gantt trimestriel multi-niveaux**, en **carte des actions stratégiques** et en **tableau de bord de pilotage**, avec une progression consolidée automatiquement des micro-tâches jusqu'aux thèmes. Sans macro ni complément.

> Toutes les données du classeur sont **fictives** (un programme générique de cyber-résilience) et servent uniquement à illustrer la structure.

![Tableau de bord](dashboard.png)
![Gantt](gantt.png)

## 🎯Fonctionnalités clés

- **Hiérarchie libre** : la structure repose uniquement sur le `Parent ID` (jusqu'à 12 niveaux, profondeur variable selon les thèmes).
- **Consolidation automatique** : pondération égale entre enfants directs, remontée micro-tâche → sous-tâche → tâche → thème → dashboard, sans référence circulaire.
- **Statut automatique** : 0 % = Not Started, 1–99 % = In Progress, 100 % = Completed. `Blocked` / `On Hold` se saisissent manuellement.
- **Gantt trimestriel** : tous les niveaux affichés, couleur par thème, nuance selon le statut, filtres (thème, statut, responsable, priorité, profondeur) et déploiement / repli par branche, sans macro.
- **Action map** : une ligne par action de niveau 1, alimentée depuis TASKS, avec filtres combinables.
- **Contrôles intégrés** : 26 contrôles de cohérence (erreurs bloquantes et avertissements) avec statut global sur le dashboard.
- **Scalable** : environ 1 800 lignes de tâches, 100 thèmes, 500 actions dans l'action map, jusqu'à 60 trimestres, horizon paramétrable.

## 🏗️ Structure du classeur

| Feuille | Rôle |
|---|---|
| `DASHBOARD` | KPI, répartition par statut, progression par thème et par profondeur, capacités, graphiques |
| `ACTION_MAP` | Vue stratégique des actions de niveau 1 (calculée, filtrable) |
| `TASKS` | Registre opérationnel : seul endroit où l'on saisit les tâches |
| `GANTT` | Gantt trimestriel multi-niveaux avec filtres et navigation par branche |
| `THEMES` | Référentiel des thèmes (ID, nom, responsable, couleur) et progression par thème |
| `CONFIGURATION` | Horizon du Gantt, libellés de niveaux, règle des thèmes vides, seuil d'alerte |
| `CONTROLS` | Contrôles de cohérence (E = erreurs, W = avertissements, T = thèmes, G = global, A = action map) |
| `README` | Guide d'utilisation intégré |
| `LISTS` | Feuille technique (listes dynamiques, calculs de filtres), à ne pas modifier |

## ▶️Démarrage rapide

1. Ouvrir `Roadmap_Gantt_Scalable_Template.xlsx` dans Excel (voir compatibilité).
2. Dans `THEMES`, remplacer les thèmes d'exemple par les vôtres (ID et nom uniques).
3. Dans `TASKS`, saisir une ligne par tâche : `Task ID`, `Parent ID` (vide pour un élément de premier niveau), `Theme` (éléments de premier niveau uniquement), `Task Name`, `Start Quarter`, `End Quarter` (format `Q1 2026`), `Owner`.
4. Saisir `Progress` (0–100 %) **uniquement sur les éléments sans enfant** ; les parents sont calculés.
5. Vérifier que `CONTROLS` affiche `OK`, puis explorer `GANTT`, `ACTION_MAP` et `DASHBOARD`.

Ne pas modifier les colonnes calculées (marquées `(calc)`) ni la feuille `LISTS`.

## 🛠️ Stack technique

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)

## ⚙️ Compatibilité

Formules Excel standard et tableaux structurés, sans macro. Utilise `MINIFS` / `MAXIFS` : **Excel 2019 / Microsoft 365 ou plus récent** requis. Formules également validées avec LibreOffice (plus de 262 000 formules, zéro erreur).

## 👤 Auteur

**Nimrod NDOUDI** — [LinkedIn](https://www.linkedin.com/in/nimrod-ndoudi) · [Portfolio](https://ndoudinimrod.github.io/) 


