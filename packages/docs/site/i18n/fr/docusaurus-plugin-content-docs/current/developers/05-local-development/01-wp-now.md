---
title: wp-now
description: Passez de wp-now à WordPress Playground CLI avec des commandes start équivalentes pour les versions de PHP, les Blueprints et les réinitialisations.
slug: /developers/local-development/wp-now
orphan: true
---

<div class="callout callout-warning">

<!-- **Package deprecated** -->

**Paquet obsolète**

<!-- The NPM package @wp-now/wp-now is deprecated and won't receive updates in the future. To use a command-line tool in your developer workflow, use the NPM package `@wp-playground/cli`. -->

Le paquet NPM @wp-now/wp-now est obsolète et ne recevra plus de mises à jour. Pour utiliser un outil en ligne de commande dans votre flux de développement, utilisez le paquet NPM `@wp-playground/cli`.

</div>

<!-- # wp-now NPM package -->

# Paquet NPM wp-now

<!--
[`@wp-now/wp-now`](https://www.npmjs.com/package/@wp-now/wp-now) is deprecated.
Use [Playground CLI](/developers/local-development/wp-playground-cli) instead.
It uses the same WordPress Playground runtime and is maintained in the main
WordPress Playground repository.
-->

[`@wp-now/wp-now`](https://www.npmjs.com/package/@wp-now/wp-now) est obsolète.
Utilisez plutôt [Playground CLI](/developers/local-development/wp-playground-cli).
Il utilise le même environnement d’exécution WordPress Playground et est maintenu
dans le dépôt principal de WordPress Playground.

<!-- ## Migrate to Playground CLI -->

## Passer à Playground CLI {#migrate-to-playground-cli}

<!-- The familiar wp-now workflow maps to the Playground CLI `start` command: -->

Les commandes habituelles de wp-now ont leur équivalent avec la commande `start` de Playground CLI :

| wp-now                                                  | Playground CLI                                                     |
| ------------------------------------------------------- | ------------------------------------------------------------------ |
| `npx @wp-now/wp-now start`                              | `npx @wp-playground/cli@latest start`                              |
| `npx @wp-now/wp-now start --path=./plugin`              | `cd ./plugin && npx @wp-playground/cli@latest start`               |
| `npx @wp-now/wp-now start --wp=6.8 --php=8.3`           | `npx @wp-playground/cli@latest start --wp=6.8 --php=8.3`           |
| `npx @wp-now/wp-now start --blueprint=./blueprint.json` | `npx @wp-playground/cli@latest start --blueprint=./blueprint.json` |
| `npx @wp-now/wp-now start --skip-browser`               | `npx @wp-playground/cli@latest start --skip-browser`               |
| `npx @wp-now/wp-now start --reset`                      | `npx @wp-playground/cli@latest start --reset`                      |

<!--
`@wp-playground/cli start` automatically detects whether the selected directory
is a plugin, theme, `wp-content` directory, or WordPress installation. When it
manages the WordPress root directory, it persists the site in
`~/.wordpress-playground/sites/<path-hash>/`. If the selected directory is a full
WordPress installation, that directory becomes the persistent store instead.
-->

`@wp-playground/cli start` détecte automatiquement si le dossier sélectionné
est une extension, un thème, un dossier `wp-content` ou une installation de
WordPress. Lorsque la commande gère le dossier racine de WordPress, elle conserve
le site dans `~/.wordpress-playground/sites/<path-hash>/`. Si le dossier sélectionné
est une installation complète de WordPress, c’est ce dossier qui sert de stockage
persistant.

<!--
For manual mounts, automation, or CI workflows, use the lower-level
`@wp-playground/cli server` command. See the
[Playground CLI documentation](/developers/local-development/wp-playground-cli)
for details.
-->

Pour les montages manuels, l’automatisation ou les workflows de CI, utilisez la
commande de plus bas niveau `@wp-playground/cli server`. Consultez la
[documentation de Playground CLI](/developers/local-development/wp-playground-cli)
pour plus de détails.
