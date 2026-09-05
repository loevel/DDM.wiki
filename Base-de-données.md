# Base de données

Cloudflare D1 (SQLite au bord du réseau), binding `DB`.

| Environnement | Base | Où c'est déclaré |
|---|---|---|
| Production | `ddm-wigs-db` | `wrangler.toml`, section principale |
| Préversion | `ddm-wigs-db-staging` | `wrangler.toml`, `[env.preview]` |
| Local | fichier SQLite sous `.wrangler/state/` | créé par `--local` |

Le worker mailer pointe vers **la base de production**, y compris quand on le
déploie depuis une branche.

## Les migrations ne sont pas automatiques

Il n'existe **aucune** étape de migration dans les workflows. `migrations/`
contient 44 fichiers numérotés plus `schema.sql`, mais rien ne les applique :
il faut le faire à la main, avant de fusionner la PR qui a besoin des nouvelles
tables.

```bash
# une migration précise, en production
npx wrangler d1 execute ddm-wigs-db --remote --file=./migrations/44_blog.sql
```

Sans `--remote`, wrangler écrit dans la base **locale** — l'erreur classique,
et elle est silencieuse : la commande réussit, la production ne change pas.

### Ordre d'application sur une base neuve

`schema.sql` d'abord, puis les fichiers numérotés dans l'ordre :

```bash
npx wrangler d1 execute ddm-wigs-db --local --file=./migrations/schema.sql
for f in migrations/[0-9]*.sql; do
  npx wrangler d1 execute ddm-wigs-db --local --file="$f"
done
```

Les migrations sont écrites en `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE`, donc
rejouables — sauf les `ALTER TABLE … ADD COLUMN`, qui échouent si la colonne
existe déjà. Une erreur « duplicate column name » sur une migration ancienne
n'est pas grave, elle est déjà passée.

## Ce que les 44 migrations racontent

Elles se lisent comme l'histoire du projet. Les grands blocs :

| Fichiers | Sujet |
|---|---|
| `02`–`07`, `13`, `16`–`18`, `27` | Catalogue : clientes, promotions, attributs, avis, médias, questions, variantes |
| `08`, `35` | Suppressions assumées : location de perruques retirée, nettoyage du catalogue |
| `09`–`10`, `21`, `26` | Bandeau d'annonces (couleur, hauteur, lien calendrier) |
| `19`, `39` | Cartes-cadeaux, puis version en ligne |
| `20`, `22`, `33` | Commandes : Stripe, suivi de colis, taxes |
| `23` | `site_settings` — **la table sans laquelle le site entier renvoie 500** |
| `24`, `42`, `43` | Parrainage, ambassadrices, fidélité |
| `31`, `38`, `40` | Relances : paniers abandonnés, demandes d'avis, rachat |
| `32` | `admin_users` — voir [[Administration]] |
| `34`, `41` | Infolettre conforme à la LCAP (consentement horodaté, source) |
| `44` | Le Journal — voir [[Le Journal]] |

## Requêtes ponctuelles

```bash
# lecture seule, production
npx wrangler d1 execute ddm-wigs-db --remote \
  --command "SELECT slug, status FROM blog_posts ORDER BY id DESC LIMIT 5"
```

Le dépôt ne configure aucune sauvegarde : le seul filet est le *Time Travel* de
D1, activé par défaut côté Cloudflare (retour à un point dans le temps sur les
30 derniers jours). C'est utile mais ce n'est pas un export. Avant tout `UPDATE`
ou `DELETE` en production, prendre une copie :

```bash
npx wrangler d1 export ddm-wigs-db --remote --output=sauvegarde.sql
```

## Deux pièges

**La base de préversion est en retard.** `ddm-wigs-db-staging` n'a pas reçu les
migrations récentes — les préversions de PR affichent un Journal vide et
peuvent lever sur des colonnes absentes. Ce n'est pas la PR qui casse, c'est la
base. Appliquer la migration à la base de staging avant de conclure.

**Wrangler ne relit pas SQLite à chaud.** En local, après une écriture par la
CLI, il faut redémarrer `wrangler pages dev` pour la voir. Voir
[[Développement local]].
