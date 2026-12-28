# Gap's Universe

Portfolio personnel de [Guillaume APCHAIN](https://www.linkedin.com/in/guillaume-apchain-aa17506/), ingénieur DevOps basé à Lille.

Le site présente mon parcours professionnel, mes compétences techniques et plusieurs playlists construites à partir des samplers de magazines musicaux des années 1990 et 2000.

## Pages

- **Accueil** — présentation, domaines d'expertise et liens de contact.
- **CV** — expérience professionnelle, formation, compétences, certifications et version PDF téléchargeable.
- **Musiques** — playlists Spotify dédiées à Rock Sound, Rock One, D-Side, TRAX et Dance Attitude.

## Technologies

- HTML5
- CSS3
- Bootstrap 5.3
- JavaScript
- Nginx
- Docker
- Cloudflare Workers / Wrangler

## Aperçu local

Le site statique se trouve dans le dossier `docs/`. Il peut être servi avec n'importe quel serveur HTTP.

```bash
python3 -m http.server 8080 --directory docs
```

Puis ouvrir <http://localhost:8080>.

## Exécution avec Docker

Construire l'image :

```bash
docker build -t mindtheholegap .
```

Démarrer le conteneur :

```bash
docker run --rm -p 8080:8080 -e PORT=8080 mindtheholegap
```

L'application est ensuite disponible sur <http://localhost:8080>.

L'image Nginx repose sur `nginx/conf.d/default.conf`, qui masque les extensions HTML dans les URLs, bloque certains fichiers sensibles et applique une politique de sécurité du contenu.

## Déploiement avec Cloudflare

La configuration Wrangler utilise `docs/` comme dossier de ressources statiques :

```bash
npx wrangler dev
npx wrangler deploy
```

## Versions et releases

Release Please prépare les versions à partir des commits fusionnés dans `main` :

- `feat:` déclenche une version mineure.
- `fix:` déclenche une version corrective.
- `BREAKING CHANGE:` dans le corps du commit signale une version majeure.

Release Please ouvre une PR de release avec la version et le changelog. La fusion
de cette PR publie la release.

## Structure du projet

```text
docs/
├── index.html        # Accueil
├── cv.html           # CV en ligne
├── music.html        # Playlists musicales
└── assets/
    ├── css/          # Styles
    ├── docs/         # CV PDF
    └── images/       # Images du site
nginx/
└── conf.d/           # Configuration Nginx
Dockerfile            # Image de production
wrangler.jsonc        # Configuration Cloudflare Workers
```

## Liens

- [GitHub](https://github.com/cracker2709)
- [LinkedIn](https://www.linkedin.com/in/guillaume-apchain-aa17506/)
- [Profil e-mail](mailto:guillaume.apchain@gmail.com)

## Licence

Ce projet est distribué sous licence MIT. Consultez le fichier [LICENSE](LICENSE).
