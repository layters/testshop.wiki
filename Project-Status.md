May 12 2023
------

I've been taking a break from GUI development for the past several weeks so I could focus on developing the p2p network and so far, I've managed to create a fully functional RPC server that can handle requests from multiple clients concurrently. The IPC server is complete as well and it allows a single client (i.e. the local GUI client) to communicate with the local daemon server.

The part I had the most trouble with was the DHT network which consists of a node that acts as a server in the DHT network and handles peer discovery as well as data storage. Both the IPC client and any outside node can interact with the local node.
So far, I've been able to test out the DHT network a bit. To get the network up and running, I just need to set up a bootstrap node and hardcode it into the software. The only obstacle I am facing now is how to connect to my local node via my public IP address rather than the loopback address (AKA "127.0.0.1") .
Once I can accomplish this then I can actually go live with neroshop, but I need help with this so if anyone out there can help me then it would be highly appreciated.

I still don't know how to make my `monerod` into a public node that can be accessed from any outside computer. I think this would be a first step for me in establishing a truly peer-to-peer network.

May 25 2023
------
UPDATE: Throughout the past few weeks, I've been making a lot of progress implementing a peer-to-peer network, doing nothing but research and coding non-stop. So far there is a basic bootstrapping method in which all nodes contact one or more hard-coded bootstrap nodes via a `ping` message and once they've received a reply, the new node then proceeds to send a `find_node` message to the bootstrap node to retrieve a list of nodes that have also contacted the bootstrap node. The new node then contacts the `k` closest nodes in the list and if they respond, the new node adds the nodes into its own routing table. The other nodes in the list also add the new node to their own routing table.
As more new nodes `join` the network, they can continue to build up their routing table with the nodes closest to their id.
This protocol is based on the Kademlia DHT (Distributed Hash Table).

Node periodic health checking has also recently been implemented to ensure that all nodes are healthy and to maintain a stable network.

There is still more work to do. Such as NAT traversal and automatic port forwarding for nodes that don't have opened ports. UPnP is being considered in order to allow nodes without port forwarding to join the network.

### Testing RPC

To run the RPC server, use the following command:
```
./neromon --enable-rpc
```

Then you can open a browser and test the RPC network by typing `http://127.0.0.1:57741` in the address bar.

A JSON-RPC error response should appear.



### Testing IPC

To run the IPC server normally, use the following command:
```
./neromon
```
This should start up the IPC server. Then you can proceed to launch neroshop-console, which will act as the client and then send a message to the IPC server:
```
./neroshop-console
> send
```

From there, you should receive a pong message back from the server.

### Testing DHT

To start the network, you must run your node as a bootstrap node:
```
./neromon --bootstrap
```
Then in another terminal tab or window, open up neromon again, but this time without the bootstrap option:
```
./neromon
```

The bootstrap node should then receive a `ping` and will respond with a `pong`. On receiving a ping, the bootstrap node will add the sender node to its own routing table. The sender node will also add the bootstrap node to its own routing table as soon it receives the pong from the bootstrap node.

Afterwards, the sender node will send a `find_node` message to the bootstrap node and the bootstrap node will respond with a `nodes` message containing the closest nodes in the bootstrap node's routing table, which the sender node will also store in its own routing table.

The is what is called the `join` process and it will be how all nodes join the network.