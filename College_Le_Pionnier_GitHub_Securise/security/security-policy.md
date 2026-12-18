# Mesures de sécurité du site

Le site est actuellement statique et ne traite aucune donnée envoyée par les visiteurs.

- CSP restrictive : seules les ressources locales sont autorisées par défaut.
- `object-src 'none'` : bloque les plugins embarqués.
- `base-uri 'self'` et `form-action 'self'` : limitent les abus liés aux URL de base et aux formulaires.
- `upgrade-insecure-requests` : demande au navigateur de mettre à niveau les ressources HTTP.
- Pas de JavaScript tiers, de CDN, de formulaire ou de stockage de données personnelles.
- Les scripts sont séparés et chargés avec `defer`.
- Les liens téléphoniques utilisent le protocole `tel:`.

Les en-têtes HTTP côté serveur doivent être configurés chez un hébergeur qui les prend en charge. GitHub Pages ne fournit pas un mécanisme de configuration de tous ces en-têtes.
