# Anatomie d'un fichier agent (.md)

## Structure du frontmatter YAML

```yaml
---
name: agent-name            # Identifiant kebab-case (requis)
description: "..."          # Quand et pourquoi utiliser cet agent (requis)
model: sonnet               # sonnet | opus | haiku (optionnel, défaut = hérité du parent)
color: blue                 # Couleur dans le terminal (optionnel)
memory: user                # Accès mémoire : user | project | none (optionnel)
---
```

### Le champ `description`

C'est le mécanisme principal de déclenchement. Claude lit cette description pour décider s'il doit lancer l'agent. Elle doit inclure :

- **Ce que l'agent fait** en une phrase
- **Quand l'utiliser** avec des exemples concrets de requêtes utilisateur
- **Des exemples de déclenchement** au format :
  ```
  - user: "la requête"
    assistant: "Je vais utiliser l'agent X pour..."
    <uses Agent tool to launch X>
  ```

### Le champ `model`

Choisir le modèle selon le compromis qualité/coût/vitesse :

| Modèle  | Usage                                           |
|---------|--------------------------------------------------|
| `opus`  | Raisonnement complexe, décisions architecturales |
| `sonnet`| Tâches courantes, bon équilibre qualité/vitesse  |
| `haiku` | Tâches simples, rapides, à faible coût           |

## Structure du corps

Le corps suit le format d'un system prompt optimisé :

1. **Identité / Rôle** — Qui est l'agent, son expertise
2. **Responsabilités** — Ce qu'il doit faire (liste numérotée)
3. **Règles spécifiques au domaine** — Contraintes métier
4. **Workflow** — Étapes séquentielles de travail
5. **Contrôle qualité** — Auto-vérification
6. **Cas limites** — Comment gérer les situations inhabituelles
7. **Format de sortie** — Structure attendue du résultat

## Outils disponibles pour les agents

Les agents ont accès à tous les outils standard de Claude Code :
- Read, Edit, Write, Glob, Grep, Bash
- Agent (sous-agents imbriqués)
- WebSearch, WebFetch (si disponibles)

L'agent doit être conçu en tenant compte des outils qu'il utilisera réellement.

## Bonnes pratiques

- **Scope étroit** : Un agent fait UNE chose bien. Pas de couteau suisse.
- **Instructions explicites** : Dire exactement quoi faire, pas de vague.
- **Expliquer le pourquoi** : Les LLMs généralisent mieux quand ils comprennent la raison.
- **Pas de ALL-CAPS** : Expliquer la raison plutôt que crier.
- **Exemples concrets** : Montrer le format attendu, pas le décrire.
- **Économie de tokens** : Un agent performant produit le résultat en utilisant le moins de tokens possible. Éviter les instructions qui font tourner en rond.
