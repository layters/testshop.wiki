May 12 2023
------

I've been taking a break from GUI development for the past several weeks so I could focus on developing the p2p network and so far, I've managed to create a fully functional RPC server that can handle requests from multiple clients concurrently. The IPC server is complete as well and it allows a single client (i.e. the local GUI client) to communicate with the local daemon server.

The hardest part I had the most trouble with was the DHT network which consists of a node that acts as a server in the DHT network and handles peer discovery as well as data storage. Both the IPC client and any outside node can interact with the local node.
So far, I've been able to test out the DHT network. To get the network up and running, I just need to set up a bootstrap node and hardcode it. The only obstacle I am facing now is how to connect to my local node via my public IP address rather than the loopback address (AKA "127.0.0.1") .
Once I can accomplish this then I can actually go live with neroshop, but I need help with this so if anyone out there can help me then it would be highly appreciated.

I still don't know how to make my monerod into a public node that can be accessed from any outside computer. I think this would be a first step for me in establishing a truly peer-to-peer network.

### Testing RPC

To run the RPC server, use the following command:
```
./neromon --enable-rpc
```

Then you can open a browser and test the RPC network by typing `http://127.0.0.1:57741` in the address bar.

A JSON-RPC error object should appear.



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