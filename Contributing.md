Here are the many ways that you can contribute to this project:

- Creating [pull requests](https://github.com/larteyoh/testshop/pulls) that solve issues labeled [`urgent`](https://github.com/larteyoh/testshop/issues?q=label%3Aurgent+), which are the highest priority issues and are required for the project to move forward. These issues may include a bounty reward as well (when I'm not broke).

- [Try out](#testing) and report any bugs or vulnerabilities found in the software as a GitHub [issue](https://github.com/larteyoh/testshop/issues).

- Support the neroshop network by volunteering to become a seed node (once the network goes live).

- Donate to feed the dev as I'm unemployed and constantly hungry 😿 ...

**Please refer to [the coding guidelines](https://github.com/larteyoh/testshop/wiki/Coding-guidelines) if you would like to contribute code but not sure how or where to get started.**



# Testing

## Testing GUI
To run the GUI application, use the following command:
```
./neroshop
```
By default, the GUI runs the daemon in a separate detached process so there's no need to worry about that unless you're using the CLI (`neroshop-console`), but it is recommended to run the daemon in a separate terminal before launching the GUI application for the sake of "separation of concerns" (makes it easier to debug).

The GUI should automatically detect whether the daemon is running in the background or not, in case you choose to launch the daemon from a separate terminal.

> [!Note]
> _**Both `neroshop` and `neroshop-console` cannot be opened simultaneously as the local IPC server only accepts a single client connection at a time.**_



## Testing RPC

To run the RPC server, use the following command:
```
./neroshopd --enable-rpc
```

Then you can open a browser and test the RPC network by typing `http://127.0.0.1:50882` in the address bar.

A JSON-RPC error response should appear.



## Testing CLI

To run the IPC server normally, use the following command:
```
./neroshopd
```
This should start up the local IPC server. Then you can proceed to launch `neroshop-console`, which will act as the client and then send a `get` request to the IPC server:
```
./neroshop-console
> get status
```

From there, you should receive a response back from the server.



## Testing DHT

> This only applies to pre-SAMv3 integrated neroshop:

If you would like to stress test the network locally, you must add localhost to the list of seed nodes found in [src/neroshop_config.hpp](https://github.com/layters/testshop/blob/main/src/neroshop_config.hpp#L116) like this: `{"127.0.0.1", NEROSHOP_P2P_DEFAULT_PORT}` and then rebuild the project to apply the changes.
After that, you can spawn multiple instances of `neroshopd`. The first instance will of course be assigned the role of a seed node.
The GUI will only connect to a random non-hardcoded daemon instance. You may create listings, send messages, and terminate daemon instances. As long as at least one daemon instance has the data stored in its own hash table, the data can be fetched.


### Running a (hardcoded) seed node
It is **highly** recommended to run seed nodes in their own separate terminal from the GUI or CLI terminal. Seed nodes cannot interact with the GUI or CLI clients through the IPC server. Only regular nodes can interact with the GUI and CLI clients. 
To use the GUI or CLI, a seed node operator must run a second daemon instance.


### Dynamic bootstrapping
To start the network, you must run your node as a bootstrap node (assuming your node's IP is not hard-coded into the software):
```
./neroshopd --bootstrap
```
This lets the initial seed nodes and regular nodes know that you want to identify your node as a bootstrap node.


### The joining process
The seed node(s) should then receive a `ping` and will respond with a `pong`. On receiving a ping, the seed node(s) will add the sender node to its own routing table. ~The sender node will also add the seed node(s) to its own routing table as soon as it receives the pong from the seed node(s)~.

Afterwards, the sender node will send a `find_node` message to the seed node(s) and the seed node(s) will respond with a `nodes` message containing the closest nodes in the seed nodes' routing table, which the sender node will also contact and then store in its own routing table.

The is what is called the `join` process and it will be how all nodes join the network.


### Seed node recovery
When a node "joins" the network, it connects to a few or several hardcoded seed nodes.
A hardcoded seed node cannot join the network. Instead they create or "start the network".
When a seed node dies due to an outage or other issue, its network becomes isolated from the wider network and its connected nodes become unreachable. The moment the seed node comes back online, it will attempt to rebuild its routing table to re-connect with the isolated nodes that it once lost so that when new nodes join the network through the seed node, it can share its routing table with the newly joined nodes.

### Privacy of nodes
Currently, clearnet IP addresses are being used but once i2p SAMv3 integration is completed, all nodes (both seednodes and regular nodes) will be identified with eepsite addresses (i2p addresses), which will protect users' location and allow peers to remain anonymous.

It is also safe to run a seednode as seednodes will be anonymized with i2p addresses and seednodes do not participate in message forwarding nor data storing. Instead they act as entry points for new nodes joining the network. Seed nodes will store i2p addresses on disk, in order to recovery after experiencing an outage or other technical issues.


### Data removal
It is impossible to remove data from the neroshop DHT network unless the data was originally created with a **fixed** expiration date. Data such as listings can only have its quantity reduced to zero if they did not originally have an expiration date.
Expired data will be invalidated and blocked from being stored and nodes will periodically scan their hash table data to purge any expired data, reducing the presence of the data and eventually removing the data permanently from the DHT network.


### Running a public node
To run a public node, you must include the `--public` flag when starting the daemon:
```
./neroshopd --public
```

**Be sure that port forwarding is enabled on your machine in order for other nodes to find your node on port `50881`.**

Another thing: You can also run a public RPC server by combining the `--rpc` and `--public` flags.



# Releasing
## AppImage
### Prerequisites
In order to generate AppImage files for use on all Linux distributions, the following is required:
- [`linuxdeploy`](https://github.com/linuxdeploy/linuxdeploy/releases)
- [`AppImageKit`](https://github.com/AppImage/AppImageKit/releases)


### Generating AppImages from native binaries
Assuming you've already built all of the external libraries from `external/`, you can proceed to build neroshop

If you have already built the neroshop binaries, you may need to `clean` the Makefile and remove the CMake-related files before we can proceed.

First, lets make sure we are inside the `build` directory within the project's root directory:
```
cd build
```

Now we can build neroshop in preparation for the AppImage generation:
```sh
# configure build system
# the flags below are the bare minimum that is needed, the app might define additional variables that might have to be set
cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release -DNEROSHOP_BUILD_CLI=1
 
# build the application on all CPU cores
make -j$(nproc)
 
# now "install" resources into future AppDir
make install DESTDIR=neroshopd.AppDir
make install DESTDIR=neroshop.AppDir
make install DESTDIR=neroshop-console.AppDir

# remove all excess/unnecessary files
sudo rm 'neroshopd.AppDir/usr/bin/neroshop' 'neroshopd.AppDir/usr/bin/neroshop-console' 'neroshopd.AppDir/usr/share/applications/neroshop.desktop' 'neroshopd.AppDir/usr/share/applications/neroshop-console.desktop'
sudo rm 'neroshop.AppDir/usr/bin/neroshopd' 'neroshop.AppDir/usr/bin/neroshop-console' 'neroshop.AppDir/usr/share/applications/neroshopd.desktop' 'neroshop.AppDir/usr/share/applications/neroshop-console.desktop'
sudo rm 'neroshop-console.AppDir/usr/bin/neroshopd' 'neroshop-console.AppDir/usr/bin/neroshop' 'neroshop-console.AppDir/usr/share/applications/neroshopd.desktop' 'neroshop-console.AppDir/usr/share/applications/neroshop.desktop'
```

Run the following command to copy the required shared libraries to AppDir:
```sh
./linuxdeploy-static-x86_64.AppImage --appdir ./neroshopd.AppDir --desktop-file=../assets/neroshopd.desktop
./linuxdeploy-static-x86_64.AppImage --appdir ./neroshop.AppDir --desktop-file=../assets/neroshop.desktop
./linuxdeploy-static-x86_64.AppImage --appdir ./neroshop-console.AppDir --desktop-file=../assets/neroshop-console.desktop
```

Finally, we generate an AppImage from the AppDir:
```sh
./appimagetool-x86_64.AppImage neroshopd.AppDir neroshopd.AppImage
./appimagetool-x86_64.AppImage neroshop.AppDir neroshop.AppImage
./appimagetool-x86_64.AppImage neroshop-console.AppDir neroshop-console.AppImage
```

### References
https://docs.appimage.org/packaging-guide/from-source/native-binaries.html



# Porting to mobile
## Why mobile?
Most of the world, especially the third world uses mobile devices on a daily basis, not desktop or laptop computers. To target this demographic of users means gaining 98% of potential users which is why I want to prioritize mobile devices (specifically Android) first.
If we ever manage to port neroshop to Web then it will be easy to port to mobile. The overall end goal is to add support for mobile devices.

## Plan to port to mobile
From what I know, [monero-cpp](https://github.com/monero-ecosystem/monero-cpp) is compiled to monero-javascript (monero-ts) so we could ask woodser for more information on how to do the same with neroshop.

At least 80% of neroshop's dependencies are bundled as submodules, built from source then linked to statically with OpenSSL, Qt/QML, and monero dependencies as the 20% of neroshop dependencies that are installed manually and linked to dynamically.
I dunno for sure but I think the fact that neroshop depends on fewer shared libraries will make it easier to port.

i2pd also has an android port which can be found [here](https://github.com/PurpleI2P/i2pd-android). There is also instructions on [how to build i2pd on Android](https://i2pd.readthedocs.io/en/latest/devs/building/android/).



# Policy Statements

## Promotion & Advertising

- This project is not actively advertised by the maintainer.
- If you would like to promote or share this project, you are welcome to do so on your own discretion.

## Feature Requests

- To request a new feature, please submit an issue on the GitHub repository.
- Make sure to provide a clear description of the feature and the problem it solves.
- Before submitting, please check if a similar request already exists to avoid duplicates.

## Bug Reports

- Bugs should also be reported as GitHub issues.
- Please include steps to reproduce, expected behavior, and actual behavior.

## Pull Requests

- Pull requests are welcome!
- Please follow the project's coding style and test your changes before submitting.
- Include a description of the change and link to any related issues.

## Code of Conduct

- Be respectful and considerate in all interactions.
- Maintain a welcoming and inclusive environment.

Thank you for helping improve the project!

---

*This document may be updated as the project evolves.*