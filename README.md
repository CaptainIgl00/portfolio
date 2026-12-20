# Portfolio Vue.js - champagnedevops.fr

Portfolio Nuxt prérendu en statique, hébergé sur GitHub Pages.

## 🚀 Déploiement

```bash
git push origin main  # GitHub Actions → build Nuxt → GitHub Pages
```

Rollback : `git revert` du commit fautif, ou relancer le workflow sur un commit antérieur.

## 🛠️ Développement

```bash
npm install           # Installer dépendances
npm run dev           # Serveur local
npm run build         # Build + prerender dans .output/public
```

## 📋 Infrastructure

- **Hébergement** : GitHub Pages (workflow `.github/workflows/deploy.yml`)
- **Domaine** : champagnedevops.fr, DNS chez OVH (A/AAAA de l'apex vers GitHub Pages, `www` en CNAME vers `captainigl00.github.io`)
- **TLS** : certificat Let's Encrypt géré par GitHub Pages, HTTPS forcé
- **En-têtes** : Pages n'accepte pas d'en-têtes HTTP custom ; la CSP est posée en `<meta>` dans `nuxt.config.ts`
- **404** : `public/404.html`, servie par Pages pour toute route inconnue

`Caddyfile` / `reload-caddy.sh` : config de l'ancien VPS (151.80.60.62), à supprimer une fois le VPS résilié.

**Site live :** https://champagnedevops.fr
