We can easily make networks using the NetworkClient and NetworkHost classes. For a complex example (although if I remember correctly with an input error, there's still WIP).

### NetworkClient

It is the client class. It allows sending information to the server and receiving from it. It has nothing beyond this. The functions are Send and ReceiveString / ReceiveByte. To connect, initialize the client with the host's ip and port, and then use the connect function.

### NetworkHost

The host is the server to connect to. It initializes with one port only. Once ready, run the Start command. Then, similar to the client, we have the commands Send (with input from a client and data), SendToAll, which sends to everyone, and Receive (which receives from a client). Apart from this, there are 3 callbacks.

-> OnClientConnect
-> OnClientDisconnected
-> OnReceiveFromClient

The first two are self-explanatory, the last one is activated when data is sent to the server, and it processes it and returns it with that event.

This part of the library is very simple, designed so that developers can create their system but without the need to directly use Java sockets.