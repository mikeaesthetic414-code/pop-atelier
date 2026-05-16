# Wristed — Landing Page

Site de validation pour Wristed, marque indépendante de bracelets aftermarket compatibles avec AP×Swatch Royal Pop.

## Structure

```
.
├── index.html        # Site principal (français)
├── images/           # Photos produit
├── .nojekyll         # Désactive Jekyll sur GitHub Pages
└── README.md
```

## Numéros WhatsApp configurés

- **Principal** : +41 76 297 99 69
- **Secours** : +41 77 207 00 84

Si tu veux les modifier plus tard, ouvre `index.html` et cherche le bloc JavaScript en bas. Les variables sont :

```javascript
const WHATSAPP_NUMBER = '41762979969';        // principal, indicatif + numéro sans + ni espaces
const WHATSAPP_DISPLAY = '+41 76 297 99 69';  // affichage visuel
const WHATSAPP_BACKUP = '41772070084';        // secours
const WHATSAPP_BACKUP_DISPLAY = '+41 77 207 00 84';
```

## Déploiement sur GitHub Pages

1. Crée un repository public sur GitHub (ex. `wristed-site`)
2. Upload tous les fichiers en gardant la structure (`index.html`, `README.md`, `.nojekyll` à la racine, dossier `images/`)
3. Settings → Pages → Source : "Deploy from a branch" → main / root → Save
4. Attends 1-2 minutes, le site sera disponible sur `https://[ton-username].github.io/wristed-site/`

**Attention** : sur macOS, le fichier `.nojekyll` est caché par défaut. Vérifie qu'il est bien uploadé (sans lui, le dossier `images/` pourrait ne pas se charger correctement).

## Domaine personnalisé (optionnel)

Pour avoir `wristed.shop` au lieu de `username.github.io/wristed-site` :
1. Achète le domaine sur Namecheap ou GoDaddy (8-12€/an pour `.shop`)
2. GitHub → Settings → Pages → Custom domain → entre le domaine
3. Configure les DNS chez le registrar selon les instructions de GitHub
4. Coche "Enforce HTTPS" une fois actif

## Disclaimer légal

Wristed est une marque indépendante. Non affiliée, sponsorisée ou approuvée par Swatch Group ou Audemars Piguet. Royal Pop, Royal Oak, Swatch et Audemars Piguet sont des marques déposées de leurs propriétaires respectifs.
