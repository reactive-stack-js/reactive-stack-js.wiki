## Layers

1.  Persistence
2.  Server
3.  Client
4.  Communication
5.  Authentication

## 1 Persistence

_CRUD_**S**: _Create / Read / Update / Delete_ / **Subscribe**

CRUDS extends the standard CRUD operations by adding the Subscribe option. In addition to the standard create, read, update and delete capability, the client can now also subscribe to a data source.

## 2 Server

Server provides ObservableModel instances, which provide a data [Change Stream](https://docs.mongodb.com/manual/changeStreams/) from a collection.  
ObservableModel extends [RxJS Subject](https://www.learnrxjs.io/learn-rxjs/subjects/subject), and can thus be subscribed to.

Clients connect to the server via WebSockets.

Server maintains Socket connections, one for each connected clients.

Attached to each socket is a Client instance.  
Client instances receive subscription requests from the client, through the Socket, and publish requested data changes.

The Socket instance is subscribed to the Client instance and broadcasts the Clients stream.

## 3 Client

Dialogs observe the data stores.  
On each websocket data push from the server, the client updates the stores accordingly.

Special case:  
In some dialogs, it may be feasible that live udates create a bad user experience, due to volume and dialog usage. For such cases we have a few possible solutions.

1.  Update only after a certain interval
2.  Alert the user that the data has changed and allow them to initiate an update
3.  Or, allow the user to chose in their configuration:
    1.  Flood me (real time all the time)
    2.  Give me a break (chose interval in minutes)
    3.  I got this (refresh manually)

## 4 Communication

WebSockets

## 5 Authorisation

JWT