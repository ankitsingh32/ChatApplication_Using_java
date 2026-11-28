# Java Swing Chat Application

A desktop chat application with a Swing client and a TCP socket server. Clients connect to the server on port 6001; messages are broadcast to connected clients.

## Source files

- Server.java — accepts client connections and broadcasts messages
- CreateUser.java — starts the Swing user window
- Client.java — chat interface and socket client

This repository uses Java sockets and data streams; it does not use Spring Boot, WebSockets, or a React frontend.

## Run locally

Install a JDK, then open a terminal in the repository folder:

    javac Server.java Client.java CreateUser.java
    java Server

Keep the server running. In a second terminal in the same folder, start a client:

    java CreateUser

Start another client window to test multiple users. The default client connects to 127.0.0.1:6001.
