# Tecniche di generazione procedurale nei videogiochi

Questa repository raccoglie i tre progetti Python che ho sviluppato per la mia tesi di laurea in Ingegneria Informatica. Ogni progetto affronta una domanda diversa: come si genera un terreno a partire da un numero? Come si dispone un insieme di fiori rispettando le regole del giardino? Come si determina l’azione di un personaggio a partire dai suoi bisogni?

| Progetto | Tecnica | Risultato | Sezione della tesi |
| ---      | ---     | ---       | ---                |
| Generatore di terreno 2D | Rumore di Perlin e funzioni di densità | Una sezione di terreno con biomi e caverne, salvata in `mappa.png` | § 3.6 |
| Giardino procedurale | Wave Function Collapse, *Simple Tiled Model* | Un giardino di 8 × 8 caselle, salvato in `giardino.png` | § 4.5 |
| Tamagotchi del labrador | Simulazione a turni basata su un agente | Una finestra interattiva che mostra lo stato e le azioni del cane | § 5.4 |

## Generatore di terreno 2D

Il programma costruisce un mondo di 128 × 128 caselle, visto di lato come in *Terraria*. A partire da un seed, tre campi di rumore determinano il profilo della superficie, la forma delle caverne e la distribuzione delle zone verdi e montuose. Il programma raggruppa poi le celle vuote adiacenti per individuare le singole grotte. Se una grotta è abbastanza ampia e profonda, ne riempie il fondo con acqua o lava.

Per riprodurre le tre mappe illustrate nella figura 17 della tesi, imposta `SEED` in `genera_mappa.py` prima a `21`, poi a `1` e infine a `999999`. A parità di impostazioni, lo stesso seed ricrea la stessa mappa.

## Giardino procedurale con Wave Function Collapse

Ogni casella del giardino ammette inizialmente cinque specie di fiori. L’algoritmo sceglie una delle caselle con meno opzioni, le assegna un fiore e aggiorna le possibilità rimaste nelle caselle vicine. Una margherita, per esempio, può avere accanto un’altra margherita, una rosa o un dente di leone. Una rosa disposta in diagonale rispetto alla margherita è libera da questo vincolo: le regole si applicano solo alle caselle che condividono un lato.

Per ricreare i due giardini della figura 23, esegui `genera_giardino.py` con `SEED` impostato a `5347` e poi a `181`. Il terminale riporta anche il numero di tentativi e il conteggio dei fiori di ciascuna specie.

## Tamagotchi del labrador

A ogni clic sul pulsante avanza un turno. Il labrador accumula noia dopo 3 turni, fame dopo 5 e stanchezza dopo 10. Il giocatore decide quando far avanzare il tempo e il cane sceglie autonomamente se giocare, mangiare, dormire o restare fermo.

Quando più bisogni coincidono, conta la priorità. Un cane affamato e stanco mangia prima di coricarsi. Se ha già iniziato a dormire, completa i due turni di sonno prima di mangiare. La finestra mostra il turno corrente, i tre stati del cane e lo sprite dell’azione in corso.

## Avvio in locale

I progetti richiedono Python 3 e Pillow. Il generatore di terreno usa anche `perlin-noise` e il Tamagotchi richiede un’installazione di Python con Tkinter. Per installare i pacchetti nell’ambiente Python scelto, esegui:

```bash
python -m pip install Pillow perlin-noise
```

Apri il terminale nella cartella del progetto che vuoi provare. Per il terreno esegui `python genera_mappa.py`, per il giardino `python genera_giardino.py`. Ciascun generatore usa il proprio `tileset.png`. Per il Tamagotchi, esegui lo script Python del progetto mantenendo accanto allo script la cartella `assets` con `sfondo.png` e `labrador.png`.

## Tesi di riferimento

*Tecniche di Generazione Procedurale nei Videogiochi*  
Ajla Mehmedic · Corso di laurea in Ingegneria Informatica · Universitas Mercatorum  
Relatore: Prof. Rocco Pietrini · Anno accademico 2025/2026
