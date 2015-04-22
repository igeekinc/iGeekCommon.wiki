Firehose Architecture
=====================

Firehose is designed to run asynchronously and to handle large numbers of clients and outstanding requests.  All Firehose commands are non-blocking and threads are allocated from a thread pool on a per-request basis to process commands.

This section covers the architecture of the Java implementation.  When other languages are supported, this section will be split into language specific portions.

[[Firehose Client Architecture]]