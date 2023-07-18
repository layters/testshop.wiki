Daemons
-------
The backend consists of a single daemon executable, the main daemon server, `neromon` which consists of three separate threads: a `dht_thread` that performs peer discovery and data storage via a UDP-based DHT node and an `ipc_thread` that handles the communication between the local daemon server and GUI client, and finally, a `rpc_thread` which is solely used for processing JSON-RPC requests from outside clients and can be used as an API.

_The `ipc_thread` server and client are based on `TCP` (Transmission Control Protocol) as well as the `rpc_thread` server while the `dht_thread` uses `UDP` (User Datagram Protocol)_

By default the P2P (or DHT) server binds to port 50881 while the RPC server binds to port 50882.
The IPC server binds to port 57740.

The GUI client, `neroshop` starts the daemon automatically on launch so there is no need to start the daemon manually. As for the command line interface, `neroshop-console`, the daemon must be manually started before opening the CLI.

Accounts
--------
Due to the decentralized nature of the neroshop application, account credentials such as passwords are neither used nor stored in any database. Instead, primary `Monero` addresses are stored in the DHT and are used as an identifier for each user. Your Monero private keys are never stored of course, so that means it is the responsibility of the user to ensure that their private keys are kept in a safe and secure place where it can be easily accessed whenever it is required to login. 

Wallet files (`.keys`) are generated during the registration process so it is very important that you set a strong password to prevent any entity with access to your computer from stealing your funds.

### Display names
Additionally, upon registration, users can set an optional display name if they prefer to. The display name will be associated with the user's monero address (ID) and also stored in the DHT. A display name helps to make neroshop more user-friendly in my opinion.

### Avatars
Users can also upload their own avatars. Supported image formats include `png`, `jpeg`, `bmp`, `gif`, and `svg`. Images will be scaled down to 200x200 pixels.

### Encryption Keys
On registration, RSA-4096 public and private key pairs are automatically generated and saved locally on the machine that is currently running neroshop. These keys will be used for encryption and decryption messages containing sensitive information such as your shipping address, legal name, and contact information.
A copy of your public key is stored in the DHT, but not the private key.
This means you must backup your RSA private keys whenever you have the chance and make sure not to lose it.

Marketplace
-----------
Neroshop is a multi-vendor marketplace where all users can list their own products and set their properties and attributes. There are an abundance of options you can apply to your product listing so you'll almost never have a problem with finding an attribute that your product needs to have set.

### Products
Products and listings were once two separate pieces of data, but have now been merged so each listing contains a product. All listings will have their own UUID (Universally Unique Identifier) to ensure that the DHT key for each listing is unique.

Products can have several properties as listed below:
```
- id or uuid
- name
- description
- attributes:
    color
    size
    weight
    material
    dimensions
    brand
    model
    manufacturer
    country_of_origin
    warranty_information
    product_code
    style
    gender
    age_range
    energy_efficiency_rating
    safety_features
    quantity_per_package
    release_date
- category / subcategory
- tags (optional)
```

### Listings

### Carts
For now carts can be stored in encrypted form within the DHT and also stored locally in an sqlite3 database file, but very soon carts will only be able to be stored locally for privacy reasons and for the sake of the performance and scalability of the DHT. Cart data can be exported and imported so that whenever you run neroshop on a different system or device, you'll still have access to your cart data.

While the shopping cart is a multi-vendor cart, it is generally recommended to place separate orders requests for products sold by different sellers.

### Orders
Sellers will be notified the moment a user places an order request. Orders can be paid in `Monero`. There are three payment options paying customers can choose from: `Escrow`, `Multisig`, and `Finalize`. More information on the payment options can be found [here](https://github.com/larteyoh/testshop/wiki/FAQ#what-payment-options-are-supported). Also, there are two different delivery methods: `Delivery`, for regular shipping and `Pickup` which is ideal for when a Seller is located in the same area as the customer. Sensitive information such as shipping addresses will be `encrypted` using the seller's RSA or PGP public key which can be retrieved from the DHT and must be decrypted by the seller using their private key, which is stored locally on the seller's device.

### Favorites (wishlists)
Users can "favorite" an item or service that they like or just want to save for later. Just like with cart data, wishlist data will be stored locally on the user's device, but can be exported and imported in case the user switches to a different system or device.


## Rating system
Users can rate products that they have purchased or rate sellers whom they have purchased from. Both product and seller ratings will be automatically signed with a user's private keys which will generate a one-time signature that will be checked periodically to verify the legitimacy of the rating and to ensure that the signature belongs to the user running the app.

### Product ratings
Only products purchased by users can be reviewed by those users. Products can be given a star rating ranging from 1 to 5 stars (from worse to excellent).

### Seller ratings
Sellers can also receive ratings from users that have previously made purchases from them. Sellers can be given a score rating ranging from 0 to 1, with 0 being a negative rating and 1 being a positive rating. This type of rating system may be strict but it does encourage sellers to not scam or deceive their customers or else their rating will go down very quickly.



## Categories


## Digital signatures
All accounts and listings will be automatically signed using your Monero private keys. This helps to verify that the ownership of the data belongs to the user whenever the user wants to modify the data.


## Search and Indexing
- Products can be searched via their name, category, tags, product codes.
- Sellers can be searched via their monero addresses ~~and display names~~.
- Orders can be searched via their uuids.

All bootstrap nodes will act as a centralized indexing service, storing all keyword + DHT key mappings. Regular nodes will also store the same indexing data. So basically forming a Hybrid indexing system.

Indexing data is stored in the local SQLite database file for quicker access and to perform efficient search operations using SQLite's FTS5 (Full-text Search 5) feature.

DHT Keys that have gone lost or missing will be deleted from a user's database file.




Data serialization
------------------
A serialized product would look something like this:
```
{
    "attributes": [
        {
            "color": "yellow",
            "product_code": "00045496882303",
            "size": "lite",
            "weight": 0.61
        },
        {
            "color": "gray",
            "product_code": "00045496882280",
            "size": "lite",
            "weight": 0.61
        },
        {
            "color": "turquoise",
            "product_code": "00045496882266",
            "size": "lite",
            "weight": 0.61
        },
        {
            "color": "coral",
            "product_code": "00045496882662",
            "size": "lite",
            "weight": 0.61
        },
        {
            "color": "blue",
            "product_code": "00045496882716",
            "size": "lite",
            "weight": 0.61
        }
    ],
    "category_id": 0,
    "code": "my_product_code",
    "description": "A really fun gaming system",
    "id": "my_product_uuid",
    "name": "Nintendo Switch Lite",
    "tags": [
        "video games",
        "nintendo",
        "switch lite"
    ]
}
```
Serialized data will ~~not~~ be stored in the DHT in JSON form ~~but in `binary` form via msgpack rather.~~
~~Each data will be associated with a `key`, which represents the SHA-256 `hash of the data` taken from its `JSON` form~~.