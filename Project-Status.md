May 12 2023
------

I've been taking a break from GUI development for the past several weeks so I could focus on developing the p2p network and so far, I've managed to create a fully functional RPC server that can handle requests from multiple clients concurrently. The IPC server is complete as well and it allows a single client (i.e. the local GUI client) to communicate with the local daemon server.

The part I had the most trouble with was the DHT network which consists of a node that acts as a server in the DHT network and handles peer discovery as well as data storage. Both the IPC client and any outside node can interact with the local node.
So far, I've been able to test out the DHT network a bit. To get the network up and running, I just need to set up a bootstrap node and hardcode it into the software. ~~The only obstacle I am facing now is how to connect to my local node via my public IP address rather than the loopback address (AKA "127.0.0.1") .
Once I can accomplish this then I can actually go live with neroshop, but I need help with this so if anyone out there can help me then it would be highly appreciated.~~

~~I still don't know how to make my `monerod` into a public node that can be accessed from any outside computer. I think this would be a first step for me in establishing a truly peer-to-peer network.~~

Edit: I've figured out how to forward my port, so now I can run my own neroshop bootstrap node that anyone can connect to through my public IP address.


May 25 2023
------
UPDATE: Throughout the past few weeks, I've been making a lot of progress implementing a peer-to-peer network, doing nothing but research and coding non-stop. So far there is a basic bootstrapping method in which all nodes contact one or more hard-coded bootstrap nodes via a `ping` message and once they've received a reply, the new node then proceeds to send a `find_node` message to the bootstrap node to retrieve a list of nodes that have also contacted the bootstrap node. The new node then contacts the `k` closest nodes in the list and if they respond, the new node adds the nodes into its own routing table. The other nodes in the list also add the new node to their own routing table.
As more new nodes `join` the network, they can continue to build up their routing table with the nodes closest to their id.

This protocol is based on the Kademlia DHT (Distributed Hash Table).

Node periodic health checking has also recently been implemented to ensure that all nodes are healthy and to maintain a stable network.

There is still more work to do. Such as NAT traversal and automatic port forwarding for nodes that don't have opened ports. UPnP is being considered in order to allow nodes without port forwarding to join the network.


June 6 2023
------
Neroshop will no longer use the local SQLite database as the primary method for storing and transferring product listings, user accounts, and orders. Obviously that won't make neroshop decentralized as the data is only stored locally and no one else but the user has access to that data. Instead, all that information will be stored on the DHT network, which means that if the node responsible for storing your data goes offline then your data is lost forever and also, if you are the only node in the network and you decide to take your node offline, then your data is also gone for good. To combat this issue, nodes will continue to run in the background even when the client closes the GUI application. This will keep the data alive temporarily. Also, every `x` hours, your node's data will be republished to the `k` neighboring nodes or the nodes with an id that is closest to the key. In addition to that, data is automatically republished to the network upon closing the GUI application.

The only use for the local SQLite database is for mapping search terms to their corresponding DHT keys (representing a SHA-3-256 hash). 
Basically, When a node receives a `put` request from another node wanting to store its data, the receiving node creates an index of the key-value pair data from `put` request and stores it in its hash table. This indexing data is also permanently stored in the local SQLite database and is utilized for advanced and efficient searches. We've taken a hybrid approach where both the DHT is used to transfer and receive data while the SQLite database is used for performing searches and mapping keys to human-readable text to make it easier for users to lookup products and services using only human-readable search terms and without the need of having direct knowledge of the corresponding DHT keys.

The good thing about DHT network is that the more peers in the network, the less likely you are to lose your data, so make sure to support the network by running a neroshop node! :wink:


June 8, 2023
------
The DHT network is nearing completion. I'd say its pretty functional. The only issue is there are no bootstrap nodes in the network lol.
Also, I haven't fully transitioned from SQLite to DHT so that may take a while. I have to complete writing the GUI as well. Once I've completed the GUI then perhaps the platform will get more users which means more nodes will support the network by joining the network and keeping it alive.

Another thing. Distributed indexing has been implemented which means that it will be easier to lookup products by their names, categories, location, seller ids etc. The search engine is very basic but I intend on improving it later on.

June 18 2023
------
Before, all we had was a little GUI and no P2P backend, but now we have the P2P backend but an unfinished GUI. Right now, I lack the motivation to continue working on the GUI. It's filled with some issues and bugs. I would like help with those and if I can't figure out a way around these issues, I don't know if I should even continue with the GUI development. Maybe I just need more to to learn and research QML, I dunno 🤷🏿. I still have 6 pages to complete?

There is also a lack of marketing. This project's existence won't be known and the app will be DOA (dead-on-arrival) without good and constant marketing.


June 29 2023
------
Although I've "developed" a decentralized P2P network, there's no way to truly test it without external computers. And I only have one computer. I'll need to wait until I have enough money to buy a second one so I can actually stress test the network and see if the network works as intended and how well the network scales/performs.
There's no marketing for this project so barely anyone knows of it which makes it harder to get volunteers to run bootstrap nodes. I can't run a bootstrap node either because my computer's internal IP changes frequently and at random, un-doing my manual port forwarding configuration. This makes it almost impossible to run a bootstrap node. The `miniupnp` automatic port forwarding library doesn't work for me at all even with UPnP enabled on my router. I'm not sure if it will work on someone else's computer. I really don't know what to do at this point.

The only thing you can do now with the GUI application is list products. That's it. There's no cart page, no order checkout page or escrow system yet because the GUI development is far from completion.
Maybe I should take a really long break from this. I spend too much working on this project, yet barely make any progress on it. I will probably come back someday dunno when or not.

Honestly, I'm ready to call it quits. I'm just a one-person team working on an extremely difficult and time-consuming project like a decentralized marketplace with no help from anyone. And this isn't even a fork of another project. It's been created from scratch, from nothing. I simply don't possess the knowledge or skills for something like this. Well, it was fun while it lasted ...