---
name: commit
description: Créer un commit conventionnel sur la branche courante en suivant la convention Conventional Commits compatible Git Flow
argument-hint: "[scope] [type: feat|fix|chore]"
disable-model-invocation: true
allowed-tools: Bash(git *)
---

# Commit conventionnel (Git Flow)

Créer un commit sur la branche courante en suivant les conventions Conventional Commits et Git Flow.

## Paramètres

- `$0` : scope optionnel (ex: `auth`, `api`, `ui`) — laisser vide pour aucun scope
- `$1` : type optionnel (`feat`, `fix` ou `chore`) — **par défaut : `feat`**

## Étapes

1. **Identifier la branche courante** avec `git branch --show-current`
2. **Déterminer le type de commit** :
   - Si `$1` est fourni et vaut `feat`, `fix` ou `chore` → utiliser cette valeur
   - Sinon → utiliser `feat` par défaut
3. **Analyser les changements** avec `git diff --staged` et `git diff` et `git status`
4. **Ajouter les fichiers modifiés** au staging avec `git add` (demander confirmation à l'utilisateur si nécessaire)
5. **Construire le message de commit** au format Conventional Commits :
   - Avec scope : `<type>(<scope>): <description>`
   - Sans scope : `<type>: <description>`
   - Si un scope est fourni via `$0`, l'utiliser
   - La description doit être concise, en anglais, en minuscules, sans point final
   - Ajouter un body si les changements sont complexes (séparé par une ligne vide)
   - Ajouter `BREAKING CHANGE:` dans le footer si applicable
6. **Créer le commit** avec `git commit -m "<message>"`
7. **Vérifier** avec `git log -1 --oneline` que le commit est bien créé
8. **Afficher le résultat et la branche distante** à l'utilisateur
9. **Gérer les erreurs** (ex: conflits, hooks qui échouent) et informer l'utilisateur
10. **Push sur la branche distante** utiliser `git push` (demander confirmation à l'utilisateur)

## Exemples de messages

- `feat(auth): add JWT token refresh mechanism`
- `fix: resolve null pointer in user service`
- `feat(api): implement pagination for list endpoints`
- `fix(ui): correct button alignment on mobile`
- `chore(release): bump version to 2.1.0`

## Règles

- Rédige en francais sauf si c'est demandé par l'utilisateur
- Ne JAMAIS utiliser `--no-verify` ou `--no-gpg-sign`
- Ne JAMAIS faire de `git commit --amend` sauf si l'utilisateur le demande explicitement
- Si le hook pre-commit échoue, corriger le problème et créer un NOUVEAU commit
- Toujours montrer le résultat du commit à l'utilisateur
