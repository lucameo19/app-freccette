# app-freccette

Segnapunti per freccette da usare con un bersaglio vero, su telefono o computer.

- **Modalità:** 501 / 301 / 701 (con chiusura su doppia e suggerimenti di chiusura), Cricket, Giro dell'orologio, Sfida a punteggio.
- **Giocatori:** da 1 a 8, umani e CPU (Facile, Medio, Difficile, Professionista).
- **Inserimento dei tiri:** tocco sul bersaglio disegnato, tastierino, totale del turno, oppure **videocamera** (prototipo).

## Videocamera (prototipo)

1. Metti il telefono fermo davanti al bersaglio e apri la scheda *Videocamera*.
2. Taratura automatica: l'app trova da sola il bersaglio (anelli rossi e verdi, con il 20 in alto) e la rifà se il telefono si sposta. Se non ci riesce c'è la *Taratura manuale*: tocchi i 4 punti in cui il centro dei settori 20, 6, 3 e 11 incontra il bordo esterno della doppia.
3. Tira: l'app confronta i fotogrammi, trova la freccetta nuova e la segna. A fine turno aspetta che il bersaglio torni vuoto.

Se sbaglia: *Annulla* e tocca il punto giusto sul bersaglio disegnato. La videocamera funziona solo da un indirizzo `https://` (per esempio GitHub Pages), non dentro claude.ai.

## Telefono come videocamera, PC come schermo

1. Sul PC apri la scheda *Videocamera* e premi **Collega il telefono**.
2. Inquadra il codice QR con la fotocamera del telefono. In alternativa sul telefono apri la scheda *Videocamera*, scrivi il codice e premi **Collega**. Puoi collegare anche un secondo telefono: le due letture vengono unite.
3. La taratura sul telefono parte da sola; gioca guardando il PC: i tiri letti dal telefono arrivano sul PC, che tiene la partita (anche contro la CPU).

Il collegamento usa [PeerJS](https://peerjs.com) (incluso in `peerjs.min.js`, licenza MIT) e il suo server pubblico gratuito per mettere in contatto i due dispositivi. Telefono e PC devono essere online; passano solo i tiri, non il video.

## Avvio in locale

È un solo file: apri `index.html` nel browser. Per la videocamera serve `https://` oppure `http://localhost`:

```bash
python3 -m http.server 8000
```

## Senza premere niente

- Il PC mostra un codice QR: inquadrandolo con il telefono l'app si apre e si collega da sola.
- La videocamera cerca il bersaglio, lo aggancia e ogni pochi secondi controlla di essere ancora centrata; se il telefono si sposta si corregge da sola quando il bersaglio è vuoto.
- L'app ricorda se il dispositivo è il PC o la videocamera e alla riapertura riparte da sola.

Il codice QR è disegnato da [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (`qrcode.js`, licenza MIT).
