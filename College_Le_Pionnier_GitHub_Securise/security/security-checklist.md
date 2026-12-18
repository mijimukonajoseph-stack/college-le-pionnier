# Checklist de sécurité avant publication

- [ ] Le dépôt ne contient aucun mot de passe, jeton, clé privée ou fichier `.env`.
- [ ] Aucun renseignement personnel d'élève ou de membre du personnel n'est publié.
- [ ] Les coordonnées et contenus institutionnels ont été validés.
- [ ] Tous les liens et ressources fonctionnent en HTTPS.
- [ ] Les images remplacées proviennent de sources autorisées.
- [ ] Les paramètres GitHub Pages utilisent GitHub Actions.
- [ ] L'authentification à deux facteurs est activée sur le compte GitHub administrateur.
- [ ] Les permissions du dépôt sont limitées aux personnes qui doivent réellement modifier le site.
- [ ] Les alertes de sécurité GitHub sont examinées régulièrement.

## Limite technique importante

GitHub Pages ne permet pas de définir directement des en-têtes HTTP arbitraires comme `Strict-Transport-Security`, `X-Frame-Options` ou `Permissions-Policy`. La balise CSP dans `index.html` est appliquée par le navigateur, mais certaines directives (notamment `frame-ancestors`) ne sont pas prises en charge via une CSP en balise meta. Pour des en-têtes HTTP complets, il faudra un hébergeur ou proxy compatible.
