# niCODElas — portfolio

Portfolio professionnel de niCODElas, page statique `index.html` construite avec Vite. L’ancienne version React reste dans `src/`, inutilisée.

## Développement local

```bash
npm install
npm run dev
```

## Build de production

```bash
npm run build
```

Vite génère le site statique dans `dist/`. Les dossiers `node_modules/` et `dist/` sont ignorés par Git ; Cloudflare Pages peut reconstruire le site depuis le dépôt avec `npm run build` et `dist` comme répertoire de sortie.

Le dossier `public/` contient les visuels ; les captures des projets sont dans `public/images/projets/`. Le CV n’est plus publié.
