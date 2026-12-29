# WindRose Logger: firmware

Firmware del datalogger [WindRose](https://windroses.world): riceve via radio una stazione Davis Vantage (Europa, 868 MHz) e invia le letture a WindRose tramite Wi-Fi.

## Installare e aggiornare

Usa l'app **Windrose Diagnostica** (dalla versione 1.4.0): collega il datalogger con un cavo dati USB-C e apri la pagina *Firmware*. L'app legge la versione sulla scheda, la confronta con questa repository, mostra le novità e aggiorna.

Nome della rete Wi-Fi, password e chiave della stazione si inseriscono nell'app, che li scrive nella memoria della scheda. Nel firmware pubblicato qui non c'è nessun dato personale, e un aggiornamento non cancella la configurazione.

## Accendere e spegnere (dalla 1.1.0)

- **Spegnere:** tieni premuto USER per 5 secondi, finché il LED resta acceso fisso, poi lascia.
- **Accendere:** tieni premuto USER per 2 secondi, finché il LED si accende. Wi-Fi e stazione si ricollegano da soli.

Da spento il datalogger non compare fra le porte USB del computer: accendilo prima di aprire l'app.

## Dati sulla microSD (dalla 1.1.0)

Con una scheda FAT32 o exFAT il datalogger scrive nella cartella `WindRose`, senza toccare gli altri file. Non formatta e non cancella mai nulla.

- `AAAA-MM-letture.csv`: una riga al minuto.
- `AAAA-MM-archivio.csv`: una riga ogni 15 minuti con medie, minimi e massimi.

Unità: °C, km/h, mm. Serve l'ora, presa dalla rete all'accensione: finché non arriva non si scrive nulla. Spegni il datalogger prima di estrarre la scheda.

## Leggere la microSD dal computer (dalla 1.2.0)

Collega il cavo USB e premi USER due volte, con due pressioni brevi. Dopo qualche secondo compare il disco «WindRose Logger microSD», in sola lettura. La velocità è di circa 0,7 MB al secondo: per molti dati conviene un lettore di schede.

Per finire usa «Espelli» sul computer, oppure premi di nuovo USER due volte. Finché il disco è aperto, l'app Windrose Diagnostica non vede il datalogger. La ricezione e gli invii continuano. Le righe da salvare aspettano in memoria e si scrivono alla chiusura: al massimo due ore circa, e si perdono se manca la corrente. Se il computer segnala errori di lettura, chiudi il disco e riaprilo.

## Licenze

Il firmware usa [SdFat](https://github.com/greiman/SdFat) di Bill Greiman (licenza MIT, testo in `LICENSES`) e Arduino core per ESP32 di Espressif (LGPL 2.1).

## Contenuto

- `manifest.json`: versione corrente, con indirizzo, dimensione e SHA-256 di ogni file.
- `bin/`: i file da scrivere sulla scheda (ESP32-S3, 8 MB di flash).

Ogni versione è un commit con titolo `vX.Y.Z: titolo`; il testo del commit è la nota di rilascio mostrata nell'app.
