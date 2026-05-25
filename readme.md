# My Productivity Hub

Application de productivité personnelle complète — prête pour Netlify.

## Structure des fichiers

```
productivity-hub/
├── index.html              # Page principale
├── netlify.toml            # Config Netlify
├── css/
│   └── style.css           # Styles complets (dark/light mode)
└── js/
    ├── data.js             # Données + localStorage persistence
    ├── utils.js            # Helpers partagés
    ├── app.js              # Controller principal, navigation, search
    └── pages/
        ├── dashboard.js    # Dashboard principal
        ├── projets.js      # Gestion projets (CRUD)
        ├── objectifs.js    # Objectifs avec progress circles
        ├── taches.js       # Kanban board
        ├── livres.js       # Bibliothèque livres
        ├── videos.js       # Learning tracker
        ├── routine.js      # Daily routine + streaks
        ├── notes.js        # Journal personnel
        └── avancement.js   # Analytics & graphiques
```

## Déploiement Netlify

### Option 1 : Drag & Drop (le plus simple)
1. Allez sur [netlify.com](https://netlify.com)
2. Connectez-vous ou créez un compte
3. Sur le dashboard, faites glisser le dossier `productivity-hub/` dans la zone de drop
4. C'est déployé ! Netlify vous donne une URL en `.netlify.app`

### Option 2 : Via GitHub
1. Uploadez ce dossier sur GitHub
2. Sur Netlify → "New site from Git"
3. Choisissez votre repo
4. Build settings : aucun (site statique pur)
   - Build command : (vide)
   - Publish directory : `.` ou `/`
5. Deploy !

### Option 3 : Netlify CLI
```bash
npm install -g netlify-cli
cd productivity-hub
netlify deploy --prod --dir .
```

## Fonctionnalités

- **9 pages** : Dashboard, Projets, Objectifs, Tâches, Livres, Vidéos, Routine, Notes, Avancement
- **CRUD complet** sur tous les éléments
- **Données persistantes** en localStorage (aucune BDD requise)
- **Mode sombre / clair** (toggle en bas de la sidebar)
- **Kanban** pour les tâches (3 colonnes)
- **Cercles de progression** pour les objectifs
- **Barres de progression** animées
- **Grille d'habitudes** style GitHub
- **Graphiques** (barres SVG)
- **Recherche globale**
- **Design responsive** mobile / tablette / desktop
- **Données fictives** pré-chargées (3 projets, 5 objectifs, 10 tâches, 4 livres, 5 vidéos, 8 habitudes)

## Pour connecter une vraie base de données

Remplacez les fonctions dans `js/data.js` :
- `Store.load()` → appel API `GET /user/data`
- `Store.save()` → appel API `POST /user/data`

Compatible avec : Supabase, Firebase, PocketBase, Airtable, ou toute API REST.

## Technologies

- HTML5 / CSS3 / JavaScript Vanilla
- Google Fonts (DM Sans + DM Serif Display)
- Aucune dépendance NPM
- Aucun framework (vanilla JS pur)
- 100% statique — déployable sur Netlify, Vercel, GitHub Pages
