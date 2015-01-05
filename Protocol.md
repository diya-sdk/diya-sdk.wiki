#Diya-Protocol
This section describes the JSON-based protocol implemented by diya-sdk.

## Underlying protocol
The diya-protocol must be implemented over WebSocket, as its first aim is to be implemented for the Web.
The only required operation to start interacting with a diya-node is to open a websocket connection to the diya-node's address.
>The typical URL will be : https://myserver.com/api/ws

After the connection is opened, you can start sending messages. You will of course only have access to services and functions available for the anonymous user, which can be quite restrictive. For authentication, see the doc.

## Architecture overview
The purpose of diya-sdk is to interact with one or more diya-node(s). Each diya-node hosts a set of services, each of which can be used through a set of functions and objects.

## Message format
```json
    {
        "service": "serviceName",
        "func": "serviceFunction",
        "obj": "serviceObject(s)",
        "data": {
            /*function specific data*/
        }
    }
```

A message in terms of the diya-protocol is equivalent to an RPC`(remote procedure call) : 

```js
    serviceName.serviceFunc(serviceObjects);
```

After a message is sent, the diya-node may or may not answer with appropriate data. In any case, if an answer is received for a given message, it will have the same format and thus an implementor will be able to match the query with the answer.

> Note that a query sent can produce 0..N answers.

