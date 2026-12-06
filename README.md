# lanternpeak-landing

Sito del gioco **Lantern Peak**, servito via GitHub Pages:
<https://zipanguludev.github.io/lanternpeak-landing/>

Stesso schema degli altri sottositi (`rivierarush-landing`, `numberpuzzle-landing`,
`counter-landing`, `witsagora-landing`, `cartnap-landing`): un repository per app,
linkato dalla vetrina `zipanguludev.github.io`. Il modello è il sito di Riviera Rush:
stessa struttura, stesso script, i colori dell'icona di Lantern Peak.

## Contenuti

- `index.html` — il sito in inglese (lingua predefinita, `x-default`) e
  `it/index.html` la stessa pagina in italiano. Le due pagine hanno la stessa
  struttura: apertura, numeri, la storia (tre righe con uno screenshot ciascuna),
  le cinque fasce, le attività, la Discesa del giorno, il calendario vero, domande,
  invito finale. **Quando si cambia una pagina si cambia anche l'altra**, compresi
  i dati strutturati (`application/ld+json`) e gli `hreflang`.
- I testi vengono dalla scheda degli store (`docs/scheda-store.md` nel repository
  del gioco), dove ogni cosa nominata è stata cercata nel codice; le fasce e chi le
  abita dal concept. Una frase nuova va verificata nel gioco prima di scriverla qui.
- `privacy-policy.html` — informativa sulla privacy in inglese. È l'URL che va
  nelle due console (Play Console → *Contenuti dell'app*, App Store Connect →
  *App Information*) e nel pulsante dentro il gioco (`Scripts/Core/AppInfo.cs`).
- `privacy-policy.it.html` — la stessa informativa in italiano, linkata dalla
  versione inglese e viceversa. Il testo nasce in `Tools/Site/lanternpeak-landing/`
  del repository del gioco (ondata R, blocco R2); da qui in avanti si cambia qui.
- `assets/site.css`, `assets/site.js` — stile e script comuni alle due pagine.
  Nessuno script di terze parti, nessun cookie, nessuna statistica.
- `assets/fonts/` — Fredoka SemiBold servito dal sito (non da Google Fonts),
  con la sua licenza OFL accanto. È lo stesso file del gioco.
- `assets/` — icona dell'app (`icon-1024.png` è `Art/Icon/icon_store_1024.png`
  del gioco, `icon-512.png` è `icon_play_512.png`), favicon e touch icon derivate;
  `og-image.jpg` è l'anteprima per i social (1200×630), ritagliata dall'immagine
  in primo piano di Google Play.
- `assets/img/` — gli otto screenshot della scheda di Google Play, in inglese e in
  italiano (`~/Documents/Lantern Peak - schede/google-play/<lingua>/1080x1920/`,
  ridotti a 540×960), e lo sfondo dell'apertura (`hero.jpg`, `hero-small.jpg`):
  la ripresa larga del paese al crepuscolo, `fotogrammi/backdrop_paese.png`,
  tagliata sopra il personaggio. **Se si rifanno gli screenshot della scheda, si
  rifanno anche questi.**
- `.nojekyll` — Pages serve i file così come sono, senza build Jekyll.

Niente build: si modificano gli `.html` e si fa push su `main`.

## Quando il gioco esce

Oggi il sito dice «in arrivo» e non ha link agli store. All'uscita, come per Riviera:
i badge ufficiali (Google Play e App Store) al posto delle scritte «Coming soon» /
«Presto» nell'apertura e in fondo, il tasto della barra in alto verso Google Play,
la domanda «Quando esce» riscritta, nei dati strutturati `installUrl`,
`downloadUrl`, `sameAs` e `offers`, la riga dei marchi di Google e di Apple in
fondo; su iPhone anche `<meta name="apple-itunes-app">`. Poi la scheda nella
vetrina (`zipanguludev.github.io`) prende i badge e perde «Coming soon».

**Ricerca Google**: la proprietà di Search Console è `https://zipanguludev.github.io/`
(nel repository della vetrina). La sitemap di tutto il dominio è lì, in
`sitemap.xml`: quando si aggiunge una pagina a questo sito va aggiunta anche lì.

## Regole da non dimenticare

**Gli indirizzi delle pagine legali finiscono nelle schede degli store pubblicate
e dentro l'app: non si rinominano e non si spostano più.**
Lo stesso vale per l'ancora `#rights` sul punto 8 delle due informative: il link
per l'eliminazione dei dati in Play Console (Sicurezza dei dati) è
`privacy-policy.html#rights`.

**L'informativa è un documento sul trattamento dei dati, non una presentazione del
gioco**, scritta sul modello dell'art. 13 del GDPR come quella di Riviera. Quando
cambia quello che il gioco raccoglie (un servizio nuovo, uno tolto), va aggiornata e
ripubblicata prima che quella build raggiunga i giocatori, con la data in cima.

Il contatto del titolare, nelle due lingue e nelle pagine del sito, è l'email
dell'account Google di Play Console (scelta dell'autore del 2026-12-06), la stessa
dei contatti della scheda dello Store.

**`app-ads.txt` non sta qui.** È in comune per tutte le app, alla radice del
repository della vetrina: finché il sito dichiarato nelle schede degli store sta su
`zipanguludev.github.io`, AdMob trova già il file giusto.
