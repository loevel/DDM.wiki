# Déploiement

Trois workflows GitHub Actions, aucun déclenchement manuel. Le déploiement se
fait **en fusionnant vers `main`**, pas en lançant une commande.

| Workflow | Déclencheur | Ce qu'il fait |
|---|---|---|
| **CI** | PR vers `main` ou `develop`, push sur `develop` | `npm test` puis `npm run build` |
| **Deploy → Preview** | PR vers `main` | Déploie sur la branche Pages `pr-<numéro>` et commente l'URL sur la PR |
| **Deploy → Production** | push sur `main` | Déploie `ddm-wigs` **et** le worker `ddm-wigs-mailer` |

Node 22 partout, cache npm, `npm ci`. Production et préversion tournent en
`concurrency` : la production ne s'annule pas elle-même
(`cancel-in-progress: false`), une préversion si (le dernier commit gagne).

## Ce que la CI ne vérifie pas

`npm run typecheck` **n'est pas dans la CI**. Seuls `npm test` et `npm run build`
tournent. Vite transpile sans vérifier les types : une erreur de typage passe
donc la CI et arrive en production. À lancer à la main avant de pousser :

```bash
npm run typecheck && npm test
```

## L'étape que Remix ne fait pas

`npm run build` produit `build/client` et `build/server`, mais Pages a besoin
d'un `_worker.js` à la racine du dossier servi. C'est le rôle de :

```bash
node scripts/build-worker.mjs
```

qui empaquette `server.ts` avec esbuild vers `build/client/_worker.js`. Les deux
workflows de déploiement ont cette étape juste après le build ; `npm run deploy`
l'enchaîne aussi. **Oublier cette étape déploie un site statique sans serveur.**

## Le worker mailer

`mailer/` est un second worker, déployé automatiquement à chaque mise en
production. Il ne contient aucune logique métier : un cron `*/15 * * * *` qui
appelle trois points d'entrée du site principal, avec un en-tête
`x-cron-secret` :

- `/api/send-cart-reminders` — paniers abandonnés
- `/api/send-review-requests` — demandes d'avis
- `/api/send-rebuy-reminders` — relances de rachat

Il expose aussi `/health`. Deux secrets à poser une fois par
`wrangler secret put` : `RESEND_API_KEY` côté mailer, et `CRON_SECRET` des deux
côtés — il doit être **identique**, sinon les routes rejettent l'appel en
silence et aucun courriel ne part.

## Secrets et variables

| Où | Nom | Rôle |
|---|---|---|
| GitHub → Secrets | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` | Les deux workflows de déploiement |
| Cloudflare Pages | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `RESEND_API_KEY`, `TURNSTILE_SECRET_KEY`, `CRON_SECRET` | Runtime du site |
| Worker mailer | `RESEND_API_KEY`, `CRON_SECRET` | `wrangler secret put … --name ddm-wigs-mailer` |

Les secrets ne sont **jamais** dans `wrangler.toml`. Ce qui s'y trouve, ce sont
les bindings et les identifiants de ressources — voir [[Base de données]].

## Déployer à la main

Possible, mais à éviter : ça court-circuite la CI et désynchronise `main` de ce
qui tourne.

```bash
npm run deploy
```

## Vérifier une mise en production

```bash
gh run list --workflow="Deploy → Production" --limit 3
curl -sI https://ddmwigs.com | head -1
```

Un déploiement Pages est instantané côté CDN mais les images sont mises en
cache : après un renommage de fichier, vérifier le nouveau chemin, pas la page.
