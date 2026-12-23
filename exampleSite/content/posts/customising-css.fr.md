+++
title = "Personnaliser les couleurs et le mode sombre"
date = "2026-12-10"
description = "Comment surcharger les variables CSS dans Hello Friend XT sans Sass."
tags = ["css", "theming"]
categories = ["guides"]
[author]
  name = "Jane Doe"
+++

Hello Friend XT définit sa palette sous forme de propriétés CSS personnalisées dans `assets/css/variables.css`.

## Surcharger les variables

Pour personnaliser les couleurs dans votre site, ajoutez une feuille de style via `params.customCSS` (ou surchargez `assets/css/variables.css`) :

```css
:root {
  --dark-background: #1a1b1e;
  --dark-color: #d4d4dc;
  --light-background: #ffffff;
  --light-color: #222222;
}
```

## Fonctionnement du changement de thème

- **Bouton désactivé (par défaut) :** Le thème suit la préférence système `prefers-color-scheme`.
- **Bouton activé (`enableThemeToggle = true`) :** Cliquer sur l'icône enregistre le choix dans `localStorage` et applique `data-theme="dark"` ou `data-theme="light"` sur `<html>`.
