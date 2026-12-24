# IPTV Max — Download

Player IPTV in stile Netflix per Fire TV, Android TV e Windows. Questo repo contiene solo i file da scaricare: il codice è privato.

> L'app non include contenuti: serve un abbonamento a un provider IPTV compatibile Xtream Codes (o una lista M3U).

## Quale file scaricare

Ogni [release](../../releases/latest) contiene i file aggiornati; i link diretti puntano sempre all'ultima versione.

| Dispositivo | File |
|---|---|
| Fire TV / Android TV | [`iptvmax.apk`](https://github.com/tommy052201/iptv-max-releases/releases/latest/download/iptvmax.apk) |
| Fire TV con **Vega OS** (es. Fire TV Stick 4K Select) | [`iptvmax-vega-aarch64.vpkg`](https://github.com/tommy052201/iptv-max-releases/releases/latest/download/iptvmax-vega-aarch64.vpkg) |
| Windows (serve [VLC 64-bit](https://www.videolan.org)) | [`IPTVMax.msi`](https://github.com/tommy052201/iptv-max-releases/releases/latest/download/IPTVMax.msi) |

Non sai quale hai? Se la Fire TV ti fa installare app da Downloader usa l'APK; se non permette APK (Fire TV Stick 4K Select e simili) usa il `.vpkg`.

## Installare su Fire TV / Android TV (APK)

1. Installa **Downloader** dall'Amazon Appstore.
2. Aprilo e inserisci il codice **`7180422`** (scarica sempre l'ultima versione).
3. Conferma. La prima volta Fire OS chiede di consentire *Installa app sconosciute* a Downloader.

Gli aggiornamenti successivi arrivano dall'app con un avviso.

## Installare su Fire TV con Vega OS (.vpkg)

Vega non usa APK né Downloader: il `.vpkg` si installa dal PC con **[Vega Sideloader](https://github.com/tommy052201/vega-sideloader-releases)** (app Windows, prepara da sola tutto il necessario).

1. Sulla TV: *Impostazioni → La mia Fire TV → Opzioni sviluppatore* → **Developer Mode** acceso e **Connection Mode = TCP/IP**.
2. Sul PC installa Vega Sideloader dalla sua pagina e aprilo.
3. Scegli la tua Fire TV, incolla il link del `.vpkg` qui sopra (oppure scegli il file scaricato) e premi **Installa**.

Per aggiornare ripeti il passo 3 con il `.vpkg` nuovo: account, lista e preferiti restano. L'app avvisa quando esce una versione nuova ma non si aggiorna da sola.

## Windows

Installa [VLC 64-bit](https://www.videolan.org), poi scarica ed esegui [`IPTVMax.msi`](https://github.com/tommy052201/iptv-max-releases/releases/latest/download/IPTVMax.msi). L'app si aggiorna da sola quando la chiudi.

## Cosa fa

Film, serie e TV in diretta con guida programmi, multiscreen, ricerca, La mia lista, "Continua a guardare". Puoi aggiungere la lista dal telefono inquadrando il QR sulla TV (Xtream Codes, link M3U o file M3U, cifrato end-to-end).
