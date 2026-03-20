---
name: pr
description: Créer une Pull Request avec une description complète (fonctionnelle et technique) basée sur les commits de la branche courante
argument-hint: "[base-branch]"
disable-model-invocation: true
allowed-tools: Bash(git *), Bash(gh *)
---

# Création de Pull Request

Créer une Pull Request complète avec une description fonctionnelle et technique basée sur l'analyse des commits et du diff de la branche courante.

## Paramètres

- `$0` : branche cible optionnelle (ex: `develop`, `main`) — **par défaut : `master`**
- `$1` : scope de la PR (ex: `auth`, `users`) **optionnel** — utilisé pour construire le titre de la PR

## Étapes

1. **Identifier le contexte**
   - Branche courante : `git branch --show-current`
   - Branche cible : `$0` ou `develop` par défaut
   - Vérifier qu'on n'est pas directement sur la branche cible

2. **Collecter les données**
   - Liste des commits depuis la divergence : `git log <base>..HEAD --oneline`
   - Diff complet : `git diff <base>...HEAD`
   - Fichiers modifiés : `git diff <base>...HEAD --stat`
   - Vérifier que la branche a bien des commits à proposer

3. **Analyser les changements en profondeur**
   - Lire les fichiers modifiés pour comprendre le contexte complet
   - Identifier les patterns : nouvelles fonctionnalités, corrections, refactoring, migrations, etc.
   - Regrouper les changements par domaine fonctionnel

4. **Déduire le titre de la PR** depuis le nom de branche Git Flow :
   - Utiliser le scope `$1` si fourni
   - Remplacer les `-` et `_` par des espaces dans `xxx`
   - Le titre doit être clair et concis en anglais

5. **Rédiger la description** au format suivant et en français (sauf si l'utilisateur demande une autre langue):

```markdown
## Summary

<!-- 2-3 phrases décrivant le but global de la PR -->

## Functional changes

<!-- Liste à puces des changements du point de vue utilisateur/métier -->
<!-- Décrire CE QUE ça fait, pas COMMENT -->

- ...
- ...

## Technical changes

<!-- Liste à puces des changements techniques groupés par domaine -->
<!-- Décrire les choix d'implémentation, les patterns utilisés, les fichiers clés -->

### <Domaine 1> (ex: API, Database, UI, Auth...)

- ...

### <Domaine 2>

- ...

## Breaking changes

<!-- Uniquement si applicable, sinon omettre cette section -->

- ...

## Commits

<!-- Liste des commits inclus -->

- `<hash>` <message>
- ...
```

6. **Pousser la branche** si elle n'est pas à jour sur le remote :
   - `git push -u origin <branche>` (demander confirmation à l'utilisateur)

7. **Créer la PR** avec `gh pr create` :
   - `gh pr create --base <base> --title "<titre>" --body "<description>"`
   - Utiliser un HEREDOC pour le body afin de préserver le formatage
   - Rédiger le contenu de la pr en suivant le principe de conventionnal commit pour le titre
   - La description de la PR doit être rédigée en francais, sauf si c'est demandé par l'utilisateur

8. **Afficher le lien** de la PR créée à l'utilisateur

## Règles

- Rédige en francais sauf si c'est demandé par l'utilisateur
- Ne JAMAIS créer de PR sans commits à proposer
- Ne JAMAIS push sans demander confirmation à l'utilisateur
- Ne JAMAIS utiliser `--force` pour le push
- La description doit être en **francais** sauf autre chose est demandé par l'utilisateur
- Les changements fonctionnels décrivent l'impact utilisateur, pas le code
- Les changements techniques sont groupés par domaine et mentionnent les fichiers clés au format `file_path:line_number` quand c'est pertinent
- Si la PR est volumineuse (>500 lignes de diff), ajouter un paragraphe "How to review" suggérant un ordre de lecture des fichiers
- Toujours retourner l'URL de la PR à l'utilisateur
