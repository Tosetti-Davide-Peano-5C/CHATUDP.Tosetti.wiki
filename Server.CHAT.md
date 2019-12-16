# SERVER

Il lato server è composto da 3 classi:

* UDPecho ----> in questa classe viene creato un DatagramPacket contenente un buffer per la ricezione dei messaggi.
* SERVERudp ----> in questa classe viene istanziato un thread contente il funzionamento del server e lo si avvia.
* Messaggi ----> questa classe è stata utilizzata per il salvaggio dei messaggi inviati.


Il compito del server è quello di stare in ascolto per ricevere i messaggi dei client che intendono connettersi e inviare ogni messaggi a tutti i client connessi al server.
Per mettersi in ascolto, il server deve creare un DatagramSocket con all'interno una porta per mettersi in ascolto.
Si crea un DatagramPacket per con all'interno un buffer per la ricezione dei datagrammi. 

# MODIFICHE

Dopo le modifiche dettate dal prof ho aggiunto al mio codice e al lato server la classe MESSAGGI.
In questa classe infatti è possibile salvare gli ultimi dieci messaggi con relativo indirizzo IP del client che ha inviato il messaggio. 
I messaggi vengono selvati attraverso un arraylist.
