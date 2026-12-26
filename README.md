# Releases Explorer

Mini-site vitrine indépendant pour expliquer les générations, variantes et releases de l'écosystème ChatGPT.

## Stack
- Vite
- JavaScript vanilla (ES modules)
- CSS responsive
- Aucun backend ni variable d'environnement nécessaire

## Démarrer en local
```bash
npm install
npm run dev
```

## Construire pour la production
```bash
npm run build
npm run preview
```
Le dossier généré est `dist/`.

## Déploiement Netlify
- Build command : `npm run build`
- Publish directory : `dist`

## Déploiement Vercel
- Framework preset : Vite
- Build command : `npm run build`
- Output directory : `dist`

## Organisation
- `index.html` : document HTML d'entrée et métadonnées SEO.
- `src/main.js` : navigation, rendu des pages et interactions.
- `src/data.js` : contenu éditorial des modèles, jalons, lexique et sources.
- `src/styles.css` : design system, composants et responsive.
- `public/` : réservé aux ressources statiques.

## Pages
- `/` : accueil et présentation.
- `/releases` : catalogue avec recherche et filtres.
- `/timeline` : chronologie.
- `/glossary` : lexique.

Les routes sont gérées côté client par Vite avec fallback SPA. Pour Netlify, ajouter `_redirects` si nécessaire :
```
/* /index.html 200
```

## Maintenance du contenu
Modifier les tableaux exportés depuis `src/data.js`. Les composants lisent ces données et construisent l'affichage automatiquement. Ajouter une entrée au tableau `models` suffit pour la faire apparaître dans le catalogue.

## Convention de commentaires
Chaque fichier source commence par un commentaire décrivant son rôle. Les fonctions de rendu et les interactions sont documentées au plus près de leur responsabilité.

## Sources éditoriales
Les informations de modèles et de disponibilité évoluent rapidement. Vérifier les pages officielles avant toute mise à jour :
- https://help.openai.com/en/articles/9624314-model-release-notes
- https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- https://developers.openai.com/api/docs/models
- https://developers.openai.com/api/docs/changelog

Projet indépendant, non affilié à OpenAI. Les noms et marques cités appartiennent à leurs propriétaires respectifs.
