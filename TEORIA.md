# PROTOCOLLO UDP

Il protocollo UDP è un protocollo orientato allo scambio di messaggi denominati datagram. Questo protocollo è considerabile non affidabile, in quanto non vengono garantiti le ricezione dei datagram.

Questo protocollo, inoltre, è considerato molto efficiente se utilizzato in quelle condizioni in cui ci si può permettere la perdita di dati. Questo fattore consente di gestire con relativa semplicità la comunicazione tra molteplici dispositivi.

Per iniziare la comunicazione UDP, oltre all' indirizzo IP del dispositivo destinatario è necessario conoscere il numero di porta del processo che corrisponde alla richiesta.

# CLIENT

Il dispositivo CLIENT, che può essere un semplice computer, invia una richiesta a un SERVER di cui conosce l' indirizzo IP e il numero di porta del servizio desiderato e dal quale si aspetta di ricevere una risposta.

# SERVER

Il dispositivo SERVER ha il compito di ospitare un processo, solitamente denominato servizio che, su una porta avente un numero noto, resta costantemente in attesa di ricevere delle richieste alle quali risponde inviando dati al computer o al dispositivo che ha effettuato la richiesta stessa.

# SOCKET 

Un socket è un oggetto software che permette l'invio e la ricezione di dati, tra host remoti (tramite una rete) o tra processi locali (Inter-Process Communication). Più precisamente, il concetto di socket si basa sul modello Input/Output su file di Unix, quindi sulle operazioni di open, read, write e close; l'utilizzo, infatti, avviene secondo le stesse modalità, aggiungendo i parametri utili alla comunicazione, quali indirizzi, numeri di porta e protocolli.

Socket locali e remoti in comunicazione formano una coppia (pair), composta da indirizzo e porta di client e server; tra di loro c'è una connessione logica. Solitamente i sistemi operativi forniscono delle API per permettere alle applicazioni di controllare e utilizzare i socket di rete. Inoltre,la funzione dei socket è quella di indirizzamento dei processi.

# DATAGRAMSOCKET
Per realizzare un socket di tipo Datagram, si devono sviluppare le seguenti istruzioni:

* Il client crea il socket.
* Il server crea il socket in attesa di ricevere informazioni da altre macchine.
* Il client invia le richieste.
* Il server riceve i dati, li elabora e risponde con le informazioni richieste.
* Il client riceve i dati e chiude il socket.
Nella programmazione in Java si utilizza la classe Java DatagramSocket.

# DATAGRAMPACKET

Un DatagramPacket è un messaggio che può essere inviato o ricevuto. Se invii più pacchetti, potrebbe arrivare in qualsiasi ordine. Inoltre, la consegna dei pacchetti non è garantita.







