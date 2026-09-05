# DDM Wigs & More

Boutique en ligne de perruques en cheveux humains, à Montréal. **Remix** sur
**Cloudflare Pages**, en français (Québec).

Le dépôt contient 103 routes, 44 migrations et 45 tests. Le `README.md` fait
trois lignes — ce wiki est là pour le reste.

## Par où commencer

| Page | Quand la lire |
|---|---|
| **[[Développement local]]** | Avant tout. `npm run dev` **ne suffit pas** et la raison n'est pas évidente. |
| **[[Déploiement]]** | Les trois workflows GitHub Actions, et ce que chacun touche. |
| **[[Base de données]]** | D1, les 44 migrations, comment les appliquer sans casser la prod. |
| **[[Le Journal]]** | Le gestionnaire d'articles et son assistant de rédaction. |
| **[[Visuels]]** | Où vivent les images, comment on compose un visuel de héros. |
| **[[Administration]]** | Le modèle d'authentification de `/admin`. |

## La pile

| Couche | Choix |
|---|---|
| Framework | Remix 2.17 (`@remix-run/cloudflare-pages`) + Vite 6 + React 18.3 |
| Hébergement | Cloudflare Pages, projet `ddm-wigs` |
| Base | Cloudflare D1 (SQLite) — `ddm-wigs-db`, binding `DB` |
| Cache | Cloudflare KV — binding `CACHE` |
| Objets | Cloudflare R2 — binding `MEDIA` ⚠️ *déclaré mais inutilisé* |
| IA | Cloudflare Workers AI — binding `AI` |
| Styles | Tailwind CSS 3, jetons de style Material 3 |
| Paiement | Stripe |
| Anti-robot | Cloudflare Turnstile |

Les bindings sont dans [`wrangler.toml`](https://github.com/loevel/DDM/blob/main/wrangler.toml),
en deux environnements : production et `preview` (qui pointe vers une base
séparée, `ddm-wigs-db-staging`).

## Organisation des routes

`app/routes/` est à plat, à la convention Remix. Les grands blocs :

| Préfixe | Nombre | Rôle |
|---|---|---|
| `admin.*` | 46 | Back-office complet : produits, commandes, clientes, contenu, Journal |
| `api.*` | 25 | Points d'entrée `fetch` (panier, recherche, IA, webhooks) |
| `compte.*` | 13 | Espace cliente : commandes, fidélité, adresses |
| `boutique.*` | 3 | Grille, fiche produit, filtres |
| `blog.*` | 2 | Le Journal, public |
| le reste | 1 chacun | Pages éditoriales : `/notre-histoire`, `/guide-entretien`, `/livraison`, `/faq`, `/quiz`… |

## Conventions

- **Le français est la langue du produit et du code.** Commentaires, messages
  d'erreur, noms de variables métier : tout est en français. On vouvoie la
  cliente.
- **`*.server.ts` n'est jamais importé par un composant client.** Remix retire
  ces modules du bundle navigateur ; une constante partagée entre serveur et
  client doit vivre dans un fichier sans suffixe. C'est déjà arrivé de casser
  la compilation comme ça — voir [[Le Journal]].
- **La palette et les polices ne bougent pas.** Brun `#7d562d`, Libre Caslon
  Text et Manrope, définis dans `tailwind.config.ts`. Le caractère passe par
  l'échelle et la composition.

## Points ouverts connus

- **`CF_ACCOUNT_HASH` est vide** dans `wrangler.toml`. Tant qu'il l'est, aucun
  envoi d'image depuis `/admin` ne fonctionne, y compris les couvertures
  d'articles. La valeur se récupère dans Cloudflare → Images → *Account Hash*.
- **La base de préversion n'a pas les tables du Journal** : les préversions de
  PR affichent un blog vide.
- **`npm run typecheck` n'est pas dans la CI.** Seuls `npm test` et
  `npm run build` y tournent, et Vite transpile sans vérifier les types :
  une erreur de typage passe la CI. À lancer à la main avant de pousser.
- **Aucune migration n'est appliquée automatiquement au déploiement** — voir
  [[Base de données]].
- **Le binding R2 `MEDIA` est déclaré mais aucun code ne l'utilise.**
