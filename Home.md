# Welcome to the GraphDB-design-with-D3.JS wiki!

Lo scopo principale di questo lavoro è di fornire uno strumento di progettazione model-driven per basi di dati a grafo.
Questo software si propone di guidare dalla realizzazione del proprio modello concettuale fino alla realizzazione, per ora, di un template che esprima tutte le caratteristiche della base di dati a grafo che si andrà a generare.

## First Step
### Creazione di un modello ER.
Il primo passo è realizzare il proprio modello concettuale. Utilizzando l' editor messo a disposizione si possono ricreare i propri schemi. L' unico neo è l' inserimento delle cardinalità che si inseriscono a mano. Questo può portare a inviare per sbaglio modelli con cardinalità errate (del tipo "aaaaa" etc ).

Una volta creato il modello desiderato si inoltra premendo il bottone "Send ER".


## Second Step
### Oriented ER
In questa fase viene visualizzato il modello ER orientato. Le relazioni vengono eliminate e sostituite con archi pesati mono o bidirezionali. 
Questa trasformazione viene eseguita seguendo chiare e semplici regole che non lasciano spazio ad errori o ambiguità.
Da questo passaggio in poi si fa forte uso della libreria D3.JSe in particolare del metodo d3.layout.force. [vedi d3.layout.force()](https://github.com/mbostock/d3/wiki/Force-Layout)

    var force = d3.layout.force()
    .size([width, height])
    .charge(-4800)  // se per grafi piu grandi all inizio si sovrappongono i nodi aumenta questo valore ancora fino            a raggiungere il risultato voluto
    .linkDistance(function(l) { return l.target.type==="erd.normal" || l.target.type==="erd.key" ? distance*0.4 :  distance*1.3;})
    .on("tick", tick); 





