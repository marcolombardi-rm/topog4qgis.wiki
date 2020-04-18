# Benevenuto nel wiki dedicato a topog4qgis!

in questo wiki troverai alcune indicazione per il corretto utilizzo del plug-in che e' solamente a scopo puramente didattico e non sostituisce in alcun modo le procedure ufficiali previste dall'AdE.

1. Installazione del plugin
2. Breve guida all'utilizzo
3. Impostare correttamente il sistema di riferimento catastale

***
## 1. Installazione del plugin

Il consiglio e' quello di installare il plugin dal repository ufficiale di qgis dove troverete la versione stabile del lavoro fin'ora svolto. Trattandosi di un plugin sperimentale questi vanno abilitati alla voce "Impostazioni" cliccando su "Mostra anche i plugin sperimentali". 

[![screen-sperimentale.jpg](https://i.postimg.cc/prNFBw1x/screen-sperimentale.jpg)](https://postimg.cc/1nHXmjQY)

Fatta quest'operazione potete ricercare il plugin alla voce "Tutti".

[![screen-installa.jpg](https://i.postimg.cc/9Qh96Hpn/screen-installa.jpg)](https://postimg.cc/RNgqt827)

A questo punto non vi resta che cliccare su "Installa plugin" e alla fine del processo troverete disponibile il plugin nel menu "Plugins".


***
## 2. Breve guida all'utilizzo

Il mio consiglio, almeno per chi ha poca confidenza con QGIS, e' quello di scaricare questo [file](https://www.dropbox.com/s/vd7gj5mhnocfeaz/catasto-osm-google_qfield.qgs?dl=0) che contiene che la sovrapposizione dei layers WMS "Mappe" "Particelle" "Vestizioni" e "Fabbricati" messi a disposizione dall'AdE con SR EPSG:4258(ETRS89) su foto aeree messe a disposizione da Google Satellite con SR EPSG:3857(WGS84/Pseudo-Mercator). Tutto riproiettato su SR EPSG:4326(WGS84) per una piu' semplice consultazione con il formato di coordinate geografiche che siamo soliti utilizzare quotidianamente.

Una volta caricata la cartografia di base possiamo lanciare **topog4qgis** dal menu plugins. La finestra presenta il classico menu "File" seguito dai menus "Elaborazione" "Calcoli" "Funzioni" "Help".

[![screen-avvio.jpg](https://i.postimg.cc/Zqz7nqSF/screen-avvio.jpg)](https://postimg.cc/K1Qrsx4R)

Iniziamo cliccando su "Nuovo" nel menu "File", si abiliteranno le voci "Importa Libretto" e "Importa EdM". 

Quest'ultima e' utile se vogliamo verificare l'EdM digitale rilasciato dall'AdE; infatti importando un file *.emp vedremo come risultato dell'elaborazione la creazione di tre layers denominati "EdM_contorni" "EdM_vertici" e "EdM_pf". A questo punto e' fondamentale impostare il corretto SR CASSINI-SOLDNER a tutti e tre i layers. Questa operazione e' possibile eseguirla dal menu "Layer" cliccando su "Imposta SR del/i layer". Nel paragrafo vedremo come definire un SR CASSINI SOLDNER.
 
