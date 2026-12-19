---
title: Portées d’URL entre les onglets du navigateur
description: Découvrez comment WordPress Playground utilise des portées d’URL pour envoyer les requêtes HTTP à la bonne instance PHP quand plusieurs onglets sont ouverts.
---

<!-- title: URL scopes across browser tabs -->

<!-- # Scopes -->

# Portées (scopes)

<!-- Scopes keep your app working when you open it in two different browser tabs. -->

Les portées permettent à votre application de continuer à fonctionner lorsque vous l’ouvrez dans deux onglets différents du navigateur.

<!-- The Service Worker passes the intercepted HTTP requests to the PHPRequestHandler for rendering. Technically, it sends a message through a [`BroadcastChannel`](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel) which then gets delivered to every browser tab where the application is open. This is undesirable, slow, and leads to unexpected behaviors. -->

Le Service Worker transmet les requêtes HTTP interceptées au PHPRequestHandler, qui génère la réponse. Techniquement, il envoie un message via un [`BroadcastChannel`](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel), qui est ensuite distribué à tous les onglets du navigateur où l’application est ouverte. Ce n’est pas souhaitable : c’est lent et cela entraîne des comportements inattendus.

<!-- Unfortunately, the Service Worker cannot directly communicate with the relevant Worker Thread. See [PR #31](https://github.com/WordPress/wordpress-playground/pull/31) and [issue #9](https://github.com/WordPress/wordpress-playground/issues/9) for more details. -->

Malheureusement, le Service Worker ne peut pas communiquer directement avec le Worker Thread concerné. Consultez la [PR #31](https://github.com/WordPress/wordpress-playground/pull/31) et l’[issue #9](https://github.com/WordPress/wordpress-playground/issues/9) pour plus de détails.

<!-- Scopes enable each browser tab to: -->

Les portées permettent à chaque onglet du navigateur de :

<!--
-   Brand the outgoing HTTP requests with a unique tab id
-   Ignore any `BroadcastChannel` messages with a different id
-->

-   Marquer les requêtes HTTP sortantes avec un identifiant d’onglet unique
-   Ignorer tous les messages `BroadcastChannel` portant un autre identifiant

<!-- Technically, a scope is a string included in the `PHPRequestHandler.absoluteUrl`. For example: -->

Techniquement, une portée est une chaîne de caractères incluse dans `PHPRequestHandler.absoluteUrl`. Par exemple :

<!--
-   In an **unscoped app**, `/wp-login.php` would be available at `http://localhost:8778/wp-login.php`
-   In a **scoped app**, `/wp-login.php` would be available at `http://localhost:8778/scope:96253/wp-login.php`
-->

-   Dans une **application sans portée**, `/wp-login.php` serait disponible à l’adresse `http://localhost:8778/wp-login.php`
-   Dans une **application avec portée**, `/wp-login.php` serait disponible à l’adresse `http://localhost:8778/scope:96253/wp-login.php`

<!-- The service worker is aware of this concept and will attach the `/scope:` found in the request URL to the related `BroadcastChannel` communication. -->

Le Service Worker connaît ce concept et joint le `/scope:` trouvé dans l’URL de la requête à la communication `BroadcastChannel` correspondante.

<!-- A worker thread initiated with a scoped `absoluteUrl` is said to be **scoped**: -->

Un Worker Thread initialisé avec une `absoluteUrl` contenant une portée est dit **scoped** (avec portée) :

```js
import { setURLScope } from '@php-wasm/scopes';
import {
	exposeAPI,
	PHP,
	PHPRequestHandler,
	PHPWorker,
} from '@php-wasm/universal';
import { loadWebRuntime } from '@php-wasm/web';

// Don't use the absoluteUrl directly:
const absoluteUrl = 'http://localhost:8778';

// Instead, set the scope first:
const scope = Math.random().toFixed(16);
const scopedUrl = setURLScope(absoluteUrl, scope).toString();

const requestHandler = new PHPRequestHandler({
	phpFactory: async () => new PHP(await loadWebRuntime('8.4')),
	documentRoot: '/',
	absoluteUrl: scopedUrl,
	// Keep every request on the primary PHP instance and its filesystem:
	maxPhpInstances: 1,
});
const endpoint = new PHPWorker(requestHandler);

// Expose the API to app.ts before announcing the worker:
const [setApiReady, setAPIError] = exposeAPI(endpoint);
self.postMessage('worker-script-started');

// Report the API as ready once PHP has loaded:
requestHandler
	.getPrimaryPhp()
	.then((php) => endpoint.setPrimaryPHP(php))
	.then(setApiReady, setAPIError);
```
