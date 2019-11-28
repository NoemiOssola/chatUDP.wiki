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

Per realizzare il primo punto ho richiesto l' user name dell' utente e gestito il tutto nella classe Client, memorizzando il nome e inviandolo al server.

  System.out.println("Inserisci il tuo user name : ");
        Scanner sc = new Scanner(System.in);
        String nome = sc.nextLine();


Nell' interfaccia grafica ho utilizzato il JOptionPane.

![1](https://raw.githubusercontent.com/NoemiOssola/chatUDP/master/1.PNG)



***

**Modificare il Client per dare una interfaccia grafica all'utente**

Per realizzare questo punto ho creto un interfaccia grafica molto semplice quanto efficace. Per farlo ho importato
###  
###  import java.awt.GridLayout;

### import java.awt.event.*;

###  import javax.swing.*;




_La mia interfaccia grafica_

![2](https://raw.githubusercontent.com/NoemiOssola/chatUDP/master/2.PNG)


_Inserimento user name_

![3](https://raw.githubusercontent.com/NoemiOssola/chatUDP/master/3.PNG)


![4](https://raw.githubusercontent.com/NoemiOssola/chatUDP/master/4.PNG)


_Inserimento messaggio_

![5](https://raw.githubusercontent.com/NoemiOssola/chatUDP/master/5.PNG)

_Invio Messaggio_

![6](https://raw.githubusercontent.com/NoemiOssola/chatUDP/master/6.PNG)

_Risultato finale_

![7](https://raw.githubusercontent.com/NoemiOssola/chatUDP/master/7.PNG)


***

**Modificare il Server per inviare gli utlimi 10 messaggi della CHAT e quindi la lista degli utenti collegati alla chat quando un nuovo utente si collega per la prima volta**

Per realizzare questo punto ho salvato i client all' interno di un HashMap la lista degli utenti e ho salvato gli ultimi 10 messaggi arrivati.


![8](https://raw.githubusercontent.com/NoemiOssola/chatUDP/master/8.PNG)

![9](https://raw.githubusercontent.com/NoemiOssola/chatUDP/master/9.PNG)
