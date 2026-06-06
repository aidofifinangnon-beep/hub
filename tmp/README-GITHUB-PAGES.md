# GeoSpatial Hub Africa — Déploiement GitHub Pages

## Instructions de déploiement

### 1. Créer un dépôt GitHub
```bash
# Créer un nouveau dépôt sur GitHub nommé : geospatial-hub-africa
# OU utiliser un dépôt existant
```

### 2. Extraire les fichiers
```bash
unzip geospatial-hub-africa-github-pages.zip -d gh-pages-deploy
cd gh-pages-deploy
```

### 3. Méthode A : Déploiement via la branche `gh-pages`

```bash
git init
git checkout -b gh-pages
git add .
git commit -m "Deploy GeoSpatial Hub Africa"
git remote add origin https://github.com/VOTRE-USERNAME/geospatial-hub-africa.git
git push -u origin gh-pages
```

Puis sur GitHub :
- Aller dans **Settings > Pages**
- Source : **Deploy from a branch**
- Branch : `gh-pages` / `/ (root)`
- Cliquer **Save**

### 4. Méthode B : Déploiement via GitHub Actions

Créer le fichier `.github/workflows/deploy.yml` :

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Setup Pages
        uses: actions/configure-pages@v4
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: '.'
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

### 5. Accéder au site

Après le déploiement, votre site sera accessible à :
- `https://VOTRE-USERNAME.github.io/geospatial-hub-africa/`

## Notes importantes

- **Mode hors ligne** : En version statique (GitHub Pages), l'assistant IA fonctionne en mode hors ligne avec la base de connaissances locale. Pour le mode IA en ligne, utilisez le déploiement Vercel.
- **Pas de base de données** : La version statique n'utilise pas de base de données. Les données sont stockées dans le navigateur (localStorage).
- **Tous les modules fonctionnent** : Convertisseur, Calculs, GNSS, SIG, Carte, Rapports, Documentation — tous fonctionnent en mode client-side.
- **Le fichier `.nojekyll`** est inclus pour éviter que GitHub ne traite les fichiers `_next` avec Jekyll.

## Structure des fichiers

```
├── index.html          ← Page principale
├── 404.html            ← Page d'erreur 404
├── .nojekyll           ← Empêche le traitement Jekyll
├── _next/              ← Assets JS/CSS compilés
│   └── static/         ← Fichiers statiques
├── images/             ← Images
├── logo.svg            ← Logo
└── *.png               ← Captures d'écran
```
