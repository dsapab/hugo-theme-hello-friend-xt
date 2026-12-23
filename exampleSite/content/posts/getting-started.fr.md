+++
title = "Démarrer avec Hello Friend XT"
date = "2026-12-22"
description = "Installer Hello Friend XT comme module Hugo et configurer un site en quelques minutes."
tags = ["hugo", "theme", "setup"]
categories = ["guides"]
[author]
  name = "Jane Doe"
+++

Hello Friend XT nécessite **Hugo v0.158.0 ou plus récent** (toute édition). Les styles sont écrits en CSS natif et assemblés par `css.Build`, sans Sass ni Node.

## Installer comme module Hugo

Initialisez un module dans votre site et récupérez le thème :

```bash
hugo mod init github.com/your-user/your-site
hugo mod get github.com/dsapab/hugo-theme-hello-friend-xt
```

Ajoutez ensuite l'import dans `hugo.toml` :

```toml
[module]
  [[module.imports]]
    path = "github.com/dsapab/hugo-theme-hello-friend-xt"
```

## Configuration minimale

```toml
baseURL = "https://example.com/"
title   = "Mon Blog"
locale  = "fr-fr"

[pagination]
  pagerSize = 10

[params]
  homeSubtitle      = "Un blog simple et rapide"
  enableThemeToggle = true
```

Lancez `hugo server` puis ouvrez `http://localhost:1313` pour prévisualiser votre site.
