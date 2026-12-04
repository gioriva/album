# Album di Linea di Volo

Archivio fotografico servito via GitHub Pages per **Linea di Volo**, la sezione di fotografia aerea di gioriva.me (fino a novembre 2026 si chiamava Above Ground).

Indirizzo pubblico delle immagini: `https://gioriva.github.io/album/drone/<album>/<file>`

## Struttura
Una cartella per album, file `slug-NN.jpg` numerati in sequenza. La cartella si chiama come lo slug usato nel sito.

Le foto sono ridimensionate a 1400px sul lato lungo, JPEG qualità 82, con l'orientamento EXIF già applicato.

## Note
- Il nome della cartella è rimasto `drone` anche dopo il cambio di nome del sito: cambiarlo spezzerebbe tutti i collegamenti alle immagini.
- Caricando dall'interfaccia web di GitHub si possono selezionare al massimo 99 file alla volta. Il limite non vale caricando via git.
- L'elenco degli album e delle singole foto sta in `lineadivolo/photos_data.js` nel repository del sito: aggiungere file qui non basta, va aggiornato anche quello.
