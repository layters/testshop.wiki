## Overview
The neroshop code base is divided into 4 parts for flexibility, readability and just keeping the code organized.
- [`console`](https://github.com/larteyoh/testshop/tree/main/src/console): contains the code for the neroshop command line interface (CLI), also known as `neroshop-console`
- [`core`](https://github.com/larteyoh/testshop/tree/main/src/core): contains the core functionality of neroshop
- [`daemon`](https://github.com/larteyoh/testshop/tree/main/src/daemon): contains the code for the neroshop daemon executable, also known as `neroshopd`
- [`gui`](https://github.com/larteyoh/testshop/tree/main/src/gui): contains the code that interfaces with [`QML`](https://github.com/larteyoh/testshop/tree/main/qml), a JavaScript-like language through the `Qt` C++ library and interacts with the GUI.

The `core` directory is also divided into sections:
- [`.`](https://github.com/larteyoh/testshop/tree/main/src/core/): the root directory
- [`crypto`](https://github.com/larteyoh/testshop/tree/main/src/core/crypto): contains cryptographic algorithms such as SHA-256 hash functions and public-key encryption algorithms like RSA.
- [`database`](https://github.com/larteyoh/testshop/tree/main/src/core/database): contains code for specific databases such as sqlite3 or lmdb
- [`market`](https://github.com/larteyoh/testshop/tree/main/src/core/market): contains marketplace-specific code that have to do with products, listings, orders, etc.
- [`network`](https://github.com/larteyoh/testshop/tree/main/src/core/network): contains code for privacy networks such as Tor and i2p.
- [`price`](https://github.com/larteyoh/testshop/tree/main/src/core/price): contains APIs from several cryptocurrency price aggregators and cryptocurrency exchanges used for fetching currency prices.
- [`protocol`](https://github.com/larteyoh/testshop/tree/main/src/core/protocol): contains code for certain types of protocols
- [`tools`](https://github.com/larteyoh/testshop/tree/main/src/core/tools): contains helper and utility code
- [`wallet`](https://github.com/larteyoh/testshop/tree/main/src/core/wallet): contains the different kinds of blockchain wallets supported by neroshop

The entire source code can be found in the [`src/`](https://github.com/larteyoh/testshop/tree/main/src) folder and the code for the user interface can be found in the [`qml/`](https://github.com/larteyoh/testshop/tree/main/qml) folder.

## Naming conventions
### Naming conventions - snake_case vs camelCase
You may use `snake_case` any where in the code but `camelCase` is only allowed in the [`gui`](https://github.com/larteyoh/testshop/tree/main/src/gui) and [`qml`](https://github.com/larteyoh/testshop/tree/main/qml) code.
Variable names should also be in `snake_case` form though it is not required in the `gui` and `qml` portion of the codebase.

### Naming conventions - files
File names should be lowercase and file names containing separate words should be separated using
an underscore `_`.

All `cpp` files should have a header file, with files containing a `main` function being the `exception` to the rule. Headers do not need their own `cpp` files.

## Include order and placement

Place the minimum necessary includes into a header file, as anyone else who uses that header will be forced to `#include` all of them too. In larger projects, this leads towards slower builds, dependency issues, and all sorts of other nastiness.

Any includes not used in the header file, but used in the source file should be added to the source file instead.

Use forward declaration when necessary.

_Header files should be included in the particular order (__This won't be enforced though so ignore if you want__):_
```
    1. hpp file corresponding to this cpp file (if applicable)
    1.1. A blank line
    2. headers from the same component,
    2.1. A blank line
    3. headers from other components (third party)
    3.1. A blank line
    4. system headers (with C system headers being first and C++ system headers being last)
```

## Namespace usages
- Never use `using namespace std;` as naming conflictions could occur. Use `std::` instead. This applies to all namespaces.
- Namespaces must be `lowercase` and namespaces containing separate words should be separated using
an underscore `_`.

## Macros
Pretty much all macros are defined in [`src/neroshop_config.hpp`](https://github.com/layters/testshop/blob/main/src/neroshop_config.hpp).

## Indentation
`4` spaces for each line of code. No tabs allowed.



## Changing parts of the code
**version changes**:

```
only change these parts of a version under the following circumstances:

major - when there are many breaking changes that may not be backwards compatible
minor - when a new feature (e.g. new function) is added
patch - when a bug is fixed in existing function(s)
```

- src/core/version.hpp
- CMakeLists.txt: `line 7,8,9` 
- meson.build: `line 1`



**wallet type changes**:

- src/core/wallet/wallet.cpp: `line 19`
- src/core/protocol/p2p/node.cpp: @ `verify()` function



**default restore height changes**:

- src/core/wallet/wallet.cpp
- qml/pages/MainPage.qml



## Branches
- [**main**](https://github.com/layters/testshop/tree/main): The main branch in which `STABLE` releases are derived from
- [**backup**](https://github.com/layters/testshop/tree/backup): The development branch that the main branch merges pull requests from
- [**clearnet**](https://github.com/layters/testshop/tree/clearnet): The preserved clearnet version of neroshop



## Reminder
Files from `console`, `daemon`, and `gui` can all depend on files from `core` but `core` must never depend on either of them.

Most importantly, `core` MUST NOT depend on `Qt` as it is intended to be solely used for the user interface and the GUI library can be replaced at anytime.
