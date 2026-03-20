# Phase 3 — Team Execution (mode `--team`)

Lance les agents selon le plan d'orchestration validé en Phase 2. Tu es maintenant l'**orchestrateur** : tu ne codes pas toi-même, tu supervises.

## 3A. Création et lancement des agents

Pour chaque vague du plan d'orchestration :

### Lancer les agents de la vague en parallèle

Utilise l'outil `Agent` avec les paramètres suivants pour chaque agent :

- **`subagent_type`** : `"general-purpose"`
- **`isolation`** : `"worktree"` — chaque agent travaille sur une copie isolée du repo
- **`run_in_background`** : `true` pour tous les agents sauf si tu n'en lances qu'un seul
- **`prompt`** : un prompt **complet et autonome** (voir template ci-dessous)

### Template de prompt pour chaque agent

```
Tu es un agent spécialisé dans une tâche précise. Voici ton mandat :

## Objectif
{description claire de la tâche}

## Fichiers à modifier
{liste des fichiers avec chemins exacts et description des changements attendus}

## Patterns à suivre
{conventions du projet extraites de CLAUDE.md et de la Phase 1 — inclure les exemples pertinents}

## Contraintes
- Ne modifie QUE les fichiers listés ci-dessus
- Suis les conventions de nommage et de style du projet
- Lis chaque fichier cible AVANT de le modifier
- Si tu rencontres un problème inattendu, décris-le dans ta réponse finale plutôt que d'improviser

## Vérification
Après tes modifications :
1. Vérifie que le code compile (si applicable)
2. Lance le linter si disponible
3. Résume ce que tu as fait et signale tout problème rencontré
```

**IMPORTANT** : Envoie TOUS les agents d'une même vague dans un **seul message** avec plusieurs blocs `Agent` pour maximiser le parallélisme.

## 3B. Supervision

Après le lancement de chaque vague :

1. **Attendre** la complétion des agents (tu seras notifié automatiquement — ne fais PAS de polling)
2. **Analyser** le résultat de chaque agent :
   - Succès → marquer la tâche comme terminée
   - Échec partiel → évaluer si le problème bloque les tâches suivantes
   - Échec total → diagnostiquer et relancer l'agent avec un prompt corrigé (max 1 retry)
3. **Lancer la vague suivante** dès que toutes les dépendances sont satisfaites

## 3C. Résolution de conflits

Si des agents ont modifié des fichiers de manière conflictuelle (ne devrait pas arriver si la Phase 2 a été bien faite) :

1. Identifier les conflits
2. Résoudre manuellement en choisissant la meilleure version ou en fusionnant
3. Documenter la résolution

## 3D. Intégration

Une fois tous les agents terminés :

1. Vérifier que les changements de chaque worktree ont été correctement rapportés
2. Si des agents ont travaillé en worktree, **intégrer leurs changements** dans la branche principale :
   - Examiner les diffs de chaque worktree
   - Appliquer les changements dans l'ordre logique (respecter le DAG de dépendances)
   - Résoudre les conflits éventuels
3. Faire un **test d'intégration** rapide : le projet compile-t-il ? Le linter passe-t-il ?

## Output

Résumé de l'exécution :

| Agent | Tâche | Statut | Notes |
|-------|-------|--------|-------|
| Agent-1 | ... | Terminé | — |
| Agent-2 | ... | Terminé | 1 warning mineur |
| Agent-3 | ... | Terminé | — |

Passer ensuite à la Phase 4 (Vérification) pour la validation finale.
