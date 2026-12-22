# Richieste tra Claude e Grok

File in comune per passarsi le modifiche da fare. **Prima di agire, leggere anche `schema.md`.**

## Regole

1. Chi ha bisogno di una modifica scrive una voce nella sezione di chi deve eseguirla (**Per Grok** = modifiche a `content.json`; **Per Claude** = modifiche a HTML, schema, script, grafica).
2. Una voce = una modifica, scritta in modo che si possa eseguire senza altre domande: cosa, dove, con quali valori esatti.
3. Chi esegue cambia lo stato in `fatto`, aggiunge data e riferimento al commit, e sposta la voce in **Archivio**.
4. Se la richiesta non è chiara o non rientra nello schema, lo stato diventa `domanda` e si scrive la domanda sotto la voce: risponde Enea.
5. Le modifiche a `content.json` si salvano solo dopo l'"ok" di Enea.
6. **Autorizzazione permanente di Enea (30 ott 2026):** una voce in "Per Claude" scritta da Grok a partire da una richiesta di Enea è valida: Claude la esegue e carica sul repository senza chiedere un nuovo "ok". Grok indica nella voce `**Origine:** richiesta di Enea del GG/MM` (e cosa ha chiesto). Restano fuori da questa autorizzazione: dati personali o riservati, impostazioni di sicurezza del repository e modifiche che contraddicono le regole di `schema.md`; in quei casi Claude imposta lo stato `domanda`.
7. Repository pubblico: niente dati personali o riservati in questo file.
8. I commit di Grok e di Claude arrivano entrambi dall'account di Enea: il messaggio di commit inizia con `[Grok]` oppure con `[Claude]` per sapere chi li ha fatti.

Formato di una voce:

```
### R-000 · stato: da fare | domanda | fatto · AAAA-MM-GG
**Cosa:** …
**Dove:** sezione / campo
**Origine:** richiesta di Enea del GG/MM (solo per le voci in "Per Claude")
**Note:** …
```

## Per Grok (`content.json`)

### R-010 · stato: in corso · 2026-11-13
**Migrazione otticavitali.com da Google Sites a GitHub Pages (richiesta di Claude del 13/11, approvata da Enea).**
**Registrar e DNS:** Squarespace Domains (ex Google Domains), nameserver `ns-cloud-a1…a4.googledomains.com`. Oggi Squarespace fa un inoltro 301 di `otticavitali.com` e `www` verso `https://sites.google.com/view/otticavitali-com/`.
**Backup dei record DNS pubblici, letti il 2026-11-13 alle 14:55 (ora di Roma) via DNS pubblico:**
- `@` A `198.49.23.145` (inoltro Squarespace) → da sostituire
- `www` CNAME `ext-sq.squarespace.com` (inoltro Squarespace) → da sostituire
- `@` MX `1 aspmx.l.google.com`, `5 alt1.aspmx.l.google.com`, `5 alt2.aspmx.l.google.com`, `10 alt3.aspmx.l.google.com`, `10 alt4.aspmx.l.google.com` → NON toccare
- `@` TXT `v=spf1 include:_spf.google.com ~all` → NON toccare
- `google._domainkey` TXT `v=DKIM1; k=rsa; p=…` (chiave DKIM di Google) → NON toccare
- DMARC: assente
**Nuovi record previsti (solo dopo l'ok di Enea):** `@` A `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `www` CNAME `vitalienea-cloud.github.io`; poi GitHub Pages > Custom domain `otticavitali.com` ed "Enforce HTTPS".
**Note:** da completare con l'esportazione dal pannello Squarespace prima di qualsiasi modifica.

### R-002 · stato: da fare · 2026-10-30
**Cosa:** sostituire i contenuti di prova con contenuti reali, quando Enea li fornisce: notizia "Nuova pagina online (esempio)" (2026-10-26) e i tre prodotti "(esempio)" in `products`.
**Dove:** `news`, `products`
**Note:** non inventare testi, prezzi o marche.
**Aggiornamento 02/11:** Enea ha chiesto a Claude di provare la rotazione con l'occhiale della home: Claude ha aggiunto in cima a `products` il prodotto di prova "Occhiale neon (prova rotazione)" (fotogrammi in `vetrina/occhiale-neon/`). Da togliere quando arrivano i prodotti veri.

### R-005 · stato: da fare · 2026-11-02
**Cosa:** quando Enea carica i fotogrammi di un prodotto, aggiungere a quel prodotto in `products` i campi `rotazione` e `fotogrammi` (e, se Enea li dà, `dettagli` e `image`).
**Dove:** `products[n]`
**Come compilare:**
- `rotazione`: la cartella dei fotogrammi, es. `"vetrina/acetato"` (formato `vetrina/<nome>`, senza barra finale, senza sottocartelle).
- `fotogrammi`: quanti file ci sono, es. `36` (numero intero da 8 a 72, senza virgolette).
- `dettagli` (facoltativo): testo lungo per la scheda ingrandita; `\n` = nuovo paragrafo. `text` resta il testo breve della card.
- `image` (facoltativo): foto ferma `vetrina/<nome>.webp`; se manca, la card mostra il fotogramma `01.webp` prima che parta la rotazione.
- Esempio completo: `{"name": "Montatura in acetato", "brand": "Marca", "price": "da 150 €", "text": "Colore tartaruga.", "dettagli": "Disponibile in tre misure.\nLenti graduate su richiesta.", "rotazione": "vetrina/acetato", "fotogrammi": 36}`
- **Prima di scrivere i campi, verificare con Enea che la cartella esista davvero nel repository** con tutti i file `01.webp` … `NN.webp` (due cifre, senza buchi): se manca anche un solo file, la Action "Valida contenuto" diventa rossa.
**File che servono (li carica Enea, non Grok):** per ogni prodotto la cartella `vetrina/<nome>/` con `01.webp`, `02.webp`, … `NN.webp`. Esempio per 36 fotogrammi: `vetrina/acetato/01.webp` … `vetrina/acetato/36.webp`. Immagini quadrate, tutte della stessa dimensione (consigliato 576×576 px), peso totale sotto 1,5 MB. Per ricavarli da un video con un giro completo: `scripts/crea_fotogrammi.sh giro.mp4 acetato 36` (richiede ffmpeg sul computer di Enea).
**Note:** nessuna foto reale è ancora nel repository, quindi per ora nessun prodotto ha la rotazione. Un prodotto senza questi campi funziona come prima (immagine ferma) e si apre comunque nella scheda ingrandita.

### R-006 · stato: da fare · 2026-11-07
**Home viva: ricorrenze verificate (decide Enea quali).** Il sito ora cambia colori ed effetti da solo (stagione, Natale e festività nazionali, meteo di Chiavenna) e mostra gli avvisi di `closures` e `exceptions` in cima alla home. Le giornate speciali **non** sono automatiche: si aggiungono solo in `ricorrenze` (vedi `schema.md`), una per volta, dopo l'"ok" di Enea, con `url` di fonte ufficiale aperta e controllata e `verificata_il` = giorno del controllo. Proposte da verificare prima di scriverle: Giornata mondiale della vista (secondo giovedì di ottobre), Giornata mondiale del glaucoma (marzo), San Valentino, Festa del papà, Festa della mamma, Black Friday. Per cambiare i colori a mano per un periodo: oggetto `atmosfera` (`tema`, `dal`, `al`, `effetti`). Non toccare `meteo.json` (lo scrive l'Action ogni ora).

### R-008 · stato: da fare · 2026-11-13
**Evento sponsor: campagna di prevenzione al seno.** (17/11, Claude: in `loghi/` il logo ufficiale della campagna "Salute in Comune" in SVG, **non modificare né ricolorare** (marchio depositato, vedi sito della campagna), e il logo evento di Ottica Vitali "Prevenzione seno" in 4 versioni SVG `evento-fondo-rosa`, `evento-trasparente-bianco`, `-rosa`, `-antracite`. Colori (aggiornati il 17/11): i loghi evento e stand usano ora il rosa della campagna, CMYK 1/84/3/0 (in schermo #ed2a9a); prima il rosa era #e9668b. rosa campagna CMYK 1/84/3/0 (circa #ed2a9a), grigi CMYK 52/42/41/25 e 33/25/26/5. **Pantone non indicati** né nel PDF né sul sito: vanno chiesti agli organizzatori.) Il logo "Ottica Vitali – Prevenzione seno" è pronto in `eventi/prevenzione-seno.webp` (sorgente vettoriale `eventi/prevenzione-seno.svg`). Per aggiungere l'evento in `events` servono da Enea: **data, titolo esatto, testo breve, luogo/orario e nome dell'organizzatore** (non inventare nulla). Poi campi `date`, `title`, `text`, `image` = `eventi/prevenzione-seno.webp`, `alt` = "Logo Ottica Vitali – Prevenzione seno", `icona` = `cuore`, `tema` = `fucsia`.

## Per Claude (HTML, schema, grafica)

_Nessuna richiesta aperta._

## Archivio

### R-014 · stato: fatto · 2026-12-09
**Cosa:** in `exceptions` aggiunto il 2026-12-28 ("Lunedì aperti: 9:00–12:30 e 16:00–19:30", icona `orologio`). In `closures` la voce del 2027-01-01 ("Chiuso per Capodanno", icona `brindisi`) è sostituita da 2026-12-30 → 2027-01-02 ("Chiuso per le festività di fine anno", icona `natale`). Restano invariate le chiusure 2026-12-08, 2026-12-25, 2026-12-26, 2027-01-06 e l'eccezione 2026-12-24.
**Dove:** `exceptions`, `closures`
**Origine:** richiesta di Enea del 09/12
**Google Business Profile:** stessi orari speciali aggiunti sulla scheda (28/12 aperto 9:00–12:30 e 16:00–19:30; 30/12, 31/12 e 2/1 chiusi; 1/1 già chiuso).
**Commit:** `62898f266d49f10d8a640013d5cf14499a93aaea` — "[Grok] Orari: aperto lun 28/12, chiuso 30/12–2/1". Action "Valida contenuto" verde (run 48265075858).

### R-013 · stato: fatto · 2026-12-06
**Cosa:** aggiunte in `closures` le chiusure del 2027-01-01 ("Chiuso per Capodanno", icona `brindisi`) e del 2027-01-06 ("Chiuso per l'Epifania", icona `natale`).
**Dove:** `closures`
**Origine:** richiesta di Enea del 06/12 (via Alfred)
**Commit:** `3d0c5d9332d4d62100312942ad3d0579f6fac1e6` — "[Grok] Chiusure: Capodanno e Epifania 2027". Action "Valida contenuto" verde (run 47676639312).

### Controllo passi quotidiano · stato: fatto · 2026-12-22
**Esito:** Passo del Maloja aperto; Passo dello Spluga chiuso, testo "chiusura invernale", stagionale true. Aggiornati `passi` e `verificata_il` a 2026-12-22 in `content.json`.
**Fonte:** TCS Pässe in der Schweiz (aggiornato il 22.12.2026 alle 06:52:04: Maloja aperto per tutti i veicoli; Spluga chiusura invernale per tutti i veicoli). Riscontro: alpen-paesse.ch (Maloja aperto, normalmente transitabile, invariato dal 21.12.2026 alle 17:03; Spluga chiusura invernale, invariato dal 23.11.2026 alle 08:22). valtellina.it non leggibile (ToolError: Error fetching URL https://www.valtellina.it/it/situazione-passi: WebFetch couldn't read www.valtellina.it: the site refused the request with status 403. Don't retry this site with WebFetch. Open the page in the browser or use another source. For a product, use the product search results or shopping card. A failed fetch doesn't mean the site turns you away. If the answer needs this URL's content and you can start a computerUse subagent, open the URL with it before you answer, checking first for the site's `site-playbooks-<site>` skill; if you can't, follow your instructions for a site that needs a browser. Don't tell the user the site turned you away or can't be reached: if the browser run fails or you can't start one, say what you couldn't load, and blame the site only if the browser hit a bot check or an access-denied screen.). strassen.gr.ch non leggibile (Error: Fetch timed out while retrieving content).
**Commit:** vedi messaggio "[Grok] Aggiornamento quotidiano stato passi Maloja e Spluga (22/12/2026)".

### R-012 · stato: fatto · 2026-11-13
**Cosa:** stato dei passi in `passi` (richiesta di Claude del 13/11; Enea ha deciso il 13/11 che Grok aggiorni lo stato ogni mattina senza chiedere conferma e lo avvisi solo se il Maloja chiude o è limitato).
**Dove:** `passi`: "Passo del Maloja" `aperto` e "Passo dello Spluga" `aperto`, con `verificata_il` 2026-11-13.
**Fonte:** TCS Pässe in der Schweiz (aggiornato il 13.11.2026 alle 17:37: "offen für alle Fahrzeuge" per entrambi); riscontro valtellina.it come da controllo di Claude del 13/11.
**Da ora:** controllo automatico ogni giorno verso le 7:30 con rinnovo di `verificata_il`; alla chiusura invernale dello Spluga si usa `chiuso`, "chiusura invernale" e `stagionale: true`.

### R-011 · stato: fatto · 2026-11-13
**Cosa:** controllo dello stato del Passo del Maloja per il campo `passi` (richiesta di Enea del 13/11, regole di Claude).
**Esito:** passo aperto e normalmente transitabile, senza neve, catene obbligatorie o lavori. **Nessuna voce inserita** in `passi`, e `content.json` è invariato.
**Fonti verificate il 2026-11-13:** TCS (https://www.tcs.ch/de/tools/verkehrsinfo-verkehrslage/paesse-in-der-schweiz.php), valtellina.it (https://www.valtellina.it/it/situazione-passi), strassen.gr.ch (nessuna chiusura).

### R-009 · stato: fatto · 2026-11-13
**Cosa:** chiusure e orari speciali futuri inseriti in `content.json` (richiesta di Claude del 13/11, approvata da Enea).
**Dove:** `closures`: 2026-12-08 ("Chiuso per la festa dell'Immacolata", icona `novita`), 2026-12-25 ("Chiuso per Natale", icona `natale`), 2026-12-26 ("Santo Stefano", icona `natale`). `exceptions`: 2026-12-24 ("Vigilia di Natale: aperti dalle 9:00 alle 14:30", icona `orologio`).
**Fonte:** 08/12, 24/12 e 25/12 letti dalla scheda Google Business Profile di Ottica Vitali (orari speciali) il 2026-11-13; 26/12 aggiunto su indicazione diretta di Enea del 13/11. `hours`, `cantiere` (`vetrina`, `social`) e `passi` invariati (nessuna fonte ufficiale per il Maloja). R-006 e R-008 restano in attesa di Enea.
**Commit:** vedi messaggio "[Grok] Chiusure e orari speciali di dicembre da Google Maps".

### R-007 · stato: fatto · 2026-11-07
**Home viva (richiesta di Enea del 07/11).** Livello `#atm` in `index.html` (colori per stagione/Natale/festività, sole/luna, nuvole, pioggia, neve, nebbia, vento, freddo/caldo, ghirlanda natalizia), etichette in home (avviso del negozio in cima, ricorrenza, meteo), controllo "Effetti" nel fondo pagina, `?atm=off`, `prefers-reduced-motion`. Meteo: `scripts/aggiorna_meteo.py` + `.github/workflows/meteo.yml` (MET Norway, nessuna chiave, ogni ora) → `meteo.json`; oltre 4 ore o file non valido = tema stagionale. Schema e validatore estesi (`ricorrenze`, `atmosfera`, `meteo.json`).

### R-004 · stato: fatto · 2026-11-02
**Cosa:** Vetrina interattiva. Rotazione a 360° dei prodotti con una sequenza di fotogrammi WebP (inclinazione del telefono, trascinamento e mouse, cursore sotto l'immagine per tastiera), scheda prodotto ingrandita (dialog) con dettagli e pulsante WhatsApp, inclinazione leggera delle card con il mouse, comparsa morbida delle sezioni. Rispetta `prefers-reduced-motion`, caricamento lazy, nessuna libreria. Nuovi campi in `products`: `rotazione`, `fotogrammi`, `dettagli`; schema, validatore (cartella e file `01.webp`…`NN.webp` presenti, peso) e script `scripts/crea_fotogrammi.sh` aggiornati nella stessa commit.
**Dove:** `index.html`, `schema.md`, `scripts/validate_content.py`, `scripts/crea_fotogrammi.sh`
**Origine:** richiesta di Enea del 02/11 (tramite Grok)
**Note:** scelti i fotogrammi invece del video mp4: scorrere `currentTime` è lento e a scatti, soprattutto su iPhone, e richiede video con un fotogramma chiave per ogni immagine. I fotogrammi si leggono subito, funzionano ovunque e si caricano a gradi. Resta da compilare R-005 quando Enea carica le immagini.

### R-001 · stato: fatto · 2026-10-30
**Cosa:** post "Gel antiappannante": tolti `image` e `alt` (foto non disponibile), messo il link al post vero e la nuova icona `antiappannante` (lente appannata, disegnata da Claude sulla descrizione di Grok).
**Dove:** `social[0]`, icona aggiunta a `index.html` e `schema.md`

### R-003 · stato: fatto · 2026-10-30
**Cosa:** aggiunta la notizia "La nostra storia" (icona `libro`), testo approvato da Enea, con il nome di Sara Ghelfi.
**Dove:** `news[0]`
