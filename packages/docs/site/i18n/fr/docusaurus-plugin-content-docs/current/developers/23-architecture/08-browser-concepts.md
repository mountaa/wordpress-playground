---
title: Exécuter PHP dans le navigateur avec des web workers
description: Suivez une requête WordPress à travers une iframe, un Service Worker et un worker PHP pour voir comment Playground exécute PHP localement.
slug: /developers/architecture/browser-concepts
---

<!-- title: Running PHP in the browser with web workers -->

<!-- # Running PHP apps in the browser with ServiceWorkers and Worker Threads -->

# Exécuter des applications PHP dans le navigateur avec des Service Workers et des Worker Threads

<!-- On a high level, WordPress Playground works in web browsers as follows: -->

Dans les grandes lignes, WordPress Playground fonctionne ainsi dans les navigateurs web :

<!--
- The `index.html` file on playground.wordpress.net loads the `remote.html` file via an `<iframe src="/remote.html">`.
- `remote.html` starts a Worker Thread and a ServiceWorker and sends back the download progress information.
- The Worker Thread starts PHP and populates the filesystem with a WordPress patched to run on SQLite.
- The ServiceWorker starts intercepting all HTTP requests and forwarding them to the Worker Thread.
- `remote.html` creates an `<iframe src="/index.php">`, and the Service Worker forwards the `index.php` request to the Worker Thread where the WordPress homepage is rendered.
-->

- Le fichier `index.html` de playground.wordpress.net charge le fichier `remote.html` via une `<iframe src="/remote.html">`.
- `remote.html` démarre un Worker Thread et un Service Worker, et renvoie les informations sur la progression du téléchargement.
- Le Worker Thread démarre PHP et remplit le système de fichiers avec un WordPress modifié pour fonctionner avec SQLite.
- Le Service Worker commence à intercepter toutes les requêtes HTTP et à les transmettre au Worker Thread.
- `remote.html` crée une `<iframe src="/index.php">`, et le Service Worker transmet la requête `index.php` au Worker Thread, où la page d’accueil de WordPress est générée.

<!-- Visually, it looks like this: -->

Voici ce que cela donne visuellement :

<!-- ![Architecture overview](https://raw.githubusercontent.com/WordPress/wordpress-playground/refs/heads/trunk/packages/docs/site/static/img/architecture-overview.webp) -->

![Vue d’ensemble de l’architecture](https://raw.githubusercontent.com/WordPress/wordpress-playground/refs/heads/trunk/packages/docs/site/static/img/architecture-overview.webp)

<!-- ## High-level ideas -->

## Les grandes idées {#high-level-ideas}

<!-- The [`@php-wasm/web`](https://github.com/WordPress/wordpress-playground/blob/trunk/packages/php-wasm/web/) is built on top of the following ideas: -->

[`@php-wasm/web`](https://github.com/WordPress/wordpress-playground/blob/trunk/packages/php-wasm/web/) repose sur les idées suivantes :

<!--
- [**Browser tab orchestrates everything**](/developers/architecture/browser-tab-orchestrates-execution) – The browser tab is the main program. Closing or reloading it means destroying the entire execution environment.
- [**Iframe-based rendering**](/developers/architecture/browser-iframe-rendering) – Every response produced by the PHP server must be rendered in an iframe to avoid reloading the browser tab when the user clicks on a link.
- [**PHP Worker Thread**](/developers/architecture/browser-php-worker-threads) – The PHP server is slow and must run in a web worker, otherwise handling requests freezes the website UI.
- [**Service Worker routing**](/developers/architecture/browser-service-workers) – All HTTP requests originating in that iframe must be intercepted by a Service worker and passed on to the PHP worker thread for rendering.
-->

- [**L’onglet du navigateur orchestre tout**](/developers/architecture/browser-tab-orchestrates-execution) – L’onglet du navigateur est le programme principal. Le fermer ou le recharger détruit tout l’environnement d’exécution.
- [**Affichage dans une iframe**](/developers/architecture/browser-iframe-rendering) – Chaque réponse produite par le serveur PHP doit être affichée dans une iframe pour éviter de recharger l’onglet du navigateur lorsque l’utilisateur clique sur un lien.
- [**Worker Thread PHP**](/developers/architecture/browser-php-worker-threads) – Le serveur PHP est lent et doit s’exécuter dans un web worker, sinon le traitement des requêtes fige l’interface du site.
- [**Routage par le Service Worker**](/developers/architecture/browser-service-workers) – Toutes les requêtes HTTP provenant de cette iframe doivent être interceptées par un Service Worker et transmises au Worker Thread PHP, qui génère la réponse.
