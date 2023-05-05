Daemons
-------
The backend consists of two daemon executables, the main daemon server, `neromon` which consists of two separate threads: a `peer_thread` that performs peer discovery via a UDP-based DHT node and an `ipc_thread` that handles the communication between the local daemon server and GUI client.

_The `ipc_thread` server and client are based on `TCP` (Transmission Control Protocol) while the `peer_thread` uses `UDP` (User Datagram Protocol)_

The second executable is the `rpc_daemon` which is solely used for processing JSON-RPC requests from outside clients and can be used as an API.

Accounts
--------
Due to the decentralized nature of the neroshop application, account credentials such as passwords are neither used nor stored in any database. Instead, `Monero` addresses are stored in the DHT and are used as an identifier for each user. Your Monero private keys are never stored of course, so that means it is the responsibility of the user to ensure that their private keys are kept in a safe and secure place where it can be easily accessed whenever required. 

Wallet files (`.keys`) are generated during the registration process so it is very important that you set a strong password to prevent any entity with access to your computer from stealing your funds.

### Display names
Additionally, upon registration, users can set an optional display name if they prefer to. The display name will be associated with the user's monero address (ID) and also stored in the DHT. A display name helps to make neroshop more user-friendly in my opinion.

### Avatars
Users can also upload their own avatars. Supported image formats include `png`, `jpeg`, `bmp`, `gif`, and `svg`. Images cannot exceed `256` KB (kilobytes) in size.

Marketplace
--------
Neroshop is a multi-vendor marketplace where users (or vendors) can list their own products

### Products

### Listings

### Carts

### Orders

## Rating system
Users can rate products that they have purchased or rate sellers whom they have purchased from. All ratings will be automatically signed with a user's private keys which will generate a signature that will be checked periodically to verify the legitimacy of the rating and to ensure that the signature belongs to the user running the app.

### Product ratings
Only products purchased by users can be reviewed by those users. Products can be given a star rating ranging from 1 to 5 stars (from worse to excellent).

### Seller ratings
Sellers can also receive ratings from users that have previously made purchases from them. Sellers can be given a score rating ranging from 0 to 1, with 0 being a negative rating and 1 being a positive rating. This type of rating system may be strict but it does encourage sellers to not scam or deceive their customers or else their rating will go down very quickly.