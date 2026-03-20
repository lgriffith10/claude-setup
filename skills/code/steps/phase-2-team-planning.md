# Phase 2 — Team Planning (mode `--team`)

Décompose le travail en tâches parallélisables et conçois l'équipe d'agents.

## 2A. Décomposition en tâches

À partir des résultats de la Phase 1 (recherche), identifie les **unités de travail atomiques**. Chaque tâche doit :

- Avoir un **objectif clair et mesurable** (ex : "Ajouter la fonction `computeVAT` dans `src/domain/tax-calculator.ts`")
- Être **testable indépendamment** si possible
- Lister les **fichiers à créer/modifier** (chemins exacts)
- Estimer la **complexité** : petite (1-2 fichiers), moyenne (3-5 fichiers), grande (6+ fichiers)

## 2B. Graphe de dépendances

Identifie les relations entre tâches :

- **Indépendantes** : peuvent être exécutées en parallèle (aucun fichier partagé, pas de dépendance logique)
- **Séquentielles** : une tâche dépend du résultat d'une autre (ex : les types doivent être définis avant les fonctions qui les utilisent)
- **Partiellement dépendantes** : peuvent démarrer en parallèle mais une doit finir avant que l'autre ne modifie un fichier partagé

Construis un **DAG (graphe acyclique dirigé)** des tâches. Visualise-le en texte :

```
Tâche A (types) ──→ Tâche C (logique métier)
                         ↓
Tâche B (UI layout) ──→ Tâche D (intégration)
```

## 2C. Conception de l'équipe

Pour chaque tâche (ou groupe de tâches liées), définis un **agent** :

| Agent | Tâche(s) | Fichiers concernés | Dépend de | Isolation |
|-------|----------|---------------------|-----------|-----------|
| Agent-1 | Tâche A | `src/domain/types.ts` | — | worktree |
| Agent-2 | Tâche B | `src/components/layout.tsx` | — | worktree |
| Agent-3 | Tâche C | `src/domain/calculator.ts` | Agent-1 | worktree |
| Agent-4 | Tâche D | `src/components/form.tsx` | Agent-2, Agent-3 | worktree |

Règles pour la conception :

- **Un agent = un périmètre de fichiers** — minimise les chevauchements entre agents
- Si deux tâches touchent le même fichier, elles doivent être soit dans le même agent, soit strictement séquentielles
- Chaque agent reçoit un **prompt complet et autonome** incluant : l'objectif, les fichiers à modifier, les patterns à suivre (issus de Phase 1), les contraintes du projet (CLAUDE.md)
- Préfère des agents **petits et focalisés** plutôt que des agents larges et complexes

## 2D. Stratégie d'orchestration

Définis l'ordre de lancement :

1. **Vague 1** : tous les agents sans dépendances → lancement en parallèle
2. **Vague 2** : agents dont les dépendances de vague 1 sont terminées → lancement dès que possible
3. **Vague N** : continuer jusqu'à complétion du DAG

## Output

Présente à l'utilisateur :

1. La **liste des tâches** avec descriptions
2. Le **graphe de dépendances** (visualisation texte)
3. Le **tableau des agents** avec leurs attributions
4. Le **plan d'orchestration** par vagues

**Attendre la validation de l'utilisateur** avant de passer à la Phase 3 (Team Execution). L'utilisateur peut vouloir fusionner/diviser des tâches, réordonner des priorités, ou ajouter des contraintes.
