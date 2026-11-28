La generazione procedurale dei contenuti (*Procedural Content Generation*, PCG) consente di descrivere un ambiente di gioco attraverso le regole che lo producono. La scelta delle regole dipende da ciò che si vuole controllare. Per costruire un paesaggio occorre definire come varia l’altezza del terreno tra punti vicini. Per comporre una mappa a tessere occorre stabilire quali elementi possono condividere un bordo. Nella simulazione di un personaggio, invece, le regole determinano come il suo stato evolve nel tempo e quale azione intraprende a ogni turno.

Questa repository raccoglie i tre progetti Python sviluppati per la tesi di laurea *Tecniche di Generazione Procedurale nei Videogiochi*. Il generatore di terreno e il giardino procedurale mostrano come ottenere configurazioni spaziali riproducibili a partire da un seed, rispettivamente attraverso il rumore di Perlin e la propagazione di vincoli. Il terzo progetto estende il confronto al comportamento di un agente, osservabile turno per turno attraverso una simulazione interattiva.

## Progetti

| Sezione della tesi | Progetto | Metodo | Risultato |
| --- | --- | --- | --- |
| § 3.6 | Terreno e caverne | Rumore di Perlin e funzioni di densità | Mappa 2D di 128 × 128 celle, esportata in `mappa.png` |
| § 4.5 | Giardino procedurale | Wave Function Collapse, *Simple Tiled Model* | Giardino di 8 × 8 celle, esportato in `giardino.png` |
| § 5.4 | Tamagotchi del labrador | Simulazione a turni basata su un agente | Interfaccia grafica che visualizza lo stato e l’azione del cane |

### Terreno e caverne

Tre campi di rumore derivati dallo stesso seed controllano il profilo della superficie, la distribuzione dei biomi e la formazione delle cavità sotterranee. Il generatore raggruppa le celle vuote adiacenti per individuare le singole caverne. In base alla loro estensione e profondità, può riempirne il fondo con acqua o lava. Il risultato è una sezione verticale del mondo, in cui superficie e sottosuolo sono visibili nella stessa immagine.

### Giardino procedurale

Ogni cella ammette inizialmente cinque specie di fiori. L’algoritmo seleziona una delle celle con il minor numero di possibilità, le assegna una specie e propaga i vincoli alle celle che condividono un lato. Una margherita, ad esempio, ammette come vicini un’altra margherita, una rosa o un dente di leone. Se la propagazione lascia una cella priva di opzioni, il generatore riparte da una nuova griglia, fino a un massimo di 100 tentativi.

### Tamagotchi del labrador

Il giocatore fa avanzare il tempo di un turno tramite l’interfaccia Tkinter. Tre contatori regolano fame, stanchezza e noia. Quando più bisogni richiedono un intervento nello stesso turno, l’agente applica un ordine di priorità. Un cane affamato e stanco mangia prima di coricarsi, mentre un cane che ha già iniziato a dormire completa i due turni di riposo. A ogni passo, l’interfaccia aggiorna gli stati e mostra lo sprite corrispondente all’azione eseguita.

## Esecuzione in locale

1. Scaricare il progetto desiderato. In quanto distribuito come archivio ZIP, estrarne il contenuto conservando la struttura delle cartelle e le risorse grafiche.
2. Aprire un terminale nella cartella che contiene lo script Python del progetto. Con Python 3 installato, eseguire il seguente comando per installare le dipendenze dei tre esempi. Il Tamagotchi richiede inoltre che Tkinter sia disponibile nell’installazione di Python.

   ```bash
   python -m pip install Pillow perlin-noise
   ```

3. Avviare l’esempio scelto.

| Progetto | Avvio |
| --- | --- |
| Terreno e caverne | Eseguire `python genera_mappa.py` dalla cartella contenente il relativo `tileset.png`. |
| Giardino procedurale | Eseguire `python genera_giardino.py` dalla cartella contenente il tileset dei fiori. |
| Tamagotchi del labrador | In Visual Studio Code, aprire lo script che definisce la classe `Tamagotchi` e scegliere **Run Python File**. La cartella `assets` deve trovarsi accanto allo script. |

## Riproduzione delle figure della tesi

Per riprodurre ciascun esempio, assegnare uno dei valori indicati alla variabile `SEED` nello script corrispondente ed eseguirlo mantenendo gli altri parametri invariati. Per confrontare più risultati, rinominare l’immagine prodotta prima dell’esecuzione successiva.

| Figura | Script | Valori di `SEED` |
| --- | --- | --- |
| Fig. 17 · Terreno e caverne | `genera_mappa.py` | `21`, `1`, `999999` |
| Fig. 23 · Giardino procedurale | `genera_giardino.py` | `5347`, `181` |

## Riferimento accademico

**Ajla Mehmedic**, *Tecniche di Generazione Procedurale nei Videogiochi*.  
Tesi di laurea in Ingegneria Informatica, Universitas Mercatorum, A.A. 2025/2026.  
Relatore: Prof. Rocco Pietrini.
