# Fuseaux horaires

**[Voir le projet sur Vercel](https://time-zone-explorer-lina-a760.vercel.app)**
**[Dépôt GitHub](https://github.com/lina-techno/fuseau-horraire)**

Explorateur pédagogique de fuseaux horaires, avec comparateur d’instants, horloges internationales et explications sur UTC, changement de date et heure d’été.

## Stack technique

HTML5 · CSS3 · JavaScript

## Utilisation

```bash
python -m http.server 8000
```

Ouvrir http://localhost:8000.

## Organisation

- `index.html` : interface.
- `style.css` : design responsive.
- `app.js` : logique.
- `vercel.json` : hébergement.

## Déploiement

Vercel, hébergement statique.

## Source

Données horaires du moteur Intl/ICU du navigateur, identifiants IANA. Les règles évoluent ; la précision dépend de la version du navigateur. Documentation : https://www.iana.org/time-zones

## Version du 1er janvier 2027

Sources et interface mises à jour à partir de l’archive fournie. Les dépendances générées, caches et secrets locaux sont exclus du dépôt.
