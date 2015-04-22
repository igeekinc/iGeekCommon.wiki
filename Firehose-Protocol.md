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

If the initiator wishes to be a client, the FirehoseServer specified when the target was created will be notified via the addChannel method.  If this is the first channel added to the server a server loop will be started.
  
If the initiator wishes to be a server and a ReverseClientManager has been registered with the target, the ReverseClientManager will be notified of the new server.  The initiator will begin the server loop on the socket.

## Stage 2 Client<->Server

After the initiator/target setup, a socket (possibly secured with TLS) has been established and a server loop is running on the server side.  There is no distinction now between a client/initiator->target/server and a server/initiator->target/client connection.

Firehose sends commands from the client to the server in a message with a header, a variable length command/arguments payload segment and an optional bulk data segment (bulk data is not interpreted or unpacked but is given raw to the destination).

###Firehose message

Firehose uses [MsgPack] (http://http://msgpack.org) to serialize data.   

Section|Value|Size|Offset
-------|-----|----|----
Command Type|Command = 1, Command Reply = 2, Command Failed = 3, Unsolicited = 4, Close = 5|2|0
Command Code|Command number (specific to this client/server implementation)|4|2
Command Sequence|Command sequence in this session|8|6
Payload Size|Size of the payload|8|14
Bulk data offset|Start of the bulk data segment (0 if no bulk data)|8|22
Payload|MsgPack serialized command|30|Variable
Bulk data|Optional bulk data|30 + payload size|Variable (may be 0)

### Session Protocol

The Firehose protocol is asynchronous.  Multiple Command Messages can be outstanding and Command Replies may happen out of order.  

#### Command/Reply sequence

For any single command, the sequence is fairly standard.

```
Client                        Server  
   | Command (Seq #X)     ----->|
   |<-----Command Reply (Seq #X)|
```

or, in the event of a failure

```
Client                         Server  
   | Command (Seq #X)      ----->|
   |<-----Command Failed (Seq #X)|
```

####Connection close

When the client is ready to close the connection, it should send a Close message.  After a Close message has been sent, the server will no longer accept new Command messages but it will continue to process the outstanding messages and send Command Reply or Command Failed messages until all outstanding commands have been processed.  When the final command has been processed, the server will close the connection.

```
Client                         Server  
   | Close (Seq #X)      ----->|
   |<-----Command Reply (Seq #?)|
   |<-----Command Failed (Seq #?)|
<Connection closed by server>
```

####Unsolicited Data

It is possible for the server to send unsolicited data to the client.

###Commands

Firehose Commands are serialized using MsgPack.  Each command must have a commandCode (int) that specifies the command to execute on the server.  The remainder of the command is arguments specific to that command.