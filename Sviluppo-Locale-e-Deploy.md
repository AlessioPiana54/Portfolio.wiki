# Sviluppo locale e deploy

## Requisiti

- Node.js **22** o successivo
- npm

## Comandi

| Comando | Cosa fa |
| :--- | :--- |
| `npm install` | Installa le dipendenze |
| `npm run dev` | Server di sviluppo su `http://localhost:4321/Portfolio/` |
| `npm run build` | Genera il sito statico in `dist/` |
| `npm run preview` | Serve la build di `dist/` per provarla come in produzione |
| `npm run check` | Controllo dei tipi su `.astro` e `.ts` e validazione dei contenuti |

> In sviluppo, se sostituisci un'immagine mantenendo lo stesso nome di file, il browser può continuare a mostrare quella vecchia dalla cache: ricarica con **Ctrl+Shift+R**. In produzione il problema non c'è, perché le immagini ottimizzate hanno un hash nel nome.

## Branch

L'unico branch è **`Website`**: contiene il codice del sito ed è quello che viene pubblicato.

## Deploy

Il workflow `.github/workflows/deploy.yml` parte **a ogni push su `Website`** (o a mano, con *Run workflow*):

```mermaid
graph LR
    P[push su Website] --> B[build<br/>withastro/action · Node 22]
    B --> D[deploy<br/>actions/deploy-pages]
    D --> S[alessiopiana54.github.io/Portfolio]
```

1. **build**: checkout del codice, installazione delle dipendenze e `astro build` con `withastro/action@v3`.
2. **deploy**: pubblicazione dell'artefatto su GitHub Pages (ambiente `github-pages`).

I deploy non si sovrappongono (`concurrency: pages`) e uno in corso non viene annullato da uno nuovo.

### Configurazione una tantum su GitHub

- **Settings → Pages → Build and deployment → Source: GitHub Actions**.
- Se la pubblicazione fallisce con un errore sull'ambiente, in **Settings → Environments → github-pages → Deployment branches** deve essere ammesso il branch `Website`.

### Verificare un deploy

- La scheda **Actions** del repository mostra l'esito di ogni esecuzione.
- Dopo il deploy, su iPhone Safari può mostrare ancora la versione in cache: ricarica la pagina o aprila in una scheda privata.

## Dominio personalizzato

In `astro.config.mjs` imposta `site` al dominio e `base` a `'/'`, poi configura il dominio in **Settings → Pages**. I link interni non vanno toccati: sono tutti costruiti con `url()`.
