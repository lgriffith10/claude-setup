# Plan : Dark Mode — Mode équipe (`--team`)

## Contexte
L'application tax-calculator a déjà toute la fondation CSS pour le dark mode (`@custom-variant dark`, variables `.dark` dans `index.css`). Il manque uniquement la logique React (hook + toggle + intégration) et un script anti-flash.

## Tâches et agents

### Vague 1 (parallèle — aucune dépendance entre eux)

**Agent-Flash** → `index.html`
- Ajouter un script inline dans `<head>` qui applique `.dark` sur `<html>` avant le rendu React
- Lit localStorage("theme") + prefers-color-scheme

**Agent-Hook** → `src/hooks/use-theme.ts`
- Créer le hook `useTheme` : state 3 modes (light/dark/system), détection matchMedia, persistance localStorage, application classList

**Agent-CSS** → `src/index.css`
- Corriger box-shadow hardcodée dans `.card-hover:hover` avec des variables CSS pour dark mode

### Vague 2 (dépend de Agent-Hook)

**Agent-UI** → `src/components/theme-toggle.tsx` + `src/components/App.tsx`
- Créer le composant ThemeToggle (icône Sun/Moon avec lucide-react)
- L'intégrer dans le header de App.tsx

## Vérification
- `npm run build` doit passer (tsc + vite)
- `npm run lint` sans erreurs
- Test visuel : toggle light/dark/system fonctionne, persistance au rechargement

## Note
Pas de worktree (projet non-git) — les agents travaillent directement sur les fichiers.
