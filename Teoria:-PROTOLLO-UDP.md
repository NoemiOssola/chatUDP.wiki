Per la realizzazione di architetture _client-server_ è possibile scegliere tra due diversi protocolli di trasporto:
* UDP, User Datagram Protocol
* TCP, Transmission Control Protocol

![1](https://2.bp.blogspot.com/-zIeuUHE7hyo/U5Gg1bFmSKI/AAAAAAAAglw/cSgED5JO0Jw/s320/tcp-udp.jpg)


***


![2](https://www.aiutocomputerhelp.it/wp-content/uploads/protocollo-UDP.png)

Il protocollo **UDP** è un protocollo orientato allo scambio di messaggi denominati _datagram_. Questo protocollo è considerabile non affidabile, in quanto non vengono garantiti le ricezione dei _datagram_.

Questo protocollo, inoltre, è considerato molto efficiente se utilizzato in quelle condizioni in cui ci si può permettere la perdita di dati. Questo fattore consente di gestire con relativa semplicità la comunicazione tra molteplici dispositivi.

Per iniziare la comunicazione UDP, oltre all' indirizzo IP del dispositivo destinatario è necessario conoscere il numero di porta del processo che corrisponde alla richiesta.


***

Il protocollo **UDP** prevede la trasmissione di messaggi denominati _datagram_ tra diversi dispositivi(es. architettura client-server). Per far si che questo accada è necessario individuare:

* INDIRIZZO IP

* NUMERO DI PORTA

La coppia indirizzo IP e numero di porta UDP identifica in modo univoco un socket mittente o destinatario di un datagram. 