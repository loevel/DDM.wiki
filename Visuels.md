# Visuels

## Où vivent les images

Tout est dans `public/images/`, servi directement par le CDN Cloudflare et
**jamais par le worker** — `build/client/_routes.json` exclut `/images/*`. Une
image ne coûte donc aucune invocation.

| Dossier | Contenu |
|---|---|
| `site/` | Diapositives du carrousel d'accueil, `og:image` |
| `textures/` | Tuiles « Choisir par texture » |
| `produits/` | Visuels des produits de démonstration |
| `histoire/`, `guide/`, `livraison/`, `contact/`, `accessoires/` | Pages éditoriales |

Environ 1,9 Mo au total, en WebP. La provenance de chaque photo sourcée est
dans [`public/images/CREDITS.md`](https://github.com/loevel/DDM/blob/main/public/images/CREDITS.md) —
à tenir à jour, c'est la seule trace des licences.

## Trois chemins d'image coexistent

`app/lib/images.ts` expose `cfImage(imageKey, variante)` :

1. URL `imagedelivery.net` → la variante est réécrite (`public`, `card`,
   `thumbnail`, `zoom`)
2. URL externe commençant par `http` → renvoyée telle quelle
3. tout le reste → **`null`**

Les composants écrivent donc systématiquement `cfImage(clé, "card") ?? clé`.
C'est ce `??` qui fait fonctionner les chemins locaux : `cfImage` les rejette,
et la valeur brute passe. Un chemin `/images/…` en base est parfaitement
valide.

`CF_ACCOUNT_HASH` étant vide dans `wrangler.toml`, aucune image n'est
aujourd'hui servie par Cloudflare Images — tout passe par le cas 3.

## La règle de fond

Les visuels d'origine du carrousel et des tuiles étaient **générés par IA**, et
aucun ne montrait une femme portant une perruque. Pour une boutique
montréalaise dont la clientèle est majoritairement noire, c'est un problème de
crédibilité, pas d'esthétique.

Ils ont tous été remplacés par de vraies photographies sous licence Pexels
(usage commercial autorisé). **La règle qui en découle : une photo réelle, une
personne réelle, une perruque visible.** Une image qui ne montre pas ce que la
cliente va recevoir n'a pas sa place sur une tuile de vente.

> Il reste une exception connue : `site/cheveux-ondules-blond.webp`, la carte
> « Nouveautés » de l'accueil. Bloc de 540 px, à remplacer à l'occasion.

## Composer une diapositive de héros

Le carrousel superpose un dégradé et un bloc de texte qui s'arrête à **54 % de
la largeur** sur un écran de 1920. Le sujet doit donc être **à droite**, autour
de 74 % de la largeur.

L'arithmétique est plus contraignante qu'elle n'en a l'air. À ratio de sortie
et hauteur fixés, la largeur finale est imposée : la position relative du sujet
ne dépend plus que de **sa distance au bord droit**. Rogner à droite est le
seul levier ; on complète ensuite le ratio en ajoutant de la marge à gauche.

Corollaire pratique : **une source déjà cadrée serré est inutilisable.** Il faut
des photos en format paysage, avec de l'air autour du sujet.

Pour prolonger un fond, on étire la colonne de 24 px du bord puis on applique un
flou gaussien — jamais un aplat. Les fonds de studio ont un dégradé vertical
contre lequel un aplat ferait une bande visible.

Formats retenus, après comparaison à taille réelle : **2048 px de large, WebP
q84** pour les héros (2560 q86 ne se voit pas et pèse 295 Ko ; 1920 q80 écrase
les mèches fines), **720 × 960 q82** pour les tuiles, **900 × 1200 q82** pour
les produits.

## `focus` est obligatoire

Chaque diapositive porte un champ `focus` reporté en `object-position` :

```tsx
{ img: "/images/site/boucle-volume.webp", focus: "74% center", … }
```

Sans lui, `object-cover` centre l'image et le visage sort du champ **sur
mobile**, où la fenêtre visible ne fait plus qu'un quart de la largeur. Sur
grand écran, l'absence de `focus` ne se voit pas — c'est ce qui rend l'oubli
facile.

Le code lit `s.focus` sans repli. C'est délibéré : une diapositive ajoutée sans
`focus` **échoue au typecheck** au lieu de se recentrer en silence.

À noter : si le ratio de l'image est inférieur ou égal à celui du conteneur, il
n'y a aucun débordement horizontal, et `object-position` en X n'a alors aucun
effet sur grand écran.
