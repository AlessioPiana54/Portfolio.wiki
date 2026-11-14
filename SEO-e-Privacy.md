# SEO e privacy

## SEO

Gestita in `BaseLayout.astro`, che riceve `title`, `description` e `image` da ogni pagina.

- **Titolo**: `<Titolo pagina> — Alessio Pianaroli`, oppure il titolo del sito sulla home.
- **Descrizione**: quella della pagina o, in mancanza, `site.description`.
- **Canonical**: URL assoluto della pagina (`Astro.site` + percorso).
- **Open Graph / anteprime social**: `og:type`, `og:site_name`, titolo, descrizione e immagine, più `twitter:card` grande. L'immagine predefinita è `public/og-cover.png`.
- **Sitemap**: generata da `@astrojs/sitemap` (`sitemap-index.xml`) e collegata nel `<head>`.
- **robots.txt** in `public/`.
- **Favicon**: SVG più PNG 64×64 (anche come `apple-touch-icon`). Il parametro `?v=2` forza i browser ad aggiornare l'icona: va incrementato quando si cambia.

## Privacy

Il sito è pensato per non raccogliere dati.

- **Nessun cookie, tracciamento o analytics**, nessun modulo.
- L'unico dato salvato sul dispositivo è la **scelta del tema** (`localStorage`, chiave `theme`), che non lascia mai il browser.
- **GitHub Pages** può registrare gli indirizzi IP nei log di accesso standard, secondo l'informativa di GitHub.
- Chi scrive via email: indirizzo e messaggio sono usati solo per rispondere.

La pagina `/privacy/` riporta titolare del trattamento, diritti previsti dal GDPR (artt. 15–22) e la possibilità di reclamo al Garante per la protezione dei dati personali. Va aggiornata la data in fondo (*Last updated*) quando cambia il contenuto.
