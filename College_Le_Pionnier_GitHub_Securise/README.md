# Collège Le Pionnier — site institutionnel

Site vitrine statique du Collège Le Pionnier à Kolwezi (RDC), conçu pour être publié sur **GitHub Pages**.

## Aperçu du projet

- `index.html` : page principale.
- `404.html` : page d'erreur personnalisée.
- `assets/css/style.css` : styles et adaptation mobile.
- `assets/js/main.js` : menu mobile et année du pied de page.
- `assets/` : logo et illustrations SVG.
- `manifest.json` : métadonnées de l'application web.
- `robots.txt` et `sitemap.xml` : indications pour les moteurs de recherche.
- `.github/workflows/deploy.yml` : publication automatique via GitHub Actions.

## Publication sur GitHub Pages

1. Décompressez l'archive.
2. Placez le contenu du dossier à la racine du dépôt `college-le-pionnier`.
3. Dans GitHub, ouvrez **Settings → Pages**.
4. Dans **Build and deployment**, sélectionnez **GitHub Actions**.
5. Envoyez les fichiers sur la branche principale (`main`). Le workflow publiera le site.
6. Vérifiez l'onglet **Actions**, puis ouvrez l'adresse GitHub Pages du dépôt.

## Personnalisation

Remplacez `assets/logo.svg`, `assets/hero.svg` et `assets/school.svg` par les visuels officiels, en conservant les mêmes noms ou en adaptant les chemins dans `index.html` et `assets/css/style.css`.

Vérifiez les coordonnées, les textes institutionnels et les informations d'admission avant publication.

## Sécurité et limites

Ce dépôt ne contient volontairement aucun mot de passe, clé API, jeton, donnée d'élève ou fichier RH. Le site est une vitrine statique : il ne collecte pas de formulaires et ne constitue pas un système de gestion scolaire.

Consultez [SECURITY.md](SECURITY.md). GitHub Pages ne permet pas de configurer librement les en-têtes HTTP du serveur. La CSP déclarée dans le HTML apporte une défense côté navigateur, mais ne remplace pas les en-têtes HTTP servis par un hébergeur/proxy compatible.
