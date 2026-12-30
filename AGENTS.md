# page2md

Extension navigateur (Chrome MV3 + Firefox MV2) 100 % offline qui copie la page active ou la sélection en Markdown propre pour LLM.

## Stack & Structure

- **Stack** : WXT `0.19.25`, TypeScript 5.7, `@mozilla/readability`, `turndown`, Vitest + jsdom (`tests/`).
- **Cibles** : Chrome MV3 et Firefox MV2 (`gecko.id = page2md@pbeheyt.local`, `strict_min_version: 140.0`, `data_collection_permissions: ['none']`).
- **Locale** : UI (menus contextuels, toast) en **français**.

## Invariants

- **100 % local / offline** : zéro appel réseau externe, aucune télémétrie. Permissions strictement minimales (`activeTab`, `scripting`, `contextMenus`, `clipboardWrite`).
- **Déclenchement & concurrence** : raccourci manifest `Ctrl+Shift+L` (compatible AZERTY/QWERTY), clic icône ou menu contextuel. Injection programmatique à la demande via `defineUnlistedScript` (`src/entrypoints/copy-page.ts`, clé `Symbol.for`), avec verrous de concurrence par `Document` (`WeakSet`) et par onglet (`background-controller.ts`).
- **Pipeline d'extraction (`extractDocumentContent`)** : sélection active prioritaire → sinon `cloneVisibleDocument` (élagage éléments cachés/bruit, aplatissement open Shadow DOM & iframes same-origin) → scoring DOM (`extractor-scoring.ts`) + Readability avec garde-fou de rétention. Extracteurs génériques dédiés pour tableaux GFM, code, MathML/LaTeX et frontières inline — **zéro overfitting par site**.
- **Toast UI** : isolé en Shadow DOM, affiche uniquement l'estimation de **tokens** (`~Xk tokens`) et préserve le focus lors de l'écriture clipboard.

## Commandes & Release

```bash
npm run check          # typecheck && test && build && build:firefox
npm run install:local  # copie builds dans ~/.local/share/browser-extensions/page2md
npm run sign:firefox   # signature AMO unlisted via web-ext (.env: AMO_JWT_ISSUER, AMO_JWT_SECRET)
```
