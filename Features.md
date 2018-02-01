# Features [![To Japanese](en.png "Features_jpn")](Features_jpn)
`k2hdkc` is a highly available and scalable distributed KVS clustering system and also features many useful and unique functions.

* Automated data synchronization between server nodes.
  * `Automatic Merge`  
    After recovering from transient node failures, data will be relocated automatically.
  * `Automatic Scaling`  
    When adding/removing nodes, data will be relocated automatically.
* Nested key structure
  * this functionality is derived from the [Sub key](https://github.com/yahoojapan/k2hash/wiki/Feature#sub-key) function of [`k2hash`](https://github.com/yahoojapan/k2hash/wiki).
* Queue
* CAS(Compare And Swap)
* Data Encryption
* Data Expiration
* Transaction Plugins  
  Changing data invokes user defined functions in the `k2htpdtor` plugin.

# Automatic Merge
Automatic Merge is a processing mechanism that restores data consistency of a server node returning from the down state or suspended state to the normal state.

Note: The suspended state means the `k2hdkc` process is dead.

![Fig.4](Features_fig4.png "Automatic Merge")

After recovering from transient node failures, `k2hdkc` automatically restores data of the failure node.

Let's see the flow to restore data.

| phase | status | description |
|-|-|-|
| #1 | Server node failure occurred. |  The [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) process or the `k2hdkc` process in a server node is dead. The server node is unavailable in this situation. |
| #2 | Server node is still failing. | While a failure occurs, the replica node handles the request on behalf of the failed server node. That's why clients  can keep sending requests and getting responses without a server node.|
| #3 | Server node failure removed. | The cause of the failure will disappear when the [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) and `k2hdkc` process successfully restart. Then the node becomes the [Pending] [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) state. The `k2hdkc` process starts gathering only data that it does not have from the replica node. The failed node will not accept requests from clients during this situation.|
| #4 | Data merge completed. | After gathering data from the replica node, the server node becomes the [UP and No Suspend] [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) state. The server node starts accepting requests from clients again. |

# Automatic Scaling
Automatic Scaling is a processing mechanism to relocate the data held by each server node when increasing or decreasing server nodes in the cluster. The Automatic Scaling is basically the same logic with the Automatic Merge.

![Fig.5](Features_fig5.png "Automatic Scaling")

`k2hdkc` determines the locations of keys in the cluster by calculaton of keys and the number of nodes in the cluster. `k2hdkc` has no mapping of range and node though `k2hdkc`'s partitioning scheme relies on consistent hashing like Riak or Cassandra. When a new node is added to the cluster, `k2hdkc` detects the keys to be relocated and copies them to their locations.

Let's see the flow to move data when increasing nodes in the cluster.

| phase | action | status | description |
|-|-|-|-|
| #1 | Adding a node. |	Adding | The node becomes the [Pending] [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) state and the `k2hdkc` state is [Doing]. |
| #2 | |	Starting merging data. | Every node in the cluster voluntarily starts collecting its own data.<br /> New node doesn't accept requests from clients.<br /> Server nodes corresponding to the data arrangement before starting data merge still  accept requests from clients in this phase. |
| #3 | | Completed merging data. | All nodes have finished collecting its own data. <br /> New node starts accepting client requests. |

Let's see how data moves when decreasing nodes in the cluster.

| phase | action | status | description |
|-|-|-|-|
| #1 | Deleting a node |	Deleting | The node to be deleted from the cluster becomes the [Pending] [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) state and `k2hdkc` state is [Doing]. <br /> In this phase, the node only  sends a decommission requests from the cluster and still receives requests from clients. |
| #2 | |	Starting merging data. | Every node except for the node to be deleted voluntarily start collecting its own data. <br /> The node to be deleted only  sends a decommission requests from the cluster and still receives requests from clients.<br /> In other words, Server nodes corresponding to the data arrangement before starting data merge still accept requests from clients in this phase.|
| #3 | |	Completed merging data. | The node is completely decommissioned. All nodes finished collecting its own data. <br /> When having completed merging data, all nodes automatically start accepting client requests based on the new data arrangement.|

If the target node is already in the down state (or suspended state) at the time of node deletion, the replica node will keep the data that the target node takes charge. It means the replica node can handle client requests in the merging data phase.


# Nested key structure
`k2hdkc` supports nested key data structure which means `k2hdkc` can store a key-value pair and a nested key-value pair. This functionality is derived from the [Sub key](https://github.com/yahoojapan/k2hash/wiki/Feature#sub-key) function of [`k2hash`](https://github.com/yahoojapan/k2hash/wiki).

![Fig.2](Features_fig2.png "Nested Key Structure")

# Queue
`k2hdkc` supports a FIFO(first-in-first-out) and LIFO(last-in-first-out) queue data structure which is also a [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)'s function.
This means that `k2hdkc` can store a value and a key-value pair in a queue data structure.

# CAS(Compare And Swap)
`k2hdkc` supports CAS(compare-and-swap) operations by using [`k2hash`](https://github.com/yahoojapan/k2hash/wiki) and other mutex functionality. `k2hdkc` updates a value of a key after reading the current value of the key to check if it matches the expected one. Typical use cases of CAS operations are incrementing or decrementing a counter, updating a mutex data item and so on.

# Data Encryption
`k2hdkc` supports data encryption which is also a [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)'s function.
This is the reason why `k2hdkc` can securely store and manage sensitive data.

# Data Expiration
`k2hdkc` supports data expiration. `k2hdkc` deletes data with exhausted  time-to-live. A typical use case of this function is some kind of a cache system. The `k2hdkc`'s data expiration functionality comes from [`k2hash`](https://github.com/yahoojapan/k2hash/wiki).

# Transaction Plugins
`k2hdkc` can invoke user defined functions which is defined in [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)'s `k2htpdtor` or custom transaction plugins after data has changed(`k2htpmdtor`) when changing data.

![Fig.3](Features_fig3.png "Transaction Plugins")
