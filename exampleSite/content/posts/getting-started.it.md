+++
title = "Iniziare con Hello Friend XT"
date = "2026-12-22"
description = "Installare Hello Friend XT come modulo Hugo e configurare un sito in meno di cinque minuti."
tags = ["hugo", "tema", "configurazione"]
categories = ["guide"]
[author]
  name = "Jane Doe"
+++

Hello Friend XT richiede **Hugo v0.158.0 o successivo** (qualsiasi edizione). Gli stili sono scritti in CSS puro e assemblati da `css.Build`, integrato in Hugo, quindi non servono Hugo Extended, Dart Sass o Node.

## Installare come modulo Hugo

Inizializza un modulo nel repository del tuo sito e scarica il tema:

```bash
hugo mod init github.com/your-user/your-site
hugo mod get github.com/dsapab/hugo-theme-hello-friend-xt
```

Poi importalo in `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = "github.com/dsapab/hugo-theme-hello-friend-xt"
```

## Configurazione minima

```toml
baseURL = "https://example.com/"
title   = "Il mio blog"
locale  = "it-it"

[pagination]
  pagerSize = 10

[params]
  homeSubtitle      = "Un blog semplice e veloce"
  enableThemeToggle = true
```

Esegui `hugo server` e apri `http://localhost:1313` per vedere l'anteprima del sito.
