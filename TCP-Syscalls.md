TCP Syscalls
============

0xc00: passivesocket()
----------------------
Allocates a new passive socket, and returns a unique nonnegatve integer (like a file descriptor) for the TCP socket. Returns -1 if the socket could not be allocated.
A passive socket is one that is used for listening for incoming TCP connections (i.e., a "passive open"). It cannot be used to send or receive data on an open connection.

0xc01: activesocket()
---------------------
Allocates a new active socket, and returns a unique nonnegatve integer (like a file descriptor) for the TCP socket. Returns -1 if the socket could not be allocated.
An active socket is one that can be used to initiate a TCP connection (i.e., an "active open") and send and receive data on an established connection, as well as to perform an "active close" or receive a "passive close". It cannot be used to listen for incoming TCP connections.

0xc02: bind(fd, port)
---------------------
Binds the TCP socket corresponding to FD (either active or passive) to the specified PORT, which is in host-byte order. If PORT is 0, then it "unbinds" the socket from any port. It is legal to rebind a TCP socket that is connected or listening, but is not recommended. Returns:
* 0, on success
* EBADF, if FD does not correspond to an open TCP socket
* EADDRINUSE, if another TCP socket is already bound to the specified port

0xc03: connect(fd, faddr, fport)
--------------------------------
Initiates a TCP connection to the specified Foreign ADDRess and Foreign PORT. Returns:
* 0, on success
* EBADF, if FD does not correspond to an active TCP socket
* EISCONN, if there is already an open TCP session on the TCP socket corresponding to FD
* EAFNOSUPPORT, if the specified foreign address cannot be connected (for example, if it is a multicast address)
* EINVAL, if the specified foreign address is an IPv4-mapped IPv6 address

0xc04: listenaccept(fd)
-----------------------
Causes the passive TCP socket corresponding to FD to start listening for an incoming TCP connection on the port to which it is bound. Pre-allocates an active socket to use for the connection itself. This means that, if there are no more free active sockets to accept connections into, you cannot listen on a passive socket. Once a connection is accepted into the specified active socket, the passive socket stops listening for additional connections (to avoid having to queue incoming connection attempts). Returns:
* 0, on success
* EBADF, if FD does not correspond to a passive TCP socket
* ENFILE, if an active socket could not be allocated

0xc05: send(fd, data, status)
-----------------------------
0xc06: receive(fd, buffer, length, numbytes)
--------------------------------------------
0xc07: shutdown(fd, how)
------------------------
0xc08: close(fd)
----------------
0xc09: abort(fd)
----------------
0xc0a: set_connectDone_cb(fd, cb, r)
------------------------------------
0xc0b: set_sendDone_cb(fd, cb, r)
---------------------------------
0xc0c: set_recvReady_cb(fd, cb, r)
----------------------------------
0xc0d: set_connectionLost_cb(fd, cb, r)
---------------------------------------
0xc0e: set_acceptDone_cb(fd, cb, r)
-----------------------------------
0xc0f: isestablished(fd)
------------------------
0xc10: hasrcvdfin(fd)
---------------------
