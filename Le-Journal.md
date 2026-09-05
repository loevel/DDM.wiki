# Le Journal

Le blog éditorial de la boutique. Côté public : `/blog` et `/blog/<slug>`. Côté
gestion : `/admin/blog`, plus un assistant de rédaction adossé à Workers AI.

## Le modèle

Migration [`44_blog.sql`](https://github.com/loevel/DDM/blob/main/migrations/44_blog.sql),
trois tables :

- **`blog_posts`** — l'article. `status` vaut `draft`, `scheduled` ou
  `published` ; `published_at` peut être dans le futur.
- **`blog_post_products`** — les perruques mentionnées dans un article, avec un
  ordre d'affichage.
- **`blog_ideas`** — la banque d'idées et le calendrier éditorial.
  `source` distingue `manuelle` de `ia`.

La liste publique filtre toujours sur `status = 'published' AND published_at <= now`,
d'où l'index composite `(status, published_at DESC)`. Un article `scheduled`
paraît tout seul quand l'heure arrive : il n'y a pas de tâche planifiée, c'est
la requête qui le rend visible.

## Markdown, jamais de HTML

`blog_posts.body` contient du **Markdown**, pas du HTML. Le rendu passe par
[`app/lib/markdown.ts`](https://github.com/loevel/DDM/blob/main/app/lib/markdown.ts),
partagé par l'aperçu de l'éditeur et la page publique — un seul rendu, donc
l'aperçu ne ment pas.

Le principe de ce fichier mérite d'être compris avant d'y toucher :
**on échappe d'abord, on balise ensuite.** Le texte de l'autrice est passé à
`escapeHtml` avant toute transformation ; les seules balises qui atteignent le
HTML final sont celles que la fonction ajoute elle-même. C'est ce qui rend le
`dangerouslySetInnerHTML` en aval acceptable — le dépôt n'embarque ni
bibliothèque Markdown ni assainisseur.

Les URL passent par `safeUrl`, qui n'autorise que `http(s):`, les chemins
internes, les ancres et `mailto:`. `javascript:` et `data:` sont refusés — un
lien Markdown est la seule voie par laquelle une URL saisie atteint un `href`.

Le sous-ensemble reconnu est volontairement réduit à ce que la barre d'outils
sait produire : titres, gras, italique, liens, images, listes, citations,
filets, code en ligne. **Ajouter une syntaxe demande d'ajouter un test** —
`app/lib/markdown.test.ts` est là pour ça.

## L'assistant de rédaction

Un seul point d'entrée, [`api.blog-ai.tsx`](https://github.com/loevel/DDM/blob/main/app/routes/api.blog-ai.tsx),
qui dispatche sur un champ `intent` :

| `intent` | Effet |
|---|---|
| `draft` | Premier jet à partir d'un titre et d'un angle |
| `rewrite` | Réécriture d'un passage sélectionné |
| `seo` | Titre et méta-description |
| `ideas` | Suggestions pour la banque d'idées (`source = 'ia'`) |
| `alt` | Texte alternatif d'une image (modèle de vision) |
| `link_products` | Propose des produits du catalogue à rattacher |

Deux modèles Workers AI : `@cf/meta/llama-3.3-70b-instruct-fp8-fast` pour le
texte, `@cf/meta/llama-3.2-11b-vision-instruct` pour `alt`. Aucun n'écrit en
base directement — la sortie revient dans l'éditeur, l'autrice valide.

## Le piège qui a déjà cassé la compilation

Une constante partagée entre l'éditeur (client) et le rendu (serveur) ne doit
**pas** vivre dans un fichier `*.server.ts`. Remix retire ces modules du bundle
navigateur : l'import compile en local et casse au build. Une valeur partagée va
dans un fichier sans suffixe.

## Couvertures d'article

`cover_image_key` attend une URL `imagedelivery.net` ou une URL externe.
`CF_ACCOUNT_HASH` étant vide dans `wrangler.toml`, **l'envoi d'image depuis
`/admin` ne fonctionne pas** : en attendant, on renseigne un chemin local sous
`public/images/`. Voir [[Visuels]].
