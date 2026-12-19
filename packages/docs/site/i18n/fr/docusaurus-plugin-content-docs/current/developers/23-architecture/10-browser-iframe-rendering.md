---
title: Afficher les réponses PHP dans une iframe
description: Découvrez comment WordPress Playground affiche les réponses PHP dans une iframe pour que l’on puisse ouvrir un lien sans redémarrer l’environnement.
slug: /developers/architecture/browser-iframe-rendering
---

<!-- title: Rendering PHP responses in an iframe -->

<!-- # Iframe-based rendering -->

# Affichage dans une iframe

<!-- To avoid page reloads, all the `PHPRequestHandler` responses must be rendered in an iframe. Remember, the entire setup only lives as long as the main `index.html`. We want to avoid reloading the main app at all costs. -->

Pour éviter les rechargements de page, toutes les réponses du `PHPRequestHandler` doivent être affichées dans une iframe. Rappelez-vous que l’ensemble n’existe que tant que la page `index.html` principale reste ouverte. Nous voulons à tout prix éviter de recharger l’application principale.

<!-- In our app example above, `index.php` renders the following HTML: -->

Dans l’exemple d’application ci-dessus, `index.php` génère le HTML suivant :

```html
<a href="page.php">Go to page.php</a>
```

<!-- Imagine our `index.html` rendered it in a `<div>` instead of an `<iframe>`. As soon as you click on that link, the browser will try to navigate from `index.html` to `page.php`. However, `index.html` runs the entire PHP app, including the Worker Thread, the PHPRequestHandler, and the traffic control connecting them to the Service Worker. Navigating away from it would destroy the app. -->

Imaginez que notre `index.html` l’affiche dans une `<div>` au lieu d’une `<iframe>`. Dès que vous cliquez sur ce lien, le navigateur essaie de passer de `index.html` à `page.php`. Or, `index.html` exécute toute l’application PHP, y compris le Worker Thread, le PHPRequestHandler et le contrôle du trafic qui les relie au Service Worker. Quitter cette page détruirait l’application.

<!-- Now, consider an iframe with the same link in it: -->

Prenons maintenant une iframe contenant le même lien :

```html
<iframe srcdoc='<a href="page.php">Go to page.php</a>'></iframe>
```

<!-- This time, click the link in the browser to load `page.php` **inside the iframe**. The top-level `index.html`, where the PHP application runs, remains unaffected. That's why iframes are crucial for the `@php-wasm/web` setup. -->

Cette fois, un clic sur le lien dans le navigateur charge `page.php` **à l’intérieur de l’iframe**. La page `index.html` de premier niveau, où s’exécute l’application PHP, n’est pas affectée. C’est pourquoi les iframes sont essentielles au fonctionnement de `@php-wasm/web`.

<div class="callout callout-info">

<!-- **Crash reports** -->

**Rapports de plantage**

<!-- Playground doesn't collect crash reports automatically. Instead, it prompts users to submit a crash report when an instance fails to run in the browser. -->

Playground ne collecte pas automatiquement les rapports de plantage. Il propose plutôt aux utilisateurs d’en envoyer un lorsqu’une instance ne parvient pas à s’exécuter dans le navigateur.

<!-- The report includes a log, description, and a URL, and users can modify it before submitting it. -->

Le rapport contient un journal, une description et une URL, et les utilisateurs peuvent le modifier avant de l’envoyer.

<!-- The [Logger API](https://github.com/WordPress/wordpress-playground/blob/trunk/packages/playground/website/public/logger.php) handles it from there. This simple REST API validates the data and sends it to the **Making WordPress** [#playground-logs Slack channel](https://wordpress.slack.com/archives/C06Q5DCKZ3L). -->

La [Logger API](https://github.com/WordPress/wordpress-playground/blob/trunk/packages/playground/website/public/logger.php) prend ensuite le relais. Cette API REST simple valide les données et les envoie au [canal Slack #playground-logs](https://wordpress.slack.com/archives/C06Q5DCKZ3L) de **Making WordPress**.

</div>

<!-- ## Iframes caveats -->

## Limites des iframes {#iframes-caveats}

<!--
- `target="_top"` isn't handled yet, so clicking links with `target="_top"` will reload the page you’re working on.
- JavaScript popups originating in the `iframe` may not always display.
-->

- `target="_top"` n’est pas encore pris en charge : cliquer sur un lien avec `target="_top"` recharge donc la page sur laquelle vous travaillez.
- Les popups JavaScript provenant de l’`iframe` peuvent ne pas toujours s’afficher.
