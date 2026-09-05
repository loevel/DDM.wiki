# Administration

Le back-office est sous `/admin` — 46 routes, soit près de la moitié du dépôt.
Tout est dans [`app/lib/admin-session.server.ts`](https://github.com/loevel/DDM/blob/main/app/lib/admin-session.server.ts).

## Le modèle

| Élément | Valeur |
|---|---|
| Cookie | `ddm_admin`, `Path=/admin; HttpOnly; Secure; SameSite=Strict` |
| Contenu du cookie | un UUID de session, rien d'autre |
| Session | KV, clé `admin_session:<uuid>`, TTL **8 heures** |
| Mot de passe | PBKDF2-SHA256, **100 000 itérations**, sel de 16 octets, sortie 32 octets |
| Stockage | `admin_users.password_hash`, au format `sel_hex:hash_hex` |
| Rôles | `owner` et `staff` |

La comparaison est à temps constant (`timingSafeEqual`), et le hachage passe par
Web Crypto — disponible sur Workers, donc pas de dépendance native.

Le cookie ne contient **aucune donnée d'identité** : le KV est la source de
vérité. Une session dont la charge KV n'a pas d'`id` et d'`email` est refusée,
ce qui invalide d'office les anciennes sessions au format `"1"`.

## La règle à ne pas oublier

> **Chaque `action` admin doit appeler `requireAdmin`.**

Dans Remix, l'`action` de la route enfant s'exécute **avant** le `loader` du
layout parent. La protection posée dans `admin.tsx` ne couvre donc pas les
mutations : sans `requireAdmin` dans l'action elle-même, une requête POST
atteint la base sans authentification. C'est le point le plus facile à rater en
ajoutant une page admin.

```ts
export async function action({ request, context }: ActionFunctionArgs) {
  const admin = await requireAdmin(request, context);
  …
}
```

`requireAdmin` renvoie l'admin connecté ou lève une redirection vers
`/admin/connexion`.

## Limitation de connexion

5 tentatives échouées par IP (`CF-Connecting-IP`), puis blocage de 15 minutes.
Le compteur vit dans KV sous `admin_login_attempts:<ip>` et se remet à zéro à
la première connexion réussie. Couvert par
`app/lib/admin-session.server.test.ts`.

## Révoquer des sessions

Les identifiants de session sont indexés par utilisateur sous
`admin_user_sessions:<id>`, ce qui permet de **tout invalider d'un coup** :
changement de mot de passe, réinitialisation par un `owner`, désactivation d'un
compte. La liste peut contenir des identifiants déjà expirés — supprimer une
clé absente de KV est sans effet, donc sans risque.

## Créer un compte

Il n'y a pas de page d'inscription, c'est voulu. Pour le premier compte, ou en
local, générer le hachage et insérer la ligne :

```python
import hashlib, os
sel = os.urandom(16)
h = hashlib.pbkdf2_hmac('sha256', b'motdepasse', sel, 100_000, dklen=32)
print(f"{sel.hex()}:{h.hex()}")
```

```bash
npx wrangler d1 execute ddm-wigs-db --local --command \
  "INSERT INTO admin_users (email, name, role, password_hash, active)
   VALUES ('moi@exemple.ca', 'Moi', 'owner', '<sel:hash>', 1)"
```

Ensuite, un `owner` crée les autres comptes depuis `/admin`.

Voir [[Développement local]] pour se connecter en ligne de commande — le cookie
`Secure` rend la connexion pénible depuis un navigateur intégré.
