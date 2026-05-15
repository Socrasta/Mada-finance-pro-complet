# Déploiement sur Vercel — MADA FINANCE

## Option 1 : Déploiement via CLI (recommandé)

```bash
# 1. Installer Vercel CLI (si pas déjà fait)
npm install -g vercel

# 2. Se connecter à votre compte Vercel
vercel login

# 3. Depuis le répertoire du projet
cd /home/user/webapp

# 4. Déployer en production
vercel deploy public_vercel --prod --yes --name mada-finance
```

## Option 2 : Déploiement avec token (automatisé)

Obtenez votre token sur https://vercel.com/account/tokens puis :

```bash
export VERCEL_TOKEN="votre_token_ici"
cd /home/user/webapp
vercel deploy public_vercel --prod --yes --name mada-finance --token=$VERCEL_TOKEN
```

## Option 3 : Déploiement via interface web Vercel

1. Aller sur https://vercel.com/new
2. Importer le repo Git du projet OU glisser-déposer le dossier `public_vercel/`
3. **Project Name** : `mada-finance`
4. **Framework Preset** : Other / None
5. **Root Directory** : `public_vercel`
6. **Build Command** : (laisser vide)
7. **Output Directory** : `.` (le répertoire courant)
8. Cliquer "Deploy"

## Option 4 : Déploiement via GitHub

```bash
cd /home/user/webapp
git push origin main
```
Puis connectez le repo GitHub à Vercel via https://vercel.com/new

## Structure déployée

```
public_vercel/
├── index.html              # Page principale
├── static/
│   ├── style.css           # Styles (avec fix display PC)
│   ├── i18n.js             # Traductions fr/en/mg
│   ├── db.js               # Stockage localStorage + auth
│   ├── utils.js            # Utilitaires
│   ├── auth.js             # Authentification PIN + mot de passe
│   ├── views.js            # Vues / sections
│   ├── ai.js               # Assistant IA local (sans Gemini)
│   └── app.js              # Application principale
└── vercel.json             # Configuration Vercel (à la racine projet)
```

## Configuration Vercel (déjà présente)

Le fichier `vercel.json` à la racine du projet configure :
- Output directory : `public_vercel`
- Aucun build nécessaire (statique pur)
- Cache sur les assets statiques
- En-têtes de sécurité
- Routing SPA (toutes les routes pointent vers index.html)

## Identifiants par défaut

- **PIN** : `1234`
- **Mot de passe** : `admin`
- **Rôle** : Administrateur
