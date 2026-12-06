# inser-releases

Les versions publiées d'**inser**, l'éditeur de code natif (Rust/GPUI), telles que l'app les
lit pour se mettre à jour. Ce dépôt ne contient pas de code : seulement les catalogues signés,
et les archives attachées aux releases GitHub.

## Contenu

| Canal | Catalogue sur `main` |
| --- | --- |
| Stable | `inser-catalog.json` |
| Dernière | `inser-catalog-latest.json` |

Chaque catalogue est une enveloppe `{"catalog": "<JSON en chaîne>", "signature": "<hex>"}` :
la signature Ed25519 porte sur les octets de la chaîne `catalog`, qui décrit
`{"schema": 1, "product": "inser", "releases": [...]}` ; chaque entrée donne la version, le
build (`<version>+<commit>`), la cible, la taille, le SHA-256 et l'adresse de l'archive, les
notes (sujets des commits depuis la version précédente) et la date de publication.

Les archives sont les assets des releases `vX.Y.Z` de ce dépôt, une par cible :
`inser-aarch64-apple-darwin.tar.gz` contient `inser.app/` (signature ad hoc).

Une version paraît d'abord dans Dernière, puis passe dans Stable une fois éprouvée. Les deux
fichiers sont écrits par `scripts-release.ts` du dépôt source (`makescape/inser-native`) ; ne
pas les modifier à la main : une signature invalide fait refuser le catalogue.
