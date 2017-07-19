# Primi passi

Prebackup permette di scansionare delle "istantanee" delle directory
scelte, e confrontarle tra di loro. Un'istantanea contiene soltanto
le informazioni sulle dimensioni di ogni directory e sottodirectory,
e il suo scopo è tenere traccia della dimensione totale dei dati di
cui si vuole eseguire il backup, confrontandola nel tempo per controllare
la selezione di directory che si vogliono facciano parte del backup.

La prima operazione da fare è selezionare le directory principali, o
"radici", di cui si vuole calcolare la dimensione:

[[images/it/img01.png|Selezione delle directory principali]]

Nell'esempio sono state selezionate tre directory, `/etc`, `/var/lib`
e `/home/michele`:

[[images/it/img02.png|Selezione delle directory principali]]

Ora è possibile creare un'istantanea delle directory principali:

[[images/it/img03.png|Creare una nuova istantanea]]

L'operazione richiederà un certo tempo. Alla fine si otterrà un risultato
di questo tipo:

[[images/it/img04.png|Finestra principale]]

Nel riquadro "istantanea attuale" è mostrato il riepilogo dell'istantanea
(data e dimensione totale). Nella vista ad albero si possono vedere le
varie dimensioni calcolate per ogni directory e sottodirectory.
La colonna "dim. file" mostra solo la dimensione dei file contenuti in
un dato livello di una directory, senza le sottodirectory, mentre
"dim. totale" è, foirse più interessante, la dimensione totale incluse tutte
le sottodirectory (si ignori per ora la colonna "differenza"). Qui la
vista ad albero è ordinata per dimensione totale in ordine decrescente;
è possibile cliccare sulle intestazioni di colonna per ordinare la
vista nel modo preferito.

Si noti l'icona di avviso
[[https://github.com/malessandrini/prebackup/blob/master/prebackup/res/Dialog-warning.png]]
nella colonna "stato" (le icone possono apparire diverse a seconda del
tema del proprio desktop): significa che non è stato possibile esaminare
alcune directory, probabilmente per la mancanza di permessi di root.
Passare il mouse sopra l'icona per averne una descrizione.

Dallo stesso menu si può salvare l'istantanea o caricarne una salvata
in precedenza. Tipicamente le istantanee sono salvate in
`~/.config/prebackup/`.


# Escludere delle directory dal calcolo delle dimensioni

Se si esegue un backup di intere directory come nell'esempio, si finisce
facilmente con un backup molto grande che include molti file non
necessari (si ricordi che questo non è un programma di backup! Quanto
detto si riferisce al programma di backup vero e proprio eseguito
dall'utente in un'altra sede). Quindi è molto probabile che si vogliano
escludere alcune directory dal calcolo della dimensione totale
(e successivamente dal backup).

Attualmente Prebackup ignora una directory (e tutte le sue sottodirectory)
se questa contiene un file chiamato esattamente `_nobackup_`. Può essere vuoto,
ma deve essere un file e non una sottodirectory. In futuro questo potrebbe
diventare configurabile, ma per adesso è sufficiente creare un tale file
per etichettare una directory come esclusa dal conteggio.

Per vedere i cambiamenti dopo aver escluso una o più directory con
tale metodo, si può riscansionare una nuova istantanea e verificare
cosa è cambiato nei percorsi rilevanti.
Le directory escluse sono identificate dall'icona
[[https://github.com/malessandrini/prebackup/blob/master/prebackup/res/Edit-delete.png]]
(o simile) nella colonna "stato".

Si noti che il programma di backup vero e proprio potrebbe o
non potrebbe supportare tale metodo per escludere delle directory.
In caso negativo è possibile usare il menu "Genera" per creare un file
con l'elenco delle directory da escludere, calcolato dall'istantanea
attuale in memoria, da fornire al programma di backup.


# Confrontare due istantanee

Si può confrontare l'istantanea attuale (appena creata o caricata da
una già salvata) con una precedente. A tale scopo, aprire una seconda
istantanea per il confronto:

[[images/it/img05.png|Confronta istantanea]]

La finestra principale apparirà come segue:

[[images/it/img06.png|Finestra principale]]

Il riquadro "istantanea attuale" riporta la differenza totale con la
seconda istantanea, i cui dati sono visibili nel riquadro "istantanea
di confronto".
Le differenze nelle dimensioni delle singole directory sono elencate
nella colonna "differenza" della vista ad albero. Può essere utile
ordinare la lista per "differenza" per identificare i percorsi con
incrementi anomali e raffinare l'insieme delle directory da escludere,
per evitare che i dati di backup crescano in maniera non controllata.

