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
Sends data on the active TCP socket corresponding to FD. DATA is a pointer to a struct lbufent. You can see the definition of struct lbufent in <bsdtcp/lbuf.h>. The "extraspace" field specifies the number of extra bytes in the buffer pointed to by the ip_iovec (i.e., the number of allocated bytes beyond the length of the data). If this is not zero, then the TCP stac may coalesce the data in the subsequent call to send() within that extra space. However, the TCP stack may also just hold a reference to the data. *So in general, the struct that DATA points to cannot be immediately reclaimed after a call to send()!*
STATUS is a pointer to an integer. After a call to send(), a 0, 1, or a 2 will be stored into \*STATUS, as an indicator of what happened. 0 means that the send was not successful for some reason; the reason is specified in the return value. 1 means that the TCP stack holds a reference to the DATA, and so it cannot be reclaimed immediately. 2 means that the TCP has coalesced the data into a previous struct lbufent, meaning that the DATA can be immediately reclaimed by the application.
The syscall returns:
* 0, on success
* EBADF, if FD does not correspond to an active TCP socket
* ENOTCONN, if a connection has not yet been established on the TCP socket
* ESHUTDOWN, if the shutdown syscall has been invoked on this socket with SHUT_WR or SHUT_RDWR
* ECONNRESET, if the TCP socket is closed or in time-wait

0xc06: receive(fd, buffer, length, numbytes)
--------------------------------------------
Receives data from the active TCP socket corresponding to FD into the specified BUFFER of length LENGTH. If there are at least LENGTH pending bytes that have been received, then LENGTH bytes are written to the buffer; otherwise, all pending bytes are written to the buffer. NUMBYTES is a pointer to size_t, and \*NUMBYTES is set to the number of bytes written to the buffer. Returns:
* 0, on success
* EBADF, if FD does not correspond to an active TCP socket
* ECONNRESET, if the TCP socket is closed or in time-wait

0xc07: shutdown(fd, how)
------------------------
If HOW is SHUT_RD, then this syscall tells the TCP stack that it need not buffer any more data received from the connection peer. If HOW is SHUT_WR, then this tells the TCP stack that the application is done sending data to the connection peer, and that a FIN can be sent to the connection peer to leave the connection in a half-open state. Returns:
* 0, on success
* EBADF, if FD does not correspond to an active TCP socket
* ECONNRESET, if the TCP socket is in time-wait

0xc08: close(fd)
----------------
Relinquishes the socket descriptor FD as well as the active or passive TCP socket that it corresponds to. If FD corresponds to an active socket, then this attempts to close the connection gracefully. Returns:
* 0, on success
* EBADF, if FD does not correspond to a TCP socket
* ECONNRESET, if FD corresponds to an active TCP socket in time-wait

0xc09: abort(fd)
----------------
Unceremoniously terminates the connection on the TCP active socket corresponding to FD. Returns:
* 0, on success
* EBADF, if FD does not correspond to an active TCP socket

0xc0a: set_connectDone_cb(fd, cb, r)
------------------------------------
Sets the connectDone callback on the active TCP socket corresponding to FD to the function pointed to by CB. The callback is invoked when the TCP endpoint enters the ESTABLISHED state. The function CB is invoked with a single argument, namely the context R that was provided as an argument to the syscall.

0xc0b: set_sendDone_cb(fd, cb, r)
---------------------------------
Sets the sendDone callback on the active TCP socket corresponding to FD to the function pointed to by CB. Recall that after a call to send(), the "struct lbufent" that contains the data cannot always be immediately reclaimed by the application. This callback is invoked after some bytes are ACKed by the connection peer, such that some "struct lbufent"s can be reclaimed by the application. So, this callback is how the TCP stack informs the application how many lbufent references it no longer needs. The references are always released in FIFO order, meaning that the first references held by the TCP stack are guaranteed to be the first to be released. The function CB is invoked with two arguments, namely the context R that was provided as an argument to the syscall, and the number of references that the TCP stack has released.

0xc0c: set_recvReady_cb(fd, cb, r)
----------------------------------
Sets the recvReady callback on the active TCP socket corresponding to FD to the function pointed to by CB. Recall that the recv() syscall provides the application with at most the number of bytes buffered by the TCP stack. This callback is invoked in both of the following two conditions:
1. The number of bytes in the receive buffer changes from 0 to some positive number. When this happens, a call to recv() is guaranteed to provide a positive number of bytes (whereas previously it was not).
2. A FIN was received from the connection peer.
The callback is invoked with two arguments, namely the context R that was provided as an argument to the syscall, and an int that is a true value if a FIN was received on the connection. 

0xc0d: set_connectionLost_cb(fd, cb, r)
---------------------------------------
Sets the connectionLost callback on the active TCP socket corresponding to FD to the function pointed to by CB. The callback is invoked when the TCP endpoint enters the CLOSED state. The function CB is invoked with two arguments, namely the context R that was provided as an argument to the syscall, and an int that specifies why the connection was lost. The int may take on the following values:
* 0, if the connection was ended ceremoniously
* ECONNABORTED, if the connection was ended due to a local call to abort()
* ECONNRESET, if an RST was received from the connection peer when the connection was established
* ECONNREFUSED, if an RST was received from the connection peer before a connection could be established
* ETIMEDOUT, if the connection was dropped due to retransmission timeout

0xc0e: set_acceptDone_cb(fd, cb, r)
-----------------------------------
Sets the acceptDone callback on the passive TCP socket corresponding to FD to the function pointed to by CB. The callback is invoked when a SYN is received on a listening socket; the listening passive socket enters the CLOSED state. The function CB is invoked with three arguments, namely the context R that was provided as an argument to the syscall, a pointer to an in6_addr struct specifying the address of the connection peer, and a 32-bit int, where the upper 16 bits specify the socket descriptor of the active socket for the connection, and the lower 16 bits are the lower 16 bits are the port number of the connection peer. The pointer in6_addr struct is not guaranteed to be valid after the callback returns, so it should be copied into the application's memory if it is needed afterwards.

All syscalls that set a callback return 0 on success, and EBADF if the file descriptor does not correspond to a socket of the correct type.

0xc0f: isestablished(fd)
------------------------
Returns 1 if FD corresponds to an active socket corresponding to an established connection, and 0 otherwise. If FD does not correspond to an active socket, it returns EBADF.

0xc10: hasrcvdfin(fd)
---------------------
Returns 1 if FD corresponds to an active socket corresponding to an established connection where a FIN has been received from the connection peer. If FD, does not correspond to an active socket, it returns EBADF.
