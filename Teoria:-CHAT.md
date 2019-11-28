![1](https://d26a57ydsghvgx.cloudfront.net/content/blog/BlogImage_Chat.jpg)

**Cos'è una CHAT?**

Per chat si intende un servizio offerto da Internet, che permette mediante apposito software una ‘conversazione’ fra più interlocutori costituita da uno scambio di messaggi scritti che appaiono in tempo reale sul monitor di ciascun partecipante

**Da che cosa è composta la nostra chat?**

La chat è composta da tre componenti fondamentali: il server, il client, ed il protocollo. In questo esercizio il protocollo utilizzato è quello UDP.

Il networking in java viene gestito all'interno del package java.net con l'ausilio delle classi definite all'interno del package java.io, inoltre è necessario utilizzare i Thread per realizzare una applicazzione concorrente, utilizzabile da più persone nello stesso momento.


***

L' esercizio richiedeva i seguenti 3 punti:

   1. Modificare Client per richiedre all'utente un "user name" affinche' possa essere inviato al server insieme ai messaggi

   2. Modificare il Client per dare una interfaccia grafica all'utente (vedi WhatsApp)

   3. Modificare il Server per inviare gli utlimi 10 messaggi della CHAT e quindi la lista degli utenti collegati alla chat quando un nuovo utente si collega per la prima volta


***

**Modificare Client per richiedre all'utente un "user name" affinche' possa essere inviato al server insieme ai messaggi**

Per realizzare il primo punto ho:

1)Richiesto l' user name dell' utente. 

  System.out.println("Inserisci il tuo user name : ");
        Scanner sc = new Scanner(System.in);
        String nome = sc.nextLine();

Nell' interfaccia grafica ho utilizzato il JOptionPane.







