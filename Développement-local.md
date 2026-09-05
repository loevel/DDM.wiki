# Développement local

## `npm run dev` ne suffit pas

La configuration Vite n'a pas `cloudflareDevProxy`. Sans lui,
`context.cloudflare.env.DB` est absent, le *loader* racine lève, et **toutes**
les pages renvoient une erreur. Ce n'est pas un bug à corriger dans l'urgence,
c'est une contrainte à connaître.

Pour un aperçu réel, il faut construire puis servir avec Wrangler :

```bash
npm run build && node scripts/build-worker.mjs && npx wrangler pages dev ./build/client --port 8788
```

`scripts/build-worker.mjs` empaquette `server.ts` avec esbuild vers
`build/client/_worker.js`. Sans cette étape, Pages sert les fichiers statiques
mais aucune route serveur.

## Trois pièges qui coûtent du temps

### 1. La base locale est vide au départ

Sans la table `site_settings`, le *loader* racine lève et tout le site renvoie
500. Il faut appliquer le schéma puis toutes les migrations, dans l'ordre :

```bash
npx wrangler d1 execute ddm-wigs-db --local --file=./migrations/schema.sql
for f in migrations/[0-9]*.sql; do npx wrangler d1 execute ddm-wigs-db --local --file="$f"; done
```

Voir [[Base de données]] pour le détail.

### 2. `_routes.json` décide de ce qui passe par le worker

Le fichier généré dans `build/client` :

```json
{ "version": 1, "include": ["/*"], "exclude": ["/assets/*", "/images/*", "/.well-known/*"] }
```

Tout va au worker **sauf** ces trois préfixes. Conséquence pratique : un fichier
de test posé ailleurs (`/seed/…`) renvoie 404. Il faut le placer sous
`build/client/images/`.

C'est aussi ce qui rend `public/images/` gratuit à servir — voir [[Visuels]].

### 3. `vite build` vide `build/client`

Tout fichier ajouté à la main dans `build/client` doit être régénéré après
chaque build. Et `wrangler pages dev` **ne relit pas le fichier SQLite à
chaud** : après une écriture D1 faite depuis la CLI, il faut redémarrer le
serveur pour la voir.

## Voir les pages `/admin`

Il n'existe aucun compte en local. Il faut insérer une ligne `admin_users` avec
un hachage au format attendu par `app/lib/admin-session.server.ts` — PBKDF2-SHA256,
100 000 itérations, 32 octets, écrit `sel_hex:hash_hex` :

```python
import hashlib, os
sel = os.urandom(16)
h = hashlib.pbkdf2_hmac('sha256', b'motdepasse', sel, 100_000, dklen=32)
print(f"{sel.hex()}:{h.hex()}")
```

Le cookie de session est `HttpOnly; Secure`, ce qui rend la connexion depuis un
navigateur intégré pénible. Plus rapide :

```bash
curl -i -X POST http://localhost:8788/admin/connexion -d "email=…&password=…"
```

puis rejouer les requêtes avec `-b "ddm_admin=<uuid>"`. Voir [[Administration]].

## Vérifier son travail

```bash
npm run typecheck   # tsc --noEmit
npm test            # vitest — 45 tests, 5 fichiers
npm run build
```

Les tests couvrent le rendu Markdown, les sessions admin, la fidélité, les
taxes et la limitation de débit. Ils tournent en environnement Node pur, sans
D1 : c'est pour ça qu'ils sont rapides (~200 ms) et qu'ils ne couvrent aucune
route.

## Nettoyer après soi

`wrangler pages dev` laisse un processus `workerd` derrière lui, qui garde le
port 8788 occupé et continue de servir **l'ancien build**. Un blog qui renvoie
404 après l'avoir codé, c'est presque toujours ça :

```bash
pkill -f "wrangler pages dev"; pkill -f workerd
```
