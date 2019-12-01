* [C - fast servers with per CPU thread](http://geocar.sdf1.org/fast-servers.htmlhttp://geocar.sdf1.org/fast-servers.html)

Describes a scheme where one thread `accept`s new connections, and passes the
new connection descriptor to a cpu-pinned worker thread (one such worker per
CPU). The cpu thread uses `epoll` or `kqueue` to listen on data available /
write ready events on the sockets it manages and call a protocol
fine-state-machine when data is available or the socket is available for write.

The FSM should be simple enough that no more threads are necessary.

* [C - Lwan HTTP server](http://tia.mat.br/posts/2014/10/06/life_of_a_http_request.html)

An HTTP server implementing the above pattern. Uses co-routines instead of per-thread state machines.

* [TLS SSL protocol](http://www.moserware.com/2009/06/first-few-milliseconds-of-https.html)
