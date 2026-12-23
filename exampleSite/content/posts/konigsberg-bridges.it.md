+++
title = "I sette ponti di Königsberg"
date = "2026-11-15"
description = "Sette ponti, una passeggiata e l'articolo che diede inizio alla teoria dei grafi senza disegnare un grafo."
tags = ["teoria dei grafi", "topologia"]
categories = ["rompicapi"]
series = ["Eulero"]
cover = "/img/konigsberg-bridges.svg"
coverCaption = "Mappa semplificata, non in scala. Le lettere seguono [Hopkins e Wilson](https://bez.unibas.ch/fileadmin/user_upload/bez/Koenigsberg.pdf)."
images = ["/img/konigsberg-bridges.png"]
[author]
  name = "Jane Doe"
+++

Il fiume Pregel divideva Königsberg in quattro zone collegate da sette ponti. Era possibile fare una passeggiata attraversando ogni ponte una sola volta? Eulero presentò la risposta all'Accademia di San Pietroburgo il 26 agosto 1735. No, non era possibile.

## Contare i ponti, dimenticare la mappa

Le distanze e i nomi delle strade non contano. Contano solo i collegamenti, quindi la città si riduce a quattro punti e sette linee.

```mermaid
graph LR
    C((C)) --- A((A))
    C --- A
    A --- B((B))
    A --- B
    A --- D((D))
    C --- D
    B --- D
```

Ogni volta che si entra in una zona da un ponte, ne serve un altro per uscirne. Una zona attraversata a metà del percorso consuma quindi i ponti a coppie. Solo la partenza e l'arrivo possono averne un numero dispari.

| Zona | Ponti | Pari o dispari |
|---|---|---|
| A, l'isola | 5 | Dispari |
| B, riva sud | 3 | Dispari |
| C, riva nord | 3 | Dispari |
| D, est | 3 | Dispari |

Le zone dispari sono quattro e se ne possono avere al massimo due. La passeggiata è impossibile, da qualunque ponte si cominci.

## Il grafo che Eulero non disegnò

L'articolo di Eulero è spesso considerato il primo lavoro di teoria dei grafi, ma il diagramma qui sopra non vi compare. Hopkins e Wilson fanno notare che grafi di questo tipo apparvero solo nella seconda metà dell'Ottocento. Eulero indicava le zone con delle lettere e contava quante volte ogni lettera doveva comparire in un percorso.

Lasciò anche una lacuna. Affermò che il percorso esiste quando nessuna zona, o esattamente due, hanno un numero dispari di ponti, e la dimostrazione arrivò più tardi grazie a Carl Hierholzer.

## Fonti

- Leonhard Euler, [*Solutio problematis ad geometriam situs pertinentis*](https://scholarlycommons.pacific.edu/euler-works/53/) (E53), scritto nel 1735 e pubblicato nel 1741.
- Brian Hopkins e Robin J. Wilson, [*The Truth about Königsberg*](https://bez.unibas.ch/fileadmin/user_upload/bez/Koenigsberg.pdf), The College Mathematics Journal 35 (2004), riprodotto da pagina 5 del PDF (in inglese).
- Wikipedia, [*Seven Bridges of Königsberg*](https://en.wikipedia.org/wiki/Seven_Bridges_of_K%C3%B6nigsberg), per la dimostrazione di Hierholzer (in inglese).
