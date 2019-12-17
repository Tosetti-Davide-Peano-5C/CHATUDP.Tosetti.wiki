# CLIENT

Il lato client è composto da 3 classi:
* CLIENTUDP ----> classe principale la quale esegue il progetto;

**_In questa classe principalmente avviene la connessione del client con il server._**



* SENDclient ----> classe che comprende un UDP SOCKET e che ha il compito di inviare i messaggi;

**_Questa classe ha il compito di impacchettare il messaggio che si vuole mandare e successivamente di mandarlo._**



* RECEIVEclient ----> classe che comprende un UDP SOCKET e che ha il compito di ricevere e leggere i messaggi;
 Questa classe ha il compito di ricevere il messaggio impacchettato e deve essere in grado di poterlo leggere in maniera adeguata.


Nel client ho utilizzato un DatagramSocket che è una tipologia di socket che utilizza una connessione basata sul protocollo UDP. Ciò significa che l’invio dei dati avviene mediante il trasferimento di piccoli datagrammi, senza garantire il corretto ordine d’arrivo e la correttezza dell’informazione. Il client e il server non instaurano una vera a propria connessione, ma il client comunica direttamente con il server, quando vuole.

Con DatagramSocket nomeSocket = new DatagramSocket() si crea un socket per l'invio dei messaggi.

# MODIFICHE 

Dopo le richieste di modifica da parte del professore, al codice ho dovuto apportare delle modifiche.
In particolare ho dovuto inserire l'opportunità di inserimento di un USERNAME

Inoltre ho cercato di semplificare l'utilizzo del codice attraverso l'implementazione di una GUI.