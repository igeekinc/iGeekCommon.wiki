Firehose Architecture
=====================

Firehose is designed to run asynchronously and to handle large numbers of clients and outstanding requests.  All Firehose commands are non-blocking and threads are allocated from a thread pool on a per-request basis to process commands.

This section covers the architecture of the Java implementation.  When other languages are supported, this section will be split into language specific portions.

###Client Side

A specific protocol has a class that extends the FirehoseClient abstract class.  Each command that can be sent from the client to the server is defined by a class that extends CommandMessage and is serializable by [MsgPack] (http://http://msgpack.org).

For example:

```
public class AddCommand extends CommandMessage
{
	public int value1;
	public int value2;
	public AddCommand(int value1, int value2)
	{
		this.value1 = value1;
		this.value2 = value2;
	}
	/**
	 * This is for msgpack - don't call this!
	 */
	public AddCommand()
	{
		
	}
	@Override
	protected int getInitCommandCode()
	{
		return TestRemoteServer.TestCommand.kAddCommand.commandNum;
	}
}
```

In this example, an AddCommand has two integer values that can be sent to the server.

Typically, methods in the class are called to execute commands on the server.  These methods are responsible for marshaling arguments into a CommandMessage class and then calling the sendMessage method to deliver the message to the server.  For example:

```
	public int add(int value1, int value2) throws IOException
	{
		ComboFutureBase<Integer>future = new ComboFutureBase<Integer>();
		addAsync(value1, value2, future, null);
		try
		{
			return future.get();
		} catch (Exception e)
		{
			Logger.getLogger(getClass()).warn("Got exception", e);
			throw new IOException("Could not execute");
		}
	}

	public <A> void addAsync(int value1, int value2,
			AsyncCompletion<Integer, A> future, A attachment) throws IOException
	{
		AddCommand addCommand = new AddCommand(value1, value2);
		sendMessage(addCommand, future, attachment);
	}
```

In this example, the server will add two numbers for the client.  The `addAsync` method marshals the arguments into the AddCommand message and then sends it via the sendMessage method with an [AsyncCompletion] (http://igeekinc.github.io/iGeekCommon/javadoc/index.html?com/igeekinc/util/async/AsyncCompletion.html) object that will be called when the call has completed or failed.

An asynchronous caller can either wake up/process when the AsyncCompletion `completed`/`failed` methods are called or use a convenience class like [ComboFutureBase] (http://igeekinc.github.io/iGeekCommon/javadoc/index.html?com/igeekinc/util/async/ComboFutureBase.html) which provides a [Future] (http://docs.oracle.com/javase/7/docs/api/index.html?java/util/concurrent/Future.html) interface that can be used to wait for the results.

The `add` method is a synchronous convenience method.  It uses a ComboFutureBase object as the AsyncCompletion object and returns the result from that object to the client.

The FirehoseClient has the following components:

* commandSequence - the sequence number that will be assigned to the next outgoing message
* outstandingMessages - commands that have been sent to the server but have not received a reply yet
* remoteChannel - the socket channel to the server
* responseThread - the thread running the `responseLoop` that handles replies from the server

The `sendMessage` method is used to send a command to the server.  When it is invoked, the following happens:

* allocates a CommandBlock to hold all of the information about the command
* sequence number is assigned
* commandSequence is incremented
* If the number of messages outstanding is greater than the maxOutstanding value set, sendMessage will wait until another message can be added.
* Invokes sendCommandAndPayload which:
 * Serializes the CommandMessage
 * Create the [Firehose Message] (../Firehose-Protocol#firehose-message) message to be sent
 * obtains the write lock for the channel (Sockets are full-duplex, so reading and writing are possible simultaneously so there is are completely separate read and write locks for the channel)
 * sends the serialized command
 * releases the write lock

The FirehoseClient `responseLoop` is running on the `responseThread`, receiving command replies from the server.

The `responseThread` is automatically created when `addChannel` is invoked, typically from the FirehoseInitiator or FirehoseTarget (for reverse connections).  The responseThread will be named `<FirehoseClientClass> response Thread <remote address>`

The responseLoop processes command replies, command faileds, and unsolicited messages.  Any other message type will cause the responseLoop to abort and close the connection.

The responseLoop:

* Invokes readCommandAndPayload which:
 * Allocates a ReadProgress object which is used to track the state of the read command
 * invokes readHeaderAndPayload which:
  * loops, until the request state is no long kProcessing
  * whenever data is available in channel invokes processInput which:
   * 

