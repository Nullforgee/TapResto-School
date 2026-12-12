# TapResto-School

Projet de groupe pour le module OFPPT M204 – Développer en FrontEnd. Le projet utilise Create React App, JavaScript, JSX et CSS. React Router DOM, Redux Toolkit et React Redux sont installés pour les travaux de l’équipe.

## Démarrage

Installer Node.js avec npm, puis exécuter les commandes suivantes.

```bash
git clone https://github.com/Nullforgee/TapResto-School.git
cd TapResto-School
npm ci
npm start
```

Ouvrir [http://localhost:3000/TapResto-School/](http://localhost:3000/TapResto-School/). `npm run build` génère les fichiers de production dans `build/`.

## Branches de l’équipe

| Fonctionnalité | Branche |
| --- | --- |
| Authentification | `feature/authentication` |
| Plats | `feature/plats` |
| Catégories | `feature/categories` |
| Tables | `feature/tables` |

Chaque membre travaille sur sa branche. Par exemple, `git switch feature/plats` place le membre chargé des plats sur sa branche.

## GitHub Pages

Le champ `homepage` configure les chemins des fichiers pour `https://nullforgee.github.io/TapResto-School/`. Pour une publication future, activer GitHub Pages avec GitHub Actions comme source et publier le dossier `build/` généré par `npm run build`. Si l’équipe ajoute une navigation côté client, `HashRouter` permet de recharger directement une route sur GitHub Pages.
