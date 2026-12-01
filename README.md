# SXMe Helper

Assistente locale per **Stream4Me** (S4Me) di **Quadro**. Aggiunge cronologia, **Continua a guardare**, episodi già visti, watchlist, collezioni e widget stabili senza modificare S4Me.

## Cosa fa

- Legge in sola lettura lo stato `viewed` di S4Me.
- Mostra **Continua a guardare** con la posizione già nota a S4Me.
- A fine puntata avvia la successiva della serie: in alto a destra compare lo stesso riquadro di S4Me (`Serie - 1x03 - Titolo | secondi`) con il tasto **Annulla**; un click sul riquadro avvia subito la puntata successiva, Annulla la lascia finire senza avviare nulla. Vale anche per le serie fuori dalla libreria di Kodi e per la riproduzione avviata da S4Me.
- Finita una puntata, **Continua a guardare** porta alla successiva della serie: si ricava dalla scheda della serie in cache, quindi non serve aggiungerla alla libreria di Kodi.
- Mostra le serie e i film già visti, con raggruppamento per serie.
- Aggiunge watchlist e collezioni locali tramite il menu contestuale di Kodi; le collezioni si creano, rinominano ed eliminano dalla pagina Collezioni. Un episodio aggiunto diventa la sua serie: in watchlist e collezioni si salva la serie, che si apre in S4Me sulle stagioni.
- Esporta e importa le liste in JSON, scegliendo se includere watchlist, collezioni o entrambe, e per le collezioni una singola oppure tutte; un file parziale non azzera la parte assente e un file con una sola collezione non elimina le altre.
- Nasconde un elemento da Continua a guardare senza toccare S4Me; la voce **Elementi nascosti** permette di ripristinarlo singolarmente o tutti insieme.
- Riordina le collezioni con **Sposta su** e **Sposta giù** dal menu contestuale.
- Le liste lunghe si dividono in pagine: in fondo compare **Pagina successiva** (assente all'ultima pagina) e la categoria mostra il numero di pagina; per tornare indietro basta il tasto indietro di Kodi. La manutenzione può aggiornare i metadati già salvati rileggendoli dalla cache TMDB.
- Espone route stabili per i widget, senza domini o URL di siti.

## Cosa non fa

- Non salva la posizione al posto di S4Me e non fa ricerche al posto suo: per la puntata successiva ferma il player e richiama S4Me, che riproduce con il proprio player.
- Non crea o modifica `script.s4me.continue`.
- Non modifica il database o le impostazioni di S4Me.
- Non mostra nei widget elementi privi di TMDB.

## Installazione

1. Copia la cartella `script.sxme.helper` in `addons/` del profilo Kodi (oppure installa lo zip della versione da `backups/script.sxme.helper/`, creato con `tools/package.py`).
2. Riavvia Kodi.
3. Apri **SXMe Helper** dal menu programmi o aggiungilo alla home.
4. Verifica **Impostazioni → Integrazione → Stato**.

Il servizio parte all'avvio e indicizza i metadati disponibili; non esegue polling della posizione.

## Impostazioni

Kodi mostra la descrizione di ogni voce in fondo alla finestra delle impostazioni.

**Liste**

1. **Elementi per pagina** (5–50): quanti elementi mostra ogni pagina; gli altri si raggiungono con **Pagina successiva**.
2. **Includi film**: mostra i film in Continua a guardare insieme alle serie.
3. **Raggruppa per serie**: una sola riga per serie in Continua a guardare e in Serie già viste.
4. **Ordinamento**: attività recente o titolo, per tutte le liste; con il titolo le collezioni ignorano l'ordine manuale.
5. **Avanzamento nella lista**: tempo visto, tempo rimanente, percentuale o niente accanto al titolo.

**Riproduzione**

1. **Prossimo episodio**: a fine puntata avvia la successiva della stessa serie, senza aggiungerla alla libreria di Kodi.
2. **Secondi prima della fine** (10–120): quando compare il conto alla rovescia; la puntata in corso si ferma lì e parte la successiva.

**Dati e sincronizzazione**

1. **Sincronizza da S4Me**: rilegge subito cronologia e cache TMDB e aggiorna il database locale.
2. **Manutenzione**: conteggi, elementi non più in cronologia, aggiornamento dei metadati.
3. **Ripristina elementi nascosti**: rimette tutto in Continua a guardare.
4. **Esporta liste**: tutto, sola watchlist, una collezione o tutte.
5. **Importa liste**: unisci o sostituisci, senza perdere le altre collezioni.
6. **Stato**: versione, schema del database, percorso e versione di S4Me, ultimo errore.

**Guida**

1. **Route per i widget**: le route stabili da copiare nei widget, comprese quelle delle singole collezioni.
2. **Come usare i widget**: cosa mostrano i widget, eleggibilità TMDB e ruolo di S4Me.
3. **Ripresa e cronologia**: dove stanno posizione e ripresa, aggiornamento delle liste, elementi nascosti.
4. **Watchlist e collezioni**: menu contestuale, episodio salvato come serie, export e import JSON.

**Debug**

1. **Log di debug**: scrive in kodi.log i dettagli di route, liste, riproduzione, database e sincronizzazione nel formato `sxme[modulo.funzione:riga]: messaggio`.

## Dati locali

- Database: `special://profile/addon_data/script.sxme.helper/sxme.db`
- Formato JSON: `sxme-helper/lists`, versione `1`

Il database usa SQLite con WAL.

## Widget

Le route stabili sono descritte in [WIDGETS.md](WIDGETS.md). Un widget deve puntare alla route dell'helper, non a un dominio o a un URL S4Me salvato in precedenza.

## Menu contestuale

Su un elemento S4Me è disponibile **SXMe Helper** con:

- Aggiungi alla watchlist
- Aggiungi a una collezione

Su un episodio con serie nota si aggiunge la serie, non la singola puntata.

Gli elementi senza TMDB vengono salvati localmente ma non sono eleggibili per i widget.

## Verifica e pacchetto

```sh
python -m unittest discover -s addons/script.sxme.helper/tests -t addons/script.sxme.helper
python addons/script.sxme.helper/tools/validate.py
python addons/script.sxme.helper/tools/package.py
```

## Licenza

GPL-3.0-or-later. SXMe Helper è un progetto indipendente di Quadro, non affiliato a Stream4Me, al team S4Me o a Kodi/XBMC Foundation.
