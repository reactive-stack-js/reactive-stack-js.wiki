## Layers
1. Persistence
3. Server
4. Client
5. Communication
6. Authentication


## 1 Persistence
CRUDS: Create / Read / Update / Delete / Subscribe
Materialized Views

Special collection CONNECTIONS, which has:
* string dialog (full route including relevant params)
* array users (of userid)
* array chat (of {userid, text})
    * probably a good idea to trunk to only last 100 entries...


## 2 Server
Server has DBStream instances, which watch [Change Streams](https://docs.mongodb.com/manual/changeStreams/) from any single collection.
DBStream instances are maintained in a Map<CollectionName, DBStream>.
DBStream extends [RxJS Subject](https://www.learnrxjs.io/learn-rxjs/subjects/subject).

Server has a list of Page instances, corresponding to all possible UI dialogs:
1. Static pages		(not dependant on a document, but rather on a collection)
2. Dynamic pages	(dependant on a single document, plus optional related data)

Page instance is created when the first user registers for it.
Page instace is destroyed when the last user leaves.

Page instances subscribe to DBStreams relevant to their dialog.
Server maintains a Map<DialogPath, DBStream(s)> which is used on each Page creation.

Page extends [RxJS Subject](https://www.learnrxjs.io/learn-rxjs/subjects/subject).
Dynamic Pages use [RxJS filter](https://www.learnrxjs.io/learn-rxjs/operators/filtering/filter) to obtain only relevant data from observed DBStream(s).

Special instance Connections subscribes to DBStream watching the CONNECTIONS collection.
Connections extends [RxJS Subject](https://www.learnrxjs.io/learn-rxjs/subjects/subject).

Server maintains WSocket objects, corresponding to connected clients.
Each WSocket has:
WebSocket connection
User data
Dialog data
Dialog specific filters (optional)

WSocket subscribes to special Connections object for data.
WSocket subscribes to one, and only one, Dialog object for data.
WSocket uses [RxJS filter](https://www.learnrxjs.io/learn-rxjs/operators/filtering/filter) to obtain only relevant data from both Connections and Dialog subjects.

WSocket pushes received data to the client, for processing.

Receiving CUD data from client can be handled either through the WSocket or separately through REST…

Permissions applied on all CRUDS on the server.


## 3 Client
Dialogs observe the [Redux](https://redux.js.org/) store.
When entering a dialog, the client requests initial data, puts it in the store.
This initial request may go through http and not websocket.
On each websocket data push from the server, the client updates the store accordingly.

Special case:
In some dialogs, it may be feasible that live udates create a bad user experience, due to volume and dialog usage. For such cases we have a few possible solutions.
1. Update only after a certain interval
2. Alert the user that the data has changed and allow them to initiate an update
3. Or, allow the user to chose in their configuration:
    1. Flood me		(real time all the time)
    2. Give me a break	(chose interval in minutes)
    3. I got this		(refresh manually)


## 4 Communication
WebSockets


## 5 Authentication
JWT, with random seeds on each server restart.
