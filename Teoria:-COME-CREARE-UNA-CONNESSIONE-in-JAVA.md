Per la realizzazione dell' esercizio abbiamo utilizzato:

![1 ](https://www.silicon.it/wp-content/uploads/2016/01/java-logo.jpg)

Il linguaggio di programmazione Java mette a dispone del _package java.net_ per la gestione della comunicazione di rete, dunque è necessario implementarlo per utilizzarlo.


***

**Come ho creato una connessione?**

Per la realizazzione di una connessione client-server UDP ho bisogno di:
* CLIENT
* SERVER

***
**IL CLIENT**

Il client ha il compito di spedire un datagram al server.
Bisogna creare una 2 classi:

1) **IL MAIN**


    public static void main(String[] args) throws SocketException, IOException {

        String IP_address; 
        int UDP_port;
        String request,answer;
        UDPClientSocket client;
        
        IP_address="127.0.0.1"; //INDIRIZZO IP DI LOCALHOST
        UDP_port=7; //INDIRIZZO DI PORTA DEL SERVER DI CUI RICHIEDO IL SERVIZIO
        request="ciao"; //MESSAGGIO CHE DEVO INVIARE
        
        client = new UDPClientSocket(); 
        answer = client.sendAndRecive(request, IP_address, UDP_port); // INVIO AL SERVER
        System.out.println("ho ricevuto in risposta: " + answer); //RICEZIONE
        client.close_socket(); //CHIUSURA SOCKET
    }

2) **LA CLASSE UDP**
    
ublic class UDPClientSocket {

    private DatagramSocket socket; // CREAZIONE DEL SOCKET

    public UDPClientSocket() throws SocketException {
        socket = new DatagramSocket();
    }

    public void close_socket() { //METODO PER LA CHIUSURA DEL SOCKET
        socket.close(); //CHIUDURA SOCKET
    }
    
    //METODO PER LA RICEZIONE
    public String sendAndRecive(String request, String host, int port) throws UnknownHostException, IOException { 
        byte[] buffer; //CREAZIONE DI UN BUFFER
        DatagramPacket datagram; //CREAZIONE DATAGRAM
        String answer; //STRINGA RICEVUTA
        InetAddress address = InetAddress.getByName(host); //INDIRIZZO IP DEL DESTINATARIO (CLIENT)

   
        buffer = request.getBytes("UTF-8");

        
        datagram = new DatagramPacket(buffer, buffer.length, address, port); // COSTRUZIONE DATAGRAM DI RICHIESTA

        
        socket.send(datagram); // INVIO 

        // Attesa della ricecione del datagram
        socket.receive(datagram); //RICEZIONE

    }


***

**IL SERVER**

Il server ha il compito di ricevere un datagram dal client.
Bisogna creare una 2 classi:

1) **IL MAIN**

  public static void main(String[] args) throws IOException, InterruptedException {
        
            UDPEcho echoServer= new UDPEcho(7); //SPECIFICO IL NUMERO DELLA PORTA
        
    }
    


    

2) **LA CLASSE SERVER-UDP**

public class UDPEcho implements Runnable {

    private DatagramSocket socket; //CREAZIONE SOCKET

    public UDPEcho(int port) throws SocketException { //COSTRUTTORE
        socket = new DatagramSocket(port); 
    }


        DatagramPacket answer; //RICEZIONE PACCHETTO RISPOSTA
        byte[] buffer = new byte[8192]; //CREZIONE BUFFER
        DatagramPacket request = new DatagramPacket(buffer, buffer.length); //CREAZIONE PACKET A PARTIRE DAL BUFFER
        for(;;){ CICLA ALL' INFINITO
            try {
                socket.receive(request); //RICEZIONE
                answer = new DatagramPacket(request.getData(), request.getLength(), request.getAddress(),         request.getPort()); //COSTRUZIONE RISPOSTA
                socket.send(answer); //INVIO RISPOSTA
            } catch (IOException ex) {
                Logger.getLogger(UDPEcho.class.getName()).log(Level.SEVERE, null, ex);
            }
        }
    }
}

    
