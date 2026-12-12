# Nanon Claude IA

Appli web (PWA) pour Nanon : aide aux devoirs, photo d'un exercice, quiz de révision et discussion,
avec l'API Claude. La clé API n'est jamais dans la page : elle reste dans un relais Cloudflare,
protégé par un mot de passe.

**En ligne** : https://baiji.fr/nanon-IA/ (GitHub Pages, branche `main`).

## Technologies

- `index.html` : toute l'appli (HTML, CSS et JavaScript dans un seul fichier), sans étape de compilation.
- `manifest.json`, `sw.js`, `icon-*.png` : installation sur l'écran d'accueil et fonctionnement hors connexion.
- `worker/worker.js` : le relais, un Cloudflare Worker qui vérifie le mot de passe, choisit le modèle
  et les consignes, puis transmet la conversation à l'API Claude.

## Installer et lancer

La mise en place complète (clé API, relais Cloudflare, page, téléphone) est décrite pas à pas dans
[`LISEZMOI.md`](LISEZMOI.md). Ce guide date de la première version : il parle du dépôt `nanon` et de
l'adresse `baiji.fr/nanon/`, alors que le dépôt s'appelle aujourd'hui `nanon-IA` et que l'appli est sur
`baiji.fr/nanon-IA/`.

Pour essayer la page sur son ordinateur : à la racine du dépôt, lancer `python -m http.server 8000`
puis ouvrir http://localhost:8000/. Le relais n'accepte que les demandes venant de baiji.fr, donc les
réponses de Claude ne marcheront pas en local.

## Mettre à jour

- **La page** : tout ce qui est poussé sur `main` est en ligne une minute plus tard.
- **Le relais** : recopier `worker/worker.js` dans Cloudflare (Workers → `atelier-nanon` → Edit code → Deploy).
  Les secrets `ANTHROPIC_API_KEY` et `APP_PASSWORD` se règlent dans Cloudflare, jamais dans ce dépôt.
