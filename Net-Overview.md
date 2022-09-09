# Technology 
In order to play a game over the network, network connections must be established and data sent over these. FUDGE implements two types of connections for this, **Websocket** and **WebRTC**. 
## Websocket 
is based on the TCP-Protocol, transmission is slower but a lot of care is taken to ensure the delivery of data without losses and in the right order.  
## WebRTC 
on the other hand is based on UDP, which provides much faster data transport, but data may be lost or received in a wrong order. Modern browsers support both protocols, so FUDGE can use them.

# Topology
![alt](https://jirkadelloro.github.io/FUDGE/Documentation/Design/NetTopology.svg)  

## 1. Websocket to server only
This is the minimal setup. Each client establishes a websocket connection to the server. Messages can then travel from each client to the server, and from the server to each client. The server also routes messages from on client to a specific other client or broadcasts that message to all.
