# What is the k2hdkc? [![To Japanese](en.png "Home_jpn")](Home_jpn)
k2hdkc(**k2h**ash based **d**istributed **k**vs **c**luster) is a free and open-source distributed KVS(Key Value Store) clustering system created in Yahoo! JAPAN.

# Background
After years of using various distributed KVS products in Yahoo! JAPAN, we need to improve performance and enhance availability, scalability and ease of use. Therefore, we have developed the `k2hdkc` and succeeded in reducing the operational cost while maintaining the performance of [`k2hash`](https://github.com/yahoojapan/k2hash/wiki) and the scalability and availability of [`chmpx`](https://github.com/yahoojapan/chmpx/wiki). We have already open-sourced [`k2hash`](https://github.com/yahoojapan/k2hash/wiki) and [`chmpx`](https://github.com/yahoojapan/chmpx/wiki)  in 2016 which are the heart of `k2hdkc`.
* [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)  
The key-value store library for handling lots of key, large data size, high performance and many original function.
* [`chmpx`](https://github.com/yahoojapan/chmpx/wiki)  
The data exchange through networks with each node by POSIX Message Queue(MQ) with consistent hashing system.

# Overview
More than one server node becomes one `k2hdkc` cluster. Server nodes in the cluster communicate with the client application using a driver library program that implements the `k2hdkc` API.

![Figure.1](Home_fig1.png "Overview")
*Figure 1 Overview*

A server node is based on the following three components:

* [`chmpx`](https://github.com/yahoojapan/chmpx/wiki)  
[`chmpx`](https://github.com/yahoojapan/chmpx/wiki) processes accept a series of communication commands from client driver library to the `k2hdkc`.
* `k2hdkc`  
`k2hdkc` processes receive client requests via [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) and handle them and manage [`k2hash`](https://github.com/yahoojapan/k2hash/wiki) database files.
* [`k2hash`](https://github.com/yahoojapan/k2hash/wiki)  
[`k2hash`](https://github.com/yahoojapan/k2hash/wiki) database files store data.

A client application is based on the following 2 components:
* [`chmpx`](https://github.com/yahoojapan/chmpx/wiki)  
A [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) process provides durable network communications in case of cluster node failure.
* A client process with the `k2hdkc` driver library.  
A client process using a driver library program that implements the k2hdkc API sends communication commands to a `k2hdkc` server process.

## Availability
Every node in the cluster has the same role and data is evenly distributed among the nodes in the `k2hdkc` cluster. By default,
* The value of the [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) DELIVERMODE configuration parameter is `hash`.
  * This means the server containing a key is determined by the hash value of the key and the number of server nodes in the cluster.
  * In the following document, the server is called **main server node**.
* The [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) REPLICA setting is `1`, and the data is stored on the main server node and a replica node.
  * The **replica node** is determined by clockwise of the **main server node**.

Even if [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) detects an unreachable node in the cluster, [`chmpx`](https://github.com/yahoojapan/chmpx/wiki) knows that it can still reach another node with the data of the unreachable node. Therefore, `k2hdkc` maintains high availability.

## Consistency
In order to ensure data consistency at the time of recovery of the main server node from transient node failures, it automatically restores only data that it doesn't have from a replica node. We call this function as **Automatic Merge**.

Note: You can specify more than `1` REPLICA setting. If `1`, the replica node is one, but if `2`, the replica node is two units.

When increasing or decreasing server nodes of the cluster, the data held by each server node is automatically relocated. This function is called **Automatic Scaling** function. The Automatic Scaling function is implemented using the same function as **Automatic Merge**.

## Storage
 [`k2hash`](https://github.com/yahoojapan/k2hash/wiki) is a storage implementation of the `k2hdkc` clustering system. [`k2hash`](https://github.com/yahoojapan/k2hash/wiki) is greatly related to the functions of `k2hdkc`.

[`k2hash`](https://github.com/yahoojapan/k2hash/wiki) has three types of storage.
* on memory
  * Fastest read and write access guaranteed.
  * Transient data store.
    Data will be discarded when `k2hdkc` process has died.
  * Cost of data synchronization between replica nodes after a server process getting up again is expensive because all data should be restored.
* mmap an entire file
  * Fastest read and write access guaranteed.
  * Persistent data store.
  * Cost of data synchronization between replica nodes is probably reasonable because no need to get whole data but only updated data while the process is dead should be recovered.
* mmap just part of a file
  * Suitable for large file read and write access.
  * Persistent data store.
  * Cost of data synchronization between replica nodes is probably reasonable because no need to get whole data but only updated data while the process is dead should be recovered.
