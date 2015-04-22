Firehose Protocol
=================

Firehose communicates over a stream socket, either TCP or AF_UNIX currently.

Firehose can run in an insecure mode, TLS authenticated/encrypted mode or TLS authenticated only mode (TBI).

Firehose is a client/server protocol.  Clients make requests to servers.  However, to facilitate communication through firewalls, Firehose separates the initiator/target functionality from the client/server functionality.  This is useful for callback scenarios where the client system knows that it wants to provide services to the server.

##Stage 1 - Initiator->Target

A Firehose session begins with the Initiator->Target exchange.  The target listens on a single port for incoming connection requests.  A [FirehoseServer] (http://igeekinc.github.io/iGeekCommon/javadoc/index.html?com/igeekinc/firehose/FirehoseServer.html) and/or a [ReverseClientManager] (http://igeekinc.github.io/iGeekCommon/javadoc/index.html?com/igeekinc/firehose/ReverseClientManager.html) may be specified when the target is initialized.  
If a FirehoseServer is specified, initiators connecting to the target may become clients to the server.
If a ReverseClientManager is specified, initiators connecting to the target may register themselves as servers.  If there is no ReverseClientManager the connection will be closed.

When a connection is made, the target accepts the connection.  If TLS mode is enabled, TLS is initialized.  Authentication is handled at this stage if applicable.

Once the TLS session is initialized, the initiator sends a single byte, 'S' if the initiator wishes to be a server and 'C' if the initiator wishes to be a client.

If the initiator wishes to be a client, 
If the initiator wishes to be a server and a ReverseClientManager has been registered with the target, the ReverseClientManager will be notified of the new server.  The initiator will begin the server loop on the socket.

