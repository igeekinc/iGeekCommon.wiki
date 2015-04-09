# Firehose

Firehose is an asynchronous RPC protocol designed for high performance streaming RPCs with clients and servers in multiple languages (currently Java is implemented).

## Rationale

Why yet another RPC mechanism?  RPCs are traditionally synchronous interfaces.  Calls block until they are completed.  Multiple calls can be made by threading the client and server, however, threads are relatively expensive and also do not allow for fine grained control of execution order.

Firehose allows a server to handle large numbers of clients with a limited number of threads, rather than dedicating a thread per client connection as Java RMI does.

Firehose's networking protocol also separates client/server from initiator/target.  Many RPCs protocols were originally designed before firewalls and NAT became widespread and use a wide port range (RMI) and have no good mechanism for creating a connection to a server on a private network.

## Documentation

[Firehose JavaDoc] (http://igeekinc.github.io/iGeekCommon/javadoc/index.html?com/igeekinc/firehose/package-summary.html)