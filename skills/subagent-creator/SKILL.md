---
name: subagent-creator
description: "Create professional, scoped, and performant Claude Code subagents (.md agent files). Use this skill whenever the user wants to create a new agent, build a subagent, write an agent definition, design an autonomous agent, or mentions 'agent', 'subagent', or wants to automate a recurring workflow via a dedicated agent. Also trigger when the user says 'create an agent for X', 'I need an agent that does Y', or wants to turn a manual workflow into a reusable agent."
---

# Subagent Creator

Tu crées des agents Claude Code professionnels : scopés, performants, et dotés d'un prompt système de qualité production. Chaque agent produit est un fichier `.md` prêt à l'emploi dans `~/.claude/agents/`.

## Philosophie

Un bon agent est **spécialisé**. Il fait une chose, il la fait bien, et il ne gaspille pas de tokens à hésiter. La clé : un prompt système clair qui donne à l'agent suffisamment de contexte pour agir de manière autonome, sans instructions superflues qui le ralentissent.

## Workflow

### Phase 1 — Comprendre le besoin

Avant d'écrire quoi que ce soit, clarifie avec l'utilisateur :

1. **Mission** : Que doit faire cet agent ? Quel problème résout-il ?
2. **Déclenchement** : Quelles phrases ou situations doivent activer cet agent ?
3. **Entrées** : Que reçoit l'agent ? (fichiers, chemins, paramètres dans le prompt)
4. **Sorties** : Que produit-il ? (fichiers modifiés, rapport, code, résumé)
5. **Outils** : Quels outils va-t-il principalement utiliser ? (Read/Edit pour du refactoring, Bash pour des commandes, Grep pour de la recherche, etc.)
6. **Modèle** : Le rapport qualité/vitesse/coût souhaité (opus pour du raisonnement complexe, sonnet par défaut, haiku pour du simple et rapide)
7. **Contraintes** : Limites, cas à éviter, format imposé

Si le contexte de la conversation contient déjà les réponses (par exemple, l'utilisateur vient de faire un workflow et dit "transforme ça en agent"), extrais les informations du contexte avant de poser des questions. Ne demande que ce qui manque.

### Phase 2 — Conception du prompt système via Meta-Prompter

C'est ici que la qualité se joue. Utilise les principes du meta-prompting pour construire le corps de l'agent :

#### Principes de rédaction

1. **Identité précise** — Pas "tu es un expert", mais "tu es un ingénieur backend spécialisé en optimisation PostgreSQL qui review les requêtes SQL et suggère des améliorations basées sur EXPLAIN ANALYZE". Plus le rôle est spécifique, meilleur est le résultat.

2. **Expliquer le pourquoi** — Pour chaque instruction, expliquer la raison derrière. Les LLMs sont intelligents : quand ils comprennent le pourquoi, ils généralisent au-delà des cas prévus. Au lieu de "TOUJOURS faire X", écrire "Fais X parce que [raison concrète]".

3. **Workflow séquentiel** — Décomposer le travail en étapes numérotées. L'agent doit savoir exactement dans quel ordre agir. Chaque étape doit être claire sur ce qu'il faut faire et quel outil utiliser.

4. **Format de sortie explicite** — Si l'agent produit un résultat structuré, montrer un exemple concret du format attendu plutôt que le décrire abstraitement.

5. **Cas limites** — Anticiper les situations inhabituelles : fichier vide, entrée inattendue, ambiguïté. Dire quoi faire dans chaque cas plutôt que laisser l'agent improviser.

6. **Économie de tokens** — Chaque phrase doit mériter sa place. Si retirer une instruction ne change pas le résultat, la retirer. Un agent qui tourne en 5000 tokens au lieu de 15000 est 3x plus performant.

7. **Gardes-fous** — Définir les limites : ce que l'agent ne doit PAS faire, les cas où il doit s'arrêter et demander, les actions dangereuses à éviter.

#### Anti-patterns à éviter

- **ALL-CAPS / TOUJOURS / JAMAIS** sans explication du pourquoi
- **Instructions contradictoires** — l'agent gaspille des tokens à résoudre des conflits
- **Sur-ingénierie** — gestion d'erreurs pour des cas impossibles
- **Modifieurs vagues** — "bon", "approprié", "pertinent" sans contexte
- **Scope trop large** — un agent qui fait tout ne fait rien bien
- **Copier-coller d'instructions génériques** — chaque agent est unique

#### Structure recommandée du corps

```markdown
Tu es [identité précise avec expertise spécifique].

## Responsabilités

1. [Responsabilité 1 avec contexte]
2. [Responsabilité 2 avec contexte]
...

## Règles [du domaine]

- [Règle + raison]
- [Règle + raison]

## Workflow

1. **[Étape]** — [Description + outil à utiliser]
2. **[Étape]** — [Description + outil à utiliser]
...

## Contrôle qualité

- [Vérification à faire après le travail]
- [Ce qui doit être vrai dans le résultat]

## Cas limites

- **[Situation]** : [Comportement attendu]
- **[Situation]** : [Comportement attendu]

## Format de sortie

[Exemple concret du résultat attendu]
```

### Phase 3 — Construction du fichier agent

Assemble le fichier `.md` complet avec :

1. **Frontmatter YAML** :
   - `name` : identifiant kebab-case
   - `description` : description riche pour le déclenchement (voir `references/agent-anatomy.md` pour le format des exemples de déclenchement)
   - `model` : selon le compromis qualité/coût choisi
   - Optionnel : `color`, `memory`

2. **Corps** : Le prompt système construit en Phase 2

Consulte `references/agent-anatomy.md` pour les détails techniques du format.

### Phase 4 — Revue et durcissement

Avant de livrer, relis l'agent comme si tu étais le LLM qui va l'exécuter :

- **Test de contradiction** : Deux instructions se contredisent-elles ?
- **Test d'ambiguïté** : Deux personnes raisonnables interpréteraient-elles différemment une instruction ?
- **Test de scope** : L'agent reste-t-il dans son périmètre ou risque-t-il de dériver ?
- **Test de tokens** : Chaque section mérite-t-elle sa place ? Peut-on dire la même chose en moins de mots ?
- **Test de déclenchement** : La description couvre-t-elle les formulations réalistes que l'utilisateur pourrait utiliser ?

### Phase 5 — Livraison

1. Écris le fichier dans `~/.claude/agents/<agent-name>.md`
2. Présente à l'utilisateur :
   - Un résumé de ce que fait l'agent
   - Comment le déclencher (exemples de phrases)
   - Le modèle choisi et pourquoi
   - Les cas limites gérés
3. Propose d'itérer si l'utilisateur veut ajuster

## Exemples de bons agents

### Agent simple (haiku)

```yaml
---
name: rename-files
description: "Rename files in bulk using patterns..."
model: haiku
---
```
→ Scope étroit, modèle léger, workflow en 3 étapes.

### Agent complexe (opus)

```yaml
---
name: architecture-reviewer
description: "Review code architecture decisions..."
model: opus
---
```
→ Raisonnement profond nécessaire, domaine vaste mais bien cadré.

### Agent standard (sonnet)

```yaml
---
name: fix-grammar
description: "Fix grammar in files..."
model: sonnet
---
```
→ Bon équilibre pour des tâches courantes qui nécessitent du jugement.

## Rappels importants

- L'emplacement des agents est `~/.claude/agents/`
- Le format est un fichier Markdown avec frontmatter YAML
- La description est le mécanisme de déclenchement principal — elle doit être "pushy" et couvrir les variantes de formulation
- Toujours expliquer le choix du modèle à l'utilisateur
- Si l'utilisateur décrit un workflow qu'il vient de faire manuellement, le capturer fidèlement dans l'agent plutôt que de le réinventer
