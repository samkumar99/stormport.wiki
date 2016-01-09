TCP Syscalls
============

0xc00: passivesocket()
----------------------
0xc01: activesocket()
---------------------
0xc02: bind(fd, port)
---------------------
0xc03: connect(fd, faddr, fport)
--------------------------------
0xc04: listenaccept(fd)
-----------------------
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
