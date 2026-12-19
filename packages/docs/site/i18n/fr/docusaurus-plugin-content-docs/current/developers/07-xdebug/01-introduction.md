---
title: Déboguer avec Xdebug dans WordPress Playground
slug: /developers/xdebug/introduction
description: Déboguez du code PHP exécuté en WebAssembly dans WordPress Playground avec Xdebug, les DevTools de Chrome et l’intégration aux IDE.
---

<!-- title: Debugging with Xdebug in WordPress Playground -->

<!-- # Debugging with Xdebug in WordPress Playground -->

# Déboguer avec Xdebug dans WordPress Playground

<!-- Xdebug is a debugging extension for PHP that lets you set breakpoints, inspect variables, and step through your code. WordPress Playground includes Xdebug in the WebAssembly-compiled PHP that Playground CLI runs, so you can debug WordPress code with Chrome DevTools or your IDE. -->

Xdebug est une extension de débogage pour PHP qui vous permet de placer des points d’arrêt, d’inspecter des variables et d’exécuter votre code pas à pas. WordPress Playground inclut Xdebug dans la version de PHP compilée en WebAssembly qu’exécute Playground CLI. Vous pouvez donc déboguer du code WordPress avec les DevTools de Chrome ou votre IDE.

<!-- ## Why Xdebug matters for PHP WASM -->

## Pourquoi Xdebug est important pour PHP WASM {#why-xdebug-matters-for-php-wasm}

<!-- Debugging PHP code in WebAssembly is different from debugging traditional PHP. Without Xdebug, you can inspect values using functions such as `var_dump()` and `error_log()`. Xdebug gives you a proper debugger with breakpoints, variable inspection, and call stack navigation. These are the same tools you'd use when debugging PHP on a regular server. -->

Déboguer du code PHP en WebAssembly est différent du débogage de PHP classique. Sans Xdebug, vous pouvez inspecter des valeurs avec des fonctions comme `var_dump()` et `error_log()`. Xdebug vous offre un véritable débogueur avec des points d’arrêt, l’inspection des variables et la navigation dans la pile d’appels. Ce sont les mêmes outils que ceux que vous utiliseriez pour déboguer PHP sur un serveur ordinaire.

<!-- ## Xdebug on WordPress Playground -->

## Xdebug dans WordPress Playground {#xdebug-on-wordpress-playground}

<!-- For a quick start, check the [getting started with Xdebug guide](/developers/xdebug/xdebug-getting-started). -->

Pour démarrer rapidement, consultez le [guide des premiers pas avec Xdebug](/developers/xdebug/xdebug-getting-started).

<!-- You'll learn to: -->

Vous y apprendrez à :

<!--
- Start Playground CLI with Xdebug enabled
- Debug a WordPress hook in a sample plugin with VS Code or PhpStorm
- Try the experimental Chrome DevTools debugger
-->

- Démarrer Playground CLI avec Xdebug activé
- Déboguer un hook WordPress dans un exemple d’extension avec VS Code ou PhpStorm
- Essayer le débogueur expérimental des DevTools de Chrome

<!-- ## Two debugging approaches -->

## Deux approches de débogage {#two-debugging-approaches}

<!-- WordPress Playground supports two ways to debug with Xdebug: -->

WordPress Playground prend en charge deux façons de déboguer avec Xdebug :

<!-- **Chrome DevTools** (experimental): Debug directly in your browser without any IDE setup. Great for quick debugging sessions or when you want to see everything in one place. -->

**DevTools de Chrome** (expérimental) : déboguez directement dans votre navigateur, sans configurer d’IDE. Idéal pour des sessions de débogage rapides ou lorsque vous voulez tout voir au même endroit.

<!-- **IDE integration**: Use VS Code or PhpStorm with full IDE features, including code navigation, project-wide search, and advanced breakpoint conditions. Better for complex debugging scenarios. -->

**Intégration à l’IDE** : utilisez VS Code ou PhpStorm avec toutes les fonctionnalités d’un IDE, notamment la navigation dans le code, la recherche dans tout le projet et les conditions avancées pour les points d’arrêt. Plus adapté aux scénarios de débogage complexes.

<!-- ## What you'll need -->

## Ce dont vous aurez besoin {#what-youll-need}

<!--
- Node.js installed
- Chrome or Chromium browser (for DevTools debugging)
- Visual Studio Code or PhpStorm (for IDE debugging, optional)
- Basic familiarity with WordPress plugin development
-->

- Node.js installé
- Le navigateur Chrome ou Chromium (pour le débogage avec les DevTools)
- Visual Studio Code ou PhpStorm (pour le débogage dans un IDE, facultatif)
- Des connaissances de base en développement d’extensions WordPress

<!-- **Next**: [Getting Started with Xdebug →](/developers/xdebug/xdebug-getting-started) -->

**Suivant** : [Premiers pas avec Xdebug →](/developers/xdebug/xdebug-getting-started)
