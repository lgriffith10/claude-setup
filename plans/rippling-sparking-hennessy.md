# Spécification technique — Interface comptable Locataire → Opus

## Contexte

Cette procédure SQL Server constitue une **interface d'export comptable** qui transforme les factures locataires du système de gestion immobilière vers le format d'import du logiciel comptable **Opus**. Elle génère des écritures en partie double (débit/crédit) conformes au plan comptable français.

---

## 1. Vue d'ensemble du flux

```
┌─────────────────────┐     ┌──────────────────────────────────┐     ┌─────────────────────────────────┐
│  1. Purge table      │ ──▶ │  2. Génération écritures (x3)    │ ──▶ │  3. Historisation des exports    │
│  export temporaire   │     │  UNION de 3 blocs comptables     │     │  (évite les doublons)           │
└─────────────────────┘     └──────────────────────────────────┘     └─────────────────────────────────┘
```

**Table cible** : `data.export_facture_Locataire_opus` (table de staging, purgée à chaque exécution)
**Table d'historique** : `data.l_interface_locataire_opus_hist` (contrôle anti-doublon)

---

## 2. Structure de la table d'export

| Colonne | Type attendu | Description |
|---------|-------------|-------------|
| `Actif` | varchar | Nom du bâtiment (nettoyé : sans apostrophes ni "/ ") |
| `Code_journal` | varchar | Toujours `'VTE'` (journal des ventes) |
| `Date_facture` | varchar | Date d'échéance au format `dd/MM/yyyy` |
| `Piece` | varchar | Numéro de facture (`InvoiceTable.number`) |
| `Compte` | varchar | Compte comptable (varie selon le bloc) |
| `Compte_tiers` | varchar | Label du locataire (uniquement bloc 1, `NULL` sinon) |
| `Libelle` | varchar | Concaténation `label_locataire + label_facture` |
| `Debit` | varchar | Montant débit formaté `0,00` (virgule décimale) ou `'0'` |
| `Credit` | varchar | Montant crédit formaté `0,00` (virgule décimale) ou `'0'` |
| `CLE` | varchar | Clé unique : `{refexternid}_{numero_facture}` |
| `TRI` | varchar | Ordre de tri : `Ordre_1`, `Ordre_2_N`, `Ordre_3` |

---

## 3. Les 3 blocs comptables (UNION)

### Bloc 1 — Ligne client TTC (`Ordre_1`)

| Aspect | Détail |
|--------|--------|
| **Compte** | `41100000` (Clients - Comptes rattachés) |
| **Compte tiers** | Label du locataire (`RenterTable.label`) |
| **Montant source** | `InvoiceTable.TotalAmountWithVat` (TTC) |
| **Logique débit/crédit** | Positif → **Débit** / Négatif → **Crédit** |
| **TRI** | `Ordre_1` |
| **Rôle comptable** | Constate la créance client |

### Bloc 2 — Lignes de détail HT (`Ordre_2`)

| Aspect | Détail |
|--------|--------|
| **Compte** | Variable via `data.Mapping_rubrique_opus` (jointure sur `InvoicingElementCode`) |
| **Compte tiers** | `NULL` |
| **Montant source** | `InvoiceLineTable.AmountWithoutVat` (HT par ligne) |
| **Logique débit/crédit** | **Inversée** : Négatif → **Débit** / Positif → **Crédit** |
| **TRI** | `Ordre_2_{order}` (ordre de la ligne dans la facture) |
| **Rôle comptable** | Ventile le produit HT par nature de rubrique |
| **Jointure mapping** | `LEFT JOIN` → si pas de mapping, `Compte` sera `NULL` (point d'attention) |

### Bloc 3 — Ligne TVA (`Ordre_3`)

| Aspect | Détail |
|--------|--------|
| **Compte** | `44571000` (TVA collectée) |
| **Compte tiers** | `NULL` |
| **Montant source** | `InvoiceTable.TotalVatAmount` |
| **Logique débit/crédit** | **Inversée** : Négatif → **Débit** / Positif → **Crédit** |
| **TRI** | `Ordre_3` |
| **Filtre supplémentaire** | `TotalVatAmount != 0` (exclut les factures sans TVA) |
| **Rôle comptable** | Constate la TVA collectée |

### Vérification partie double

Pour chaque facture, l'écriture doit être équilibrée :

```
Débit (Bloc 1 : TTC) = Crédit (Bloc 2 : HT) + Crédit (Bloc 3 : TVA)
```

---

## 4. Filtres communs aux 3 blocs

| Filtre | Valeur | Description |
|--------|--------|-------------|
| `ClientTable.Id` | `a2ea33d3-5c78-4951-bdf1-2d65c5883798` | Client spécifique (hardcodé) |
| `InvoiceTable.State` | `2` | Factures validées/finalisées uniquement |
| `DueDate` | `>= 01/02/2026` | Factures à partir de février 2026 |
| `NOT EXISTS hist` | Jointure sur `CLE` | Exclut les factures déjà exportées |

---

## 5. Historisation post-export

Après l'insertion dans la table d'export, les factures traitées sont enregistrées dans `data.l_interface_locataire_opus_hist` :

| Colonne hist | Source | Description |
|-------------|--------|-------------|
| `Locataire` | `Compte_tiers` | Label du locataire |
| `Actif` | `Actif` | Nom du bâtiment |
| `Piece` | `CLE` | Clé unique (pas le numéro de facture) |
| `Date_facturation` | `Date_facture` | Date d'échéance |
| `import_date` | `GETDATE()` | Date d'exécution de l'export |

**Filtre** : Seules les lignes avec `Compte = '41100000'` (Bloc 1) sont historisées → 1 entrée par facture.

---

## 6. Modèle de données — Jointures

```
InvoiceTable
├── Buildings          (BuildingId)
│   └── ClientTable    (ClientId) ──── filtre client
├── LeaseTable         (LeaseId)
│   └── RenterTable    (RenterId) ──── label locataire
├── InvoiceLineTable   (InvoiceId) ── Bloc 2 uniquement
│   └── Mapping_rubrique_opus (InvoicingElementCode → compte_comptable)
└── l_interface_locataire_opus_hist (anti-doublon via CLE)
```

---

## 7. Points d'attention

1. **LEFT JOIN sur Mapping_rubrique_opus** (Bloc 2) : Si un `InvoicingElementCode` n'a pas de correspondance, le `Compte` sera `NULL`. Cela produirait une écriture comptable invalide dans Opus.

2. **Comparaison de dates au format string** : Le filtre `FORMAT(DueDate, 'dd/MM/yyyy') >= '01/02/2026'` compare des chaînes, pas des dates. Cela fonctionne par chance pour ce cas précis mais n'est pas fiable en général (ex: `'02/01/2026' > '01/02/2026'` est vrai en comparaison string mais faux en logique date).

3. **DISTINCT sur chaque bloc** : Peut masquer des doublons légitimes (ex: deux lignes de facture avec le même montant et le même code rubrique dans le Bloc 2).

4. **Purge totale** (`DELETE FROM`) : La table d'export est vidée à chaque exécution. Si deux exports tournent en parallèle, risque de perte de données.

5. **Client ID hardcodé** : Ce GUID est en dur dans la requête. À paramétrer pour la réutilisabilité.

6. **Compte 44571000 en integer** (Bloc 3) : Écrit comme `44571000` sans quotes, contrairement à `'41100000'` (Bloc 1). Conversion implicite en string — fonctionne mais incohérent.
