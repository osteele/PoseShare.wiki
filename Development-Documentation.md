The development documentation is split between the [`docs`](https://github.com/osteele/PoseShare/tree/main/docs) subdirectory of the repository, and this wiki.

## Architecture

The application consists of a server and client, connected via the socket.

The server is both a web server (serving the web page to the browser), and a socket server.
Multiple clients connect to the same server by requesting the web page from its address.

The server and client are written in the [TypeScript language](https://www.typescriptlang.org), and use the [Vite build framework](https://vitejs.dev). They use the [Socket.io](https://socket.io) for communication.

## Single-Person Testing

It is easiest to test the software by yourself if you have two different webcams, that can see you from different angles. Otherwise, even if you pretend to be several performers (by running the page in two or three different browsers), they will all see the same image and create the same skeleton (or other avatar), and it is harder to tell whether it is working.

I use an external monitor that includes its own webcam, in addition to the one that is built into the laptop computer. But you can also attach a USB webcam to your laptop. We may have one that you can borrow.

![image](https://user-images.githubusercontent.com/674/219993996-3889d8b8-9128-4609-a8af-6fa9a67ac2bd.png)
