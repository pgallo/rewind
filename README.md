# Rewind

Gioco a bivi per aiutare i ragazzi a capire come le scelte sui social li portano dentro le spirali di un algoritmo tossico, e quali strade scegliere per uscirne. L'obiettivo finale è un'app Android; questo repository contiene il primo prototipo web, giocabile dal telefono.

## Il prototipo

**Gioca subito:** [pgallo.github.io/rewind](https://pgallo.github.io/rewind/) (si apre anche dal telefono).

`prototipo/index.html` è una pagina unica, senza dipendenze da installare. Per provarla basta aprirla in un browser, oppure servirla con un server statico:

```sh
python3 -m http.server -d prototipo 8000
# poi apri http://localhost:8000
```

Leo, 15 anni, vive una settimana in 6 scene con 3 scelte ciascuna. In alto c'è il suo feed, che diventa più cupo man mano che cresce la tossicità. Ci sono 3 finali (Dentro la spirale, Sul bordo, Fuori dall'algoritmo) e alla fine si può riavvolgere la settimana e ripartire da qualsiasi scena.

## Il modello causale

Il gioco usa un piccolo modello causale strutturale, scritto a mano nella funzione `step()`:

- **Scelta** agisce su Tempo online, Varietà del feed, Tossicità, Sonno e Amici.
- **Tempo** aumenta la Tossicità e riduce Sonno e Amici.
- **Varietà** riduce la Tossicità.
- **Sonno**, **Amici** e **Tossicità** determinano l'**Umore**.
- **Umore** basso fa aumentare il Tempo alla scena successiva: è il ciclo che crea la spirale.

Dopo ogni scelta il grafo mostra quali frecce hanno spinto verso il meglio (blu) o verso la spirale (rosso). Il controfattuale ricalcola la stessa scena, dallo stesso stato, con le altre scelte: è l'intervento do(scelta) del modello.

## Ipotesi ancora da validare

- Pubblico dai 13 ai 17 anni, lingua italiana.
- Spirale di tipo "manosphere" e rabbia; altre spirali (corpo, ansia, complotti) da valutare.
- I pesi del modello sono didattici, non stimati da dati reali: servono a mostrare il meccanismo, non a fare previsioni.
- Nessun dato personale raccolto; i progressi restano nel browser (localStorage).
- Tutti i contenuti del feed sono inventati.
