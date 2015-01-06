# Welcome to the GraphDB-design-with-D3.JS wiki!

Lo scopo principale di questo lavoro è di fornire uno strumento di progettazione model-driven per basi di dati a grafo.
Questo software si propone di guidare dalla realizzazione del proprio modello concettuale fino alla realizzazione, per ora, di un template che esprima tutte le caratteristiche della base di dati a grafo che si andrà a generare.

## First Step
### Creazione di un modello ER.
Il primo passo è realizzare il proprio modello concettuale. Utilizzando l' editor messo a disposizione si possono ricreare i propri schemi. L' unico neo è l' inserimento delle cardinalità che si inseriscono a mano. Questo può portare a inviare per sbaglio modelli con cardinalità errate (del tipo "aaaaa" etc ).

Una volta creato il modello desiderato si inoltra premendo il bottone "Send ER".


## Second Step
### Oriented ER
Il sistema fornisce al front-end un file in formato json in cui ci sono tutte le info relative alla struttura dello schema da visualizzare.
In questa fase viene visualizzato il modello ER orientato. Le relazioni vengono eliminate e sostituite con archi pesati mono o bidirezionali. 
Questa trasformazione viene eseguita seguendo chiare e semplici regole che non lasciano spazio ad errori o ambiguità.
Da questo passaggio in poi si fa forte uso della libreria D3.JS e in particolare del metodo d3.layout.force. [vedi d3.layout.force()](https://github.com/mbostock/d3/wiki/Force-Layout)

    var force = d3.layout.force()
    .size([width, height])
    .charge(-4800)  // se per grafi piu grandi all inizio si sovrappongono i nodi aumenta questo valore ancora
    .linkDistance(function(l) { return l.target.type==="erd.normal" || l.target.type==="erd.key" ? distance*0.4 :  distance*1.3;})
    .on("tick", tick); 


## Third Step
### Partioning Oriented ER
Il sistema fornisce al front-end un file in formato json in cui ci sono tutte le info relative alla struttura dello schema da visualizzare e al partizionamento suggerito delle entità concettuali.

Un esempio di codice json passato allo script è quello sotto riportato:

    schema={
    "nodes":[

    {"type":"erd.WeakEntity","text":"Comment","width":100,"id":0},
    {"type":"erd.Entity","text":"External link","width":100,"id":1},
    {"type":"erd.Entity","text":"User","width":100,"id":2},
    {"type":"erd.Entity","text":"Blog","width":100,"id":3},
    {"type":"erd.key","text":"Cid","width":50,"id":4},
    {"type":"erd.key","text":"Eid","width":50,"id":5},
    {"type":"erd.key","text":"Uid","width":50,"id":6},
    {"type":"erd.key","text":"Bid","width":50,"id":7},
    {"type":"erd.key","text":"CTid","width":50,"id":8},
    {"type":"erd.normal","text":"date","width":50,"id":9},
    {"type":"erd.normal","text":"msg","width":50,"id":10},
    {"type":"erd.normal","text":"Uname","width":50,"id":11},
    {"type":"erd.normal","text":"Bname","width":50,"id":12},
    {"type":"erd.normal","text":"description","width":50,"id":13},
    {"type":"erd.Entity","text":"Category","width":100,"id":14}
    ],
    "links":[
    {"type":"link","source":0,"target":4,"kind":"no-arrow", "labels":[],"group":0},
    {"type":"link","source":0,"target":10,"kind":"no-arrow", "labels":[],"group":0},
    {"type":"link","source":0,"target":9,"kind":"no-arrow", "labels":[],"group":0},
    {"type":"link","source":1,"target":5,"kind":"no-arrow", "labels":[],"group":0},
    {"type":"link","source":2,"target":6,"kind":"no-arrow","labels":[],"group":0},
    {"type":"link","source":2,"target":11,"kind":"no-arrow","labels":[],"group":0},
    {"type":"link","source":3,"target":7,"kind":"no-arrow" ,"labels":[],"group":0},
    {"type":"link","source":3,"target":12,"kind":"no-arrow","labels":[],"group":0},
    {"type":"link","source":14,"target":8,"kind":"no-arrow","labels":[],"group":0},
    {"type":"link","source":14,"target":13,"kind":"no-arrow" ,"labels":[],"group":0},
    {"type":"link","source":0,"target":1,"kind":"no-arrow","labels":["contains:0"],"group":1},
    {"type":"link","source":0,"target":2,"kind":"end-arrow","labels":["post:1"],"group":0},
    {"type":"link_2","source":0,"target":2,"kind":"no-arrow","labels":["tag:2"],"group":0},
    {"type":"link","source":0,"target":3,"kind":"no-arrow","labels":["publish:1"],"group":0},
    {"type":"link","source":0,"target":9,"kind":"no-arrow","labels":[],"group":0},
    {"type":"link","source":2,"target":3,"kind":"no-arrow","labels":["follower:2"],"group":0},
    {"type":"link_2","source":3,"target":2,"kind":"end-arrow","labels":["admin:1"],"group":0},
    {"type":"link","source":3,"target":14,"kind":"end-arrow","labels":["about:1"],"group":1}
    ]
    }

Cliccando sui link è possibile selezionarli o deselezionarli e questo permette di raggruppare entità connesse in un unico nodo. E' possibile in questo modo creare gruppi di due o più entità. 

    link.enter().append("path")
    .attr("class", "link ")
    .style("marker-end",  function(d) { return "url(#" + d.kind + ")"; })
    .on("dblclick", dbclickLink)
    .on("click", onclickLink);


 


