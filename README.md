# WindRose Logger: firmware

Firmware del datalogger [WindRose](https://windroses.world): riceve via radio una stazione Davis Vantage (Europa, 868 MHz) e invia le letture a WindRose tramite Wi-Fi.

## Installare e aggiornare

Usa l'app **Windrose Diagnostica** (dalla versione 1.4.0): collega il datalogger con un cavo dati USB-C e apri la pagina *Firmware*. L'app legge la versione sulla scheda, la confronta con questa repository, mostra le novità e aggiorna.

Nome della rete Wi-Fi, password e chiave della stazione si inseriscono nell'app, che li scrive nella memoria della scheda. Nel firmware pubblicato qui non c'è nessun dato personale, e un aggiornamento non cancella la configurazione.

## Contenuto

- `manifest.json`: versione corrente, con indirizzo, dimensione e SHA-256 di ogni file.
- `bin/`: i file da scrivere sulla scheda (ESP32-S3, 8 MB di flash).

Ogni versione è un commit con titolo `vX.Y.Z: titolo`; il testo del commit è la nota di rilascio mostrata nell'app.
