# StudioDelMar

Sito vetrina per StudioDelMar: contabilità, tasse, scadenze e proroghe per bar, ristoranti, studi e società a Bellinzona e in Canton Ticino.

## Dominio

Il dominio pubblico previsto è `https://www.studiodelmar.sito/`. Il file `CNAME` configura GitHub Pages per questo dominio.

Nel provider del dominio impostare:

- record `CNAME` per `www` verso `nardaxxx.github.io`;
- eventuale inoltro del dominio senza `www` verso `https://www.studiodelmar.sito/`.

Dopo la propagazione DNS, in **Settings → Pages** verificare il dominio e attivare **Enforce HTTPS**.

## Prima della pubblicazione

Aggiornare in `index.html`:

- `data-recipient="valemar_gil@yahoo.com"` con un indirizzo professionale definitivo, se disponibile;
- eventuali servizi, qualifiche, modalità di lavoro e recapiti con informazioni verificate.

Il modulo contatti usa `mailto:` dopo l'inserimento dell'indirizzo. Per un modulo senza client email è possibile collegare Formspree o un servizio equivalente.

## Pubblicazione

Il sito è una pagina statica compatibile con GitHub Pages. Pubblicare il branch `main` dalla sezione **Settings → Pages** e attivare **Enforce HTTPS** dopo aver configurato il dominio.
