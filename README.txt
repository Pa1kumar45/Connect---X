=======================================================
CHAT APPLICATION IN C (WINSOCK, WINDOWS)
=======================================================
This is a TCP client-server chat application built in C using the Windows
Winsock API. The server listens on a fixed port and the client connects to it
to exchange messages in real time via the terminal.

=======================================================
FEATURES
=======================================================
- Real-time, bidirectional messaging between client and server
- Winsock initialization and cleanup (WSAStartup/WSACleanup)
- Simple terminal-based UI

=======================================================
REQUIREMENTS
=======================================================
- Windows
- MinGW (gcc) or MSVC

=======================================================
BUILD (MinGW)
=======================================================
Server:
      gcc server.c -o server.exe -lws2_32

Client:
      gcc client.c -o client.exe -lws2_32

=======================================================
RUN
=======================================================
Terminal 1:
      server.exe

Terminal 2:
      client.exe 127.0.0.1 8080

=======================================================
CONFIGURATION
=======================================================
Port is defined in both files:
      #define PORT 8080
Change it in both server.c and client.c if you want a different port.

