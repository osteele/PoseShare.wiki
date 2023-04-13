# Architecture

The application consists of a server and client, connected via the socket.

The server is both a web server (serving the web page to the browser), and a socket server.
Multiple clients connect to the same server by requesting the web page from its address.

The server and client are written in the [TypeScript language](https://www.typescriptlang.org), and use the [Vite build framework](https://vitejs.dev).
They use the [Socket.io](https://socket.io) for communication.

## Client/Server Communication

The client runs a local instance of the BlazePose pose estimator, and sends detected poses to the server.

The server relays poses to all other clients in the same room.

The client and server uses [Socket.io](https://socket.io) to communicate.
This runs on top of the [Web Socket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API).

By default, this API runs on the same port that the web page is served from.
So, port 3000 for local development, and port 443 for an HTTPS deployment.

The Web Socket API requires HTTP in order to run when served from any site except localhost.

## Client Architecture

The client is written in a mix of [imperative](https://en.wikipedia.org/wiki/Imperative_programming) and [event-driven programming](https://en.wikipedia.org/wiki/Event-driven_programming). It mostly consists of bare functions that manipulate local module variables. [JavaScript Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules), rather than classes, are used for encapsulation. I expect that, as development progresses, it will make sense to migrate some of these modules into classes.

The event-driven portion of the program is implemented using [events package](https://github.com/browserify/events). This is a browser JavaScript implementation [Node.js event emitters](https://nodejs.dev/en/learn/the-nodejs-event-emitter/). (More [here](https://blog.logrocket.com/how-build-custom-node-js-event-emitters/).)

Emitters are used to transmit pose information, and lists of performers, between the modules.
Search the source for `new EventEmitter` to see the current list of events.