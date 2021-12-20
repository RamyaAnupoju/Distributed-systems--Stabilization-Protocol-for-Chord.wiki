## Implementation of Stabilization Protocol for Chord as described in the following paper -  [CHORD](https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf)

### 1) What is CHORD? (Source taken from [Wikipedia](https://en.wikipedia.org/wiki/Chord_(peer-to-peer)#Potential_uses))
A chord is a peer-to-peer distributed hash table mechanism and technique in distributed computing. A distributed hash table (DHT) maintains key-value pairs by allocating keys to different computers (referred to as "nodes"); each node will store the values for all of the keys it is accountable for. Chord describes how nodes are given keys and how a node can find the value for a particular key by first finding the node responsible for that key.

**Advantages of using CHORD**
1. Time-shared storage: When a computer joins a network, its available data is dispersed throughout the network so that it can be retrieved when the 
computer disconnects. When a computer is no longer connected to the network, data from other computers is transmitted to the computer in question for offline recovery. Specifically for nodes that are unable to connect to the network on a continuous basis.
2. Cooperative Mirroring is a load balancing strategy in which a local network hosts information that is accessible to computers on the internet. This approach could allow developers to distribute the load among multiple computers rather than a single server, ensuring that their product is always available.

### 2) Problem Statement
General implementation of chord protocol can't handle concurrent node joins. When nodes are joined concurrently predecessors, successors, finger tables will not be updated correctly. For example, consider a chord network consisting of node 0 and node 3. If node 1 and node 2 are added at the same time, the successor and predecessor of node 1 and node 2 as the same which is incorrect. 

![](https://github.com/RamyaAnupoju/Distributed-systems--Stabilization-Protocol-for-Chord/blob/main/Images/Chord%20without%20stabilization.PNG)

### 3) 2. Solution
To handle the above concurrency issue, the following there methods are implemented.
* stabilize : Instead of initiating predecessor immediately, the stabilize routine is called periodically (for every 5 seconds). Asks successor who its predecessor is. If it is us, then we are good. If not, then we have a new successor, and we notify him of us.
* notify : When there is a change in the successor, it receives notification from the stabilized function and updates predecessor accordingly
* fix_fingers : The fix fingers function is used to make regular updates to the finger table and is called periodically (for every 5 seconds). It selects one random index from the table and corrects it so that it can appropriately indicate any new nodes that have joined the network in its finger table.

![](https://github.com/RamyaAnupoju/Distributed-systems--Stabilization-Protocol-for-Chord/blob/main/Images/Chord%20with%20stabilization.PNG)

Note:  When the new node n is added to the network, the network will not be in the health state until the stabilization is done. 

