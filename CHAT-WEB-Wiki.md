Java Servlet + Web Socket Chat room

## TEORIA
La servlet viene utilizzata per generare una pagina HTML mentre il Web Socket permette l'aggiornamento dei messaggi (l'intera chat) sia in arrivo che in invio al server. 
La pagina HTML che si crea è dinamica ovvero cambia a secondo degli input dell'utente; in questo caso i parametri sono il nome e il sesso. 
Il Web Socket è un socket TCP che viene avviato che, come accennato prima, oltre a visualizzare i messaggi in arrivo, gestisce anche l'invio dei messaggi da client a server. 

## SERVER E CLIENT
Come in tutte le chat, tra client e server si deve generare una connessione, in questo tipo di chat WEB il protocollo usato è quello HTTP che introduce l'utilizzo di un Web Browser e una gestione accurata anche dell'interfaccia (per l'utente).
Ormai sappiamo anche che il server rimarrà sempre in ascolto per permettere a più client di connettersi e anche i client saranno predisposti anche per ricevere messaggi e non solo inviarli.

## FUNZIONAMENTO CHAT WEB
Ovviamente la prima cosa da fare è creare una connessione; il client è colui che fa la richiesta al server. Per collegarsi usa `<indirizzo IP>:8080/ChatWeb` e il server risponderà con una pagina HTML di benvenuto.
IL client, come accennato prima, dovrà inserire i parametri necessari ovvero: il nome e il sesso (cliccando sulla foto di LUI o LEI); ciò lo dirigerà alla pagine **ChatClient.jsp**!
Il server, ricevendo i parametri necessari, inoltra al client la pagina HTML risultante: la pagina di chat.
Il client, di conseguenza, con la seguente richiesta `ws://<indirizzo IP>/WebChat/WebSocket` esegue il codice JavaScript presente nella pagina e richiede connessione al **WebSocket**. 
Qua si stabilizzare la vera e propria connessione perché il server avvierà un thread che esegue il **ChatWorker.java** e avvierà il **gestoreMessaggi** (stesso uso della chat TCP). 
Il gestoreMessaggi avrà un compito molto importante perché dovrà ogni volta che qualcuno invierà un messaggio si dovrà occupare d inviarlo a tutti i ChatWorker connessi in quel momento.

### IMPORTANTE 
Ogni client che si vuole collegare deve fare tutte queste procedure e ogni singolo client avviando la classe **ChatWorker.java** avvierà un thread personale e distinto.