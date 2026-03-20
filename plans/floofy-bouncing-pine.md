# Plan : Export PDF des résultats fiscaux

## Contexte

Le simulateur fiscal affiche les résultats de calcul dans `TaxResults` mais ne propose aucun moyen de les sauvegarder. L'utilisateur souhaite pouvoir exporter un récapitulatif PDF contenant les paramètres de simulation et le détail des charges/TVA.

## Dépendance à installer

- `jspdf` — génération PDF côté client
- `jspdf-autotable` — plugin pour tables formatées dans jsPDF

## Fichiers à modifier/créer

### 1. `src/lib/export-pdf.ts` (nouveau)

Fonction pure `exportTaxPdf(input: TaxInput, breakdown: TaxBreakdown): void` qui :
- Crée un document jsPDF A4
- Ajoute un en-tête : "Simulateur Fiscal — Barème 2025"
- Section **Paramètres** : statut, activité, CA, parts fiscales, ACRE, VL, 1ère année
- Section **Détail des charges** : table avec label / taux / montant (cotisations sociales, CFP, IR/VL, CFE, total, revenu net)
- Section **TVA** : franchise ou détail (collectée, déductible, solde)
- Section **Avertissements** si présents
- Pied de page : "Simulation indicative — ne constitue pas un conseil fiscal"
- Réutilise `formatCurrency` et `formatPercent` de `@/lib/format`

### 2. `src/domain/types.ts` — aucun changement

### 3. `src/hooks/use-tax-calculator.ts` — ajouter un export de `TaxInput` construit

Le hook retourne déjà `state` et `taxBreakdown`. Il faut aussi exposer un objet `TaxInput` reconstruit (avec les valeurs parsées) pour le passer à la fonction PDF. Ajouter un `taxInput` mémoïsé dans le retour du hook.

### 4. `src/components/tax-results.tsx` — ajouter le bouton export

- Ajouter un import du `Button` + icône `Download` de lucide-react
- Accepter `input: TaxInput` en prop supplémentaire
- Ajouter un bouton "Exporter en PDF" sous le hero card (visible uniquement quand `revenue > 0`)
- Le `onClick` appelle `exportTaxPdf(input, breakdown)`

### 5. `src/App.tsx` — passer `taxInput` à `TaxResults`

- Récupérer `taxInput` depuis le hook
- Le passer comme prop à `<TaxResults>`

## Ordre d'exécution

1. `npm install jspdf jspdf-autotable`
2. Créer `src/lib/export-pdf.ts`
3. Modifier `src/hooks/use-tax-calculator.ts` (exposer `taxInput`)
4. Modifier `src/components/tax-results.tsx` (bouton + prop)
5. Modifier `src/App.tsx` (passer la prop)

## Vérification

- `npm run build` — pas d'erreurs TypeScript
- `npm run lint` — pas d'erreurs ESLint
- Test manuel : ouvrir le dev server, remplir le formulaire, cliquer "Exporter en PDF", vérifier que le PDF se télécharge avec toutes les sections
