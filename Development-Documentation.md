The development documentation is split between the [`docs`](https://github.com/osteele/PoseShare/tree/main/docs) subdirectory of the repository, and this wiki.

The application consists of a server and client, connected via the socket.

The server is both a web server (serving the web page to the browser), and a socket server.
Multiple clients connect to the same server by requesting the web page from its address.

The server and client are written in the [TypeScript language](https://www.typescriptlang.org), and use the [Vite build framework](https://vitejs.dev). They use the [Socket.io](https://socket.io) for communication.