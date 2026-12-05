# Nexora IT — site vitrine

Site de **Nexora IT**, organisme de formation en systèmes, réseaux et cybersécurité fondé par Terence Riss (Lunel, Occitanie — présentiel et distanciel).

En ligne : https://nexora-it-formation.pages.dev/

## Technique

- HTML et CSS statiques, sans framework ni JavaScript
- Hébergement : Cloudflare Pages (HTTPS)
- En-têtes de sécurité HTTP définis dans `_headers`
- Aucun cookie, aucun traceur, aucun formulaire : contact par e-mail uniquement (conformité RGPD)
- `security.txt` (RFC 9116) dans `.well-known/`
- SEO : données structurées schema.org, Open Graph, `sitemap.xml`, `robots.txt`

## Structure

```
index.html              Page d'accueil
mentions-legales.html   Mentions légales
confidentialite.html    Politique de confidentialité
404.html                Page d'erreur
css/style.css           Feuille de style
assets/                 Logo, favicons, images
_headers                En-têtes HTTP (Cloudflare Pages)
.well-known/security.txt
```

## Contact

contact.nexorait@gmail.com · [LinkedIn](https://www.linkedin.com/in/terence-riss/)
