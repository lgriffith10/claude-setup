# Phase 4 — Fix

You now know the root cause, the exact location, and why it produces the observed symptoms. Only now do you propose solutions.

The cardinal rule of this phase: **never fix what you don't understand.** If you can't explain the root cause in one sentence, go back to Phase 3. A fix applied without understanding is a mask, not a cure — and masked bugs resurface at the worst possible time.

## Before proposing solutions

1. **Re-read the target file** — always read the file immediately before editing. Code may have changed since Phase 1, especially in active codebases.
2. **Verify your fix explains all symptoms** — if the bug had 3 observable symptoms and your fix only accounts for 2, you're either missing part of the root cause or there are multiple issues.
3. **Check for related occurrences** — the same pattern that caused this bug may exist elsewhere. Search for similar code that might have the same flaw.

## Propose multiple solutions

Identify **2 à 4 solutions distinctes** pour corriger le bug. Pour chaque solution, présenter :

### Format de présentation

Enter Plan Mode and present solutions using this structure:

```
## Solutions proposées

### Solution 1 : [Nom court]
**Approche** : Description concise de la stratégie (1-2 phrases)
**Fichiers impactés** : Liste des fichiers à modifier
**Étapes** :
1. Étape concrète 1
2. Étape concrète 2
3. ...
**Impact** :
- Risque : Faible / Moyen / Élevé
- Complexité : Faible / Moyenne / Élevée
- Effets de bord potentiels : description ou "Aucun"
**Avantages** : Points forts de cette approche
**Inconvénients** : Limites ou compromis

### Solution 2 : [Nom court]
...

---
**Recommandation** : Solution N — [justification en une phrase]
Quelle solution souhaitez-vous appliquer ?
```

### Critères de différenciation des solutions

Les solutions doivent varier sur au moins un de ces axes :
- **Portée** : correctif minimal vs refactoring ciblé vs refonte du mécanisme
- **Durabilité** : fix rapide temporaire vs solution pérenne
- **Risque** : changement isolé vs modification transversale

### Règles

- Toujours inclure au moins une solution minimaliste (fix chirurgical, 1-2 lignes)
- Toujours inclure au moins une solution plus robuste (qui prévient les récurrences)
- Classer les solutions de la plus simple à la plus ambitieuse
- Être honnête sur les compromis — ne pas survendre une solution

## Checkpoint utilisateur

**Attendre impérativement le choix de l'utilisateur avant d'appliquer quoi que ce soit.** Ne jamais procéder à l'implémentation sans validation explicite.

## Appliquer la solution choisie

Une fois le choix fait par l'utilisateur :

- **Changements minimaux** — appliquer uniquement ce qui est nécessaire pour la solution retenue. Ne pas refactorer le code environnant, ni ajouter d'améliorations non liées.
- **Suivre les patterns existants** — respecter le style, les conventions de gestion d'erreurs et les patterns de nommage du code environnant.
- **Retirer les artefacts de debug** — supprimer les logs ou assertions temporaires ajoutés en Phase 3 (sauf s'ils apportent une vraie valeur d'observabilité).

## Checklist de validation du fix

Avant de passer à la Phase 5 :

- Le fix traite-t-il la cause racine, pas seulement le symptôme ? (Un try/catch qui avale l'erreur n'est pas un fix.)
- Le fix est-il la solution correcte la plus simple pour l'option choisie ?
- Le fix peut-il introduire des effets de bord ? (Vérifier les appelants de la fonction modifiée, vérifier l'état partagé.)
- Si le fix est complexe ou touche plusieurs fichiers, informer l'utilisateur de la progression.

## Anti-patterns à éviter

- **Silent catch** — envelopper le code cassé dans un try/catch sans gérer l'erreur. Cela masque le bug au lieu de le corriger.
- **Blind retry** — ajouter de la logique de retry autour de code fragile sans comprendre pourquoi il échoue. Cela transforme un bug en problème de performance.
- **Sur-ingénierie défensive** — ajouter des null checks, type guards et fallbacks partout "au cas où". Corriger la cause réelle plutôt que de s'en blinder.
- **Fix cargo-cult** — copier une solution de Stack Overflow sans comprendre pourquoi elle fonctionne. Si vous ne pouvez pas l'expliquer, ne l'appliquez pas.
