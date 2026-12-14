# BookStore — site de téléchargement

Site statique (GitHub Pages) : https://time-store-2.github.io/bookstore/

- `index.html`, `styles.css`, `bookstore.css`, `main.js` : la page.
- `version.json` : dernière version de l'APK. Le lien `releases/latest/download/bookstore.apk` pointe toujours sur la dernière release.
- Visites : Cloudflare Web Analytics. Téléchargements : `tools/stats.sh`.

## Publier une nouvelle version
1. Monter `version` dans `secure_pdf/pubspec.yaml`, compiler l'APK signé.
2. `gh release create vX.Y.Z bookstore.apk --repo time-store-2/bookstore`
3. Mettre à jour `version.json` et pousser.
