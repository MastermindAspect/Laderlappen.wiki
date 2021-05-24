# Node.js Server

The Node.js server is the "middleman" server that makes sure that the App and the Raspberry can communicate with each other. The Node.js utilizes the [websocket](https://www.npmjs.com/package/websocket) npm package. In order to set up the server, an underlying HTTP server is created and used in order to listen for connection requests.

The Node.js server keeps track of both the App and the Raspberry to make sure that both are connected. The server expects both the App and the Raspberry to authenticate themselves before starting to send data to the server. They do this by simply sending the message "App" or "Raspberry" the right after they have connected to the server.

The Node.js server uses an interval of 3000 milliseconds to send "pings". The "pings" are used in order to make sure that the App and the Raspberry are still connected to the server. If a client does not respond to one of these pings with another ping, the server will keep trying to send a ping three times before the client will time out. At this point, the server will force the respective client to disconnect.

The Node.js server is located separately from both the app and the mower. The Node.js server requires that the respective port that is used (1337 in our case) is open to the public. The server can practically be set up anywhere where it is possible to port-forward the respective port. In our case, the Node.js server is located in the <b>cloud?</b>