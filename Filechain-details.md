**INTRODUZIONE**

Con il [progetto](https://github.com/anesemarco/e-scape-poli/projects/1) Filechain, si vogliono simulare le dinamiche della blockchain, componente fondamentale della valuta bitcoin e delle altre [cryptocurrencies](https://www.youtube.com/watch?v=bBC-nXj3Ng4). Inoltre, si vuole dare vita a un sistema di gestione e trasferimento dei file alternativo, basato sulla decentralizzazione dell'informazione.

Una [blockchain](https://it.wikipedia.org/wiki/Blockchain) è "una lista in continua crescita di record, chiamati _blocks_, che sono collegati tra loro e resi sicuri medianti l'uso della crittografia". Per semplicità, come primo approccio alla simulazione, si è scelto di mettere in secondo piano il ruolo della crittografia.

L'intera simulazione si svolgerà in locale: diverse directory, che chiameremo _nodi_, simuleranno le macchine connesse a una rete. È già disponibile una prima versione del [setup](https://github.com/anesemarco/e-scape-poli/tree/master/projects/filechain/download), che ha lo scopo "preparare il terreno" per la simulazione, creando una serie di directory e di file utili all'esecuzione della stessa. Tra i file è compreso il sorgente che permetterà di eseguire la simulazione vera e propria (che è il cuore del progetto, e deve essere ancora discusso e scritto). Il file di testo [printable.txt](https://github.com/anesemarco/e-scape-poli/blob/master/projects/filechain/download/printable.txt), fondamentale in fase di installazione, conterrà una versione "stampabile" del suddetto sorgente. Per creare questa versione stampabile si userà il programma [printable.c](https://github.com/anesemarco/e-scape-poli/blob/master/projects/filechain/printable.c). 

Per poter testare il setup, il file printable.txt è stato riempito con il codice di un [altro progetto](https://github.com/anesemarco/e-scape-poli/tree/master/projects/gameoflife), che non ha nulla a che fare con Filechain. Quando il codice della Filechain sarà anche solo abbozzato, si faranno le opportune sostituzioni.

**SETUP**

Il setup crea le seguenti directory, a partire dalla directory in cui si trova:
* ./simulation/matrix/node-1
* ./simulation/matrix/node-2
* ./simulation/matrix/node-3
* ./simulation/matrix/node-4
* ./simulation/matrix/node-5

All'interno di ogni nodo il programma crea i seguenti file:
* filechain.c
* status.bin
* ledger.ldg

**_filechain.c_**, come già accennato, conterrà il sorgente che permetterà di eseguire la simulazione vera e propria.
**_status.bin_** è un file binario di status (conterrà informazioni relative allo stato del nodo in cui si trova - _on_ / _off_ / _ready_ / _working_...). **_ledger.ldg_** è un file di testo che avrà il ruolo di registro, dove tenere traccia di tutte le operazioni che vengono eseguite da _filechain.c_.

Tra i sottoprogrammi del setup, _createDir_ crea le directory, _createLedger_ crea i registri, _createStatus_ crea i file di stato e _createSim_ crea i file sorgente.

Seguiranno maggiori informazioni...
