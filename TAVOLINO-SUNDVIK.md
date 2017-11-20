# MODELLAZIONE TAVOLINO SUNDVIK
### Ho iniziato la modellazione del mio tavolo per bambini  posizionando le immagini di riferimento fornite dal  catalogo Ikea.
Secondo passo è stata la modellazione dei diversi componenti dei quali ho deciso di approfondirne solo alcuni: 111451,109572,109049 ,121121.
## MODELLAZIONE 111451
L’elemento di partenza è stata un’elica alla quale ho attribuito il valore del raggio(iniziale e finale)e il numero di avvitamenti che volevo ottenere nella  vite. Successivamente l’ho estrusa e ho deciso la larghezza della polilinea  passando  in EDITABLE POLY .Dopo di che ho collegato il primo e l’ultimo edge dell’elica  con i rispettivi edge inferiore e superiore  con il comando BRIDGE e ho nuovamente selezionato l’interno border collegandolo con BRIDGE. Passo successivo è stato evidenziare i poligoni che creano la curvatura attribuendogli lo spessore con il comando  BEVEL. Per concludere la modellazione di questo componente ho selezionato il bordo superiore e inferiore allineandoli con la linea Z e ho chiuso l’elemento con CAP inserendo gli opportuni loop.
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/7.PNG)

## MODELLAZIONE  109572,109049
La realizzazione di queste due viti è stata divisa in due momenti: uno per il corpo inferiore caratterizzato dal filetto e uno per la parte superiore caratterizzata invece da una testa tonda a croce.
* Per il corpo inferiore ho seguito lo stesso procedimento messo in atto per il componente precedente con la sola differenza che i raggi assegnati all’elica  posseggono due valori diversi in modo da ottenere una forma a cono.
 Per terminare la modellazione  ho sfruttato sia il comando MIRROR che RUOTA per ottenere la croce. A questo punto l’ultimo passo è stato unire i due corpi (ATTACH).
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/9.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/10.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/21.PNG)
* Per la testa invece , ho iniziato con una sfera a 8 segmenti e passando alla modalità EDIT POLY ho eliminato gli edge in eccesso (ovvero non quelli ortogonali) e ho eliminato  la parte inferiore ottenendo così una semisfera. Ho inoltre modificato la curvatura variando la posizione dei vertici e ho applicato il TURBOSMOOTH .Per ottenere la croce,  tratto distintivo della vite, ho creato un parallelepipedo dalle misure  giuste  che ho allineato al box con il comando ALIGN. Prima di proseguire sono passata ad EDITABLE POLY  e successivamente a COUMPOUND OBJECT . Ho selezionato la semisfera e cliccato su PROBOLEAN e poi su START PICK evidenziando il box. Dopo aver ottenuto la cavità ho aggiunto un loop centrale eliminando  metà dell’oggetto  e ho ripetuto l’azione fino all’ottenimento di un quarto di testa. Per avere una maggiore precisione ho usato il comando MIRROR  impostando  il THERESHOLD  a 0,01cm. Per terminare la modellazione  ho sfruttato sia il comando MIRROR che RUOTA per ottenere la croce.
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/2.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/1.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/3.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/13.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/14.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/15.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/20.PNG)
A questo punto l’ultimo passo è stato unire i due corpi (ATTACH).
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/30.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/31.PNG)

## MODELLAZIONE 110308
Ho realizzato un piano e con SHIFT+ MOVE ho seguito l’andamento dell’oggetto. Per ottenere i fori che consentono l’avvitamento delle viti  ho collegato 5 vertici ( 4 superiori e 1 centrale nella zona in cui li voglio posizionare ) e dopo aver selezionato quello centrale ho utilizzato il comando CHAMFER  ottenendo un poligono che avrà le dimensioni volute. Ripeto l’operazione per tutti i fori e infine ho elimino i poligoni ottenuti. La modellazione è terminata con il comando SHELL per dare spessore all’oggetto.
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/23.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/24.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/25.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/26.PNG)
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/22.PNG)
## MODELLAZIONE COMPONENTI PRINCIPALI TAVOLO
Essi possono essere ricondotti a dei semplici parallelepipedi e la spigolatura si ottiene con l’utilizzo di SWIFTLOOP .La dimensione ovviamente l’ho ricavata dalle foto di riferimento.
Per quanto riguarda invece la realizzazione dei fori per le viti e gli altri componenti ho seguito il procedimento utilizzato nel componente 110308.
![](https://github.com/SilviaGenovese/labmod17_ex2/blob/master/img/tutorial/32.PNG)

