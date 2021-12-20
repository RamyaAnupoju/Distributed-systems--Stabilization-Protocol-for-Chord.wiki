## Implementation of Stabilization Protocol for Chord as described in the following paper -  [CHORD](https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf)

### 1) What is CHORD? (Source taken from [Wikipedia](https://en.wikipedia.org/wiki/Chord_(peer-to-peer)#Potential_uses))
A chord is a peer-to-peer distributed hash table mechanism and technique in distributed computing. A distributed hash table (DHT) maintains key-value pairs by allocating keys to different computers (referred to as "nodes"); each node will store the values for all of the keys it is accountable for. Chord describes how nodes are given keys and how a node can find the value for a particular key by first finding the node responsible for that key.

**Advantages of using CHORD**
1. Time-shared storage: When a computer joins a network, its available data is dispersed throughout the network so that it can be retrieved when the 
computer disconnects. When a computer is no longer connected to the network, data from other computers is transmitted to the computer in question for offline recovery. Specifically for nodes that are unable to connect to the network on a continuous basis.
2. Cooperative Mirroring is a load balancing strategy in which a local network hosts information that is accessible to computers on the internet. This approach could allow developers to distribute the load among multiple computers rather than a single server, ensuring that their product is always available.

## Stabilization in CHORD
General implementation of chord protocol can't handle concurrent node joins. When nodes are joined concurrently predecessors, successors, finger tables will not be updated correctly. 



