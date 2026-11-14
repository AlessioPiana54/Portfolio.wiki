# Tema giorno e notte

Il tema è un attributo sulla radice del documento: `<html data-theme="dark">` (notte, luna) oppure `data-theme="light"` (giorno, sole). Tutti i colori cambiano attraverso i token (vedi [Design system](Design-System)).

## Stato iniziale, senza flash

Uno script **inline** nel `<head>` di `BaseLayout.astro` sceglie il tema prima del primo paint:

1. se il visitatore ha già scelto, usa il valore salvato in `localStorage` (`theme`);
2. altrimenti decide dall'ora locale: **sole dalle 7 alle 19, luna il resto del tempo**;
3. aggiorna anche `<meta name="theme-color">` (`#1b1b3a` di notte, `#fbf3e6` di giorno), così la barra del browser su mobile segue il tema.

È l'unico script inline del sito: deve girare prima che la pagina venga disegnata.

## Il cambio di tema

`src/scripts/theme.ts` gestisce il clic sul pulsante.

```mermaid
sequenceDiagram
    participant U as Utente
    participant T as theme.ts
    participant VT as View Transition
    U->>T: clic sul pulsante
    T->>T: centro del pulsante e raggio fino all'angolo più lontano → --vt-x, --vt-y, --vt-r
    T->>T: aggiunge .theme-switching a <html>
    T->>VT: document.startViewTransition()
    VT->>T: callback: applyTheme(next)
    Note over VT: il nuovo tema si apre a cerchio (700ms)<br/>il vecchio resta sotto per 1.35s
    VT-->>T: finished → rimuove .theme-switching
```

- La **rivelazione circolare** è un'animazione CSS su `::view-transition-new(root)` (`theme-reveal`, `clip-path: circle()`), che parte insieme alla transizione. Animarla da JavaScript dopo `ready` faceva vedere a Safari un fotogramma col nuovo tema già intero.
- Durante `.theme-switching` tutte le transizioni CSS sono azzerate: i colori cambiano di colpo dentro il cerchio. Fanno eccezione il tramonto e l'alba degli astri e le stelle, che si animano comunque.
- Senza supporto alle View Transitions, o con *riduci movimento*, il tema cambia all'istante.
- La scelta viene salvata in `localStorage`. In navigazione privata, se lo storage è bloccato, il tema vale solo per la pagina corrente.

## Luna e sole nella hero

Luna e sole vivono nella stessa orbita (`.hero__orbit`). Il tema decide chi è in cielo; l'altro è "tramontato": traslato in basso e trasparente.

- **Distanza di tramonto**: `--set-distance: max(85svh, 560px)`, legata all'altezza dello schermo e non alla dimensione dell'astro, così finisce sempre dietro le colline. Con il 260% della sua dimensione, su mobile l'astro restava a metà schermo sopra il testo.
- **Movimento**: `transform` in 1.3s con `--ease-out`.
- **Dissolvenza asimmetrica**: l'astro che tramonta sfuma in 0.45s, quello che sorge in 0.9s. Così su mobile quello in uscita sparisce prima di passare sopra il testo.

## Il bug di Safari su iPhone

Su iOS l'alba e il tramonto sembravano fatti **due volte**: alla fine della View Transition Safari ricreava le animazioni ancora in corso e queste ripartivano da capo.

La soluzione (`base.css`): il vecchio tema resta, coperto, per **1.35s** (`theme-hold` su `::view-transition-old(root)`), più a lungo del movimento degli astri (1.3s). La transizione termina solo quando non si muove più nulla, quindi non c'è niente da far ripartire. Il cerchio dura sempre 700ms.

Effetto collaterale accettato: per circa 1.35s dopo il clic i clic sulla pagina non raggiungono i link.

## Contenuti legati al tema

- Le classi `.only-dark` e `.only-light` mostrano parole diverse per tema senza JavaScript (es. *–Moon–* / *–Sun–* nel titolo della hero).
- La scena del gatto in About cambia comportamento: caccia di notte, dorme di giorno.
- Le stelle del footer compaiono solo di notte.
