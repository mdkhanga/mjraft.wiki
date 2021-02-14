Consensus is a problem where multiple processes need to agree on a single value.

In distributed systems, consensus is necessary to ensure that the system is fault tolerant. 

When system grows from a single server to multiple servers to scale or to be more reliable, it is critical that all servers agree on values.

This ensure that clients see a consistent view of the values.

If one or more servers go down, the servers that are alive, continue to provide the correct values.

No matter which server a client talks to, they always get the correct value.

The two well known algorithms for consensus are
* Raft
* Paxos

This project is an implementation of Raft.

A popular opensource product that offers consensus is Apache zookeepers which uses its own algorithm.

