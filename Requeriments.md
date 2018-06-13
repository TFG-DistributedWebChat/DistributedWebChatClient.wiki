## What are the requirements for an application to be tested?

The application in question must be able to support a chat in which several users can communicate with each other.

Requires launching the application as a server listening at port and offering a WebSocket connection on the `/chat` address.

### First conexion

When the client establishing the connection, will send his data in a string, that can be formatted to JSON and has the following structure:

```json
{
  "name": "MyName",
  "chat": "MyRoom"
}
```

The application must store this data with the websocket connection so that they are "registered".

### Message Management

Once the connection has been established and the initialization message has been sent, the client will send messages to the application, again as a String, which can be formatted to a JSON with the following structure:

```json
{
  "name": "MyName",
  "chat": "MyRoom",
  "message":"MyMessage"
}
```

This message must be forwarded by the application to all users whose chat room is the same as the message.

**IMPORTANT**: Do not confuse a chat message with a connection message, the way to differentiate them is by the existence or not of the `"message"` key in the JSON.


### Disconnection

The application must manage the disconnection of users. When a user disconnects, it must be removed from the application so that messages are not forwarded to it.

### Optional

Although the tests are not required it, the application can prevent two users with the same name can connect (regardless of the chat to which they belong). In case it already exists the user should send a message back to the client as shown below:

```json
{
   "type": "system",
   "message": "A user with that name already exists"
}
```

In addition, and in order to quickly test the correct operation of the application, you can offer an Http client that allows the connection from the browser. The template of this client can be found [here](https://github.com/Maes95/TFG-WebChat/wiki/Chat-Client-HTML)
