# Architecture
This is the second revision of the ClientWarden Architecture.

## Introduction and Goals
ClientWarden is designed to be a *secure*, *visually appealing*, *well designed*, *lightweight* and *platform specific* alternative to the default Bitwarden Client which is based on Electron. The goal is a native alternative to Bitwarden, with the same features at a fraction of the resources.

### Requirements
ClientWarden must be able to manage vault items, sync with BitWarden and have security features (such as a password generator, watchtower, etc). These are driven by the inefficient, resource intensive electron BitWarden client and the lack of any currently maintained open-source BitWarden clients. Clientwarden is a native, platform-specific BitWarden client that aims to match the core BitWarden features while being well designed, visually appealing, lightweight and secure. Some functionality (like Passkey Login, Device Login, etc) is still being implemented.

### Quality Goals
| Priority | Goal            | Motivation                                                                  |
|----------|-----------------|-----------------------------------------------------------------------------|
| 1        | Security        | Sensitive data should be protected at all costs. Secrets cannot be leaked.  |
| 2        | Efficiency      | Main reason for ClientWarden to exist.                                      |
| 3        | Maintainability | Must use clean, documented code so that its easy to implement features.     |
| 4        | Reliability     | Must be able to handle any type of exception without crashing or corruption |

## Architecture Constraints

**Techinical Constraints**:
 - Vault must be implemented in C++
 - Vault must be Platform-Independent
 - Built in CMake
 - UI must be Platform-Specific

**Organisational Constraints**:
 - Strict separation between Vault and UI

## Solution Strategy
Clientwarden relies on Botan to store all sensitive data (passwords, etc - no exceptions), extensive loggin, multi-threading and comments for code maintainability

| Goal            | Solution                                                                 |
|-----------------|--------------------------------------------------------------------------|
| Security        | All Sensitive Data must always be held in Botan::secure_vector           |
| Efficiency      | Must use threading for all Vault ops in UI. Reduce expensive operations. |
| Maintainability | Have one comment per func and one per class.                             |
| Reliability     | Store logs in a file and use try, catch for all vault/ui stuff           |

## Building Block View

![](https://raw.githubusercontent.com/Cherrytree56567/ClientWarden/17138a946071b9e837fa098e8e210063b96ea2e3/assets/Diagram.svg)

## Architecture Descisions

### ADR 1: Platform Specific UI, Platform Independant Vault
The official BitWarden Client uses electron to have a consistent UI across multiple platforms, however this uses a ton of resources and doesnt look as clean. The goal of ClientWarden is to be lightweight and efficient. 
All UI code must stay as part of a separate Platform Specific part while the underlying Vault core logic must stay in a Platform Independant part. Each platform gets its own native UI which uses its own UI Bridge to access the Vault Core instead of accessing the Vault Core directly.
Consequences:
 - Takes up lower resources
 - Native UI for each OS
 - Core Logic remains the same for each platform
 - UI must be maintained and built for each platform
 - Increases Development time for UI
 - Requires a stable Bridge to access UI and Vault Core

### ADR 2: Vault Manager handles Vault
ClientWarden will eventually need to support multiple vaults while separating the data from each vault.
`VaultManager` contains an static instance func as well as an array of `Vault` base classes which can hold a derived `Vault`. Each `Vault` manages its own state for login/unlock and contains base classes which will hold `Vault` data. The `VaultManager` will automatically load all `Vault`'s from a JSON file in shared storage to populate a `Vault` array.
Consequences:
 - Allows early support for multiple Vaults
 - Prevents the use of instances in the individual Vault
 - Separates each Vault
 - Creates more abstract classes which may make the codebase more complex

### ADR 3: Strictly use Botan Secure Vectors instead of standard Strings
Passwords or any sensitive information stored in an `std::string` cannot be completely erased from memory as it may be cached or paged or left behind. Botan provides a secure vector that is designed for secure storage of data which can be easily erased.
All data in the Vault must strictly use a Botan `secure_vector` instead of an `std::string`. This doesnt affect the UI since the UI uses its own type of String which will be converted eventually to a Botan `secure_vector`.
Consequences: 
 - Keeps all Vault data secure
 - Data is zero'd on release
 - A bit more difficult to use
 - Should use a check to ensure no `std::string`'s are used

### ADR 4: CMake as the Primary Build System
The Vault must be multi-platform and must be linked against a separate UI per platform using the platform's own native toolchain.
CMake is used as the primary build system to build the Vault Core and the platform-specific UI and link them together.
Consequences:
 - One simple command can be used across multiple platforms
 - Some platforms (eg: Android) require specific build steps which makes the process more complicated

### ADR 5: Builder Style class to modify Items
BitWarden uses multiple item types (login, card, identity, note, ssh key, bank account, drivers license and passport) that contain the same underlying fields (name, note, fields, attachments, etc) but also contain item specific fields.
Vault Items can use a Generic Item Type to modify core fields (eg: name, note, fields, etc) and then use a derived item class (eg: LoginItem) thats based off a derived GenericItemType that requires a template. The templated GenericItemType allows the derived class (eg: LoginItem) to return a derived type (eg: `LoginItem*`) to follow the builder style
Consequences:
 - Allows core item fields to be modified without finding the type
 - Allows Generic Item to be used without having provide a template
 - Encourages code maintainability
 - Requires each item type to be a separate builder class

### ADR 6: Vault Core Separation
The Vault Core requires a bunch of classes to handle a variety of jobs instead of taking on one job to prevent a God Class. Without Separation, the individual Crypto, Network, etc sections intertwine preventing code maintainability.
Separate the Vault into separate parts like `Crypto`, `Network`, `Session`, `Profile`, `Features`, `Sync`, `Settings`, `AutoFill` and `Orchestrator` with restricted dependencies from the vault
Consequences:
 - Avoids a God Class
 - Each class can be tested independently
 - Keeps the code maintainable
 - Creates a massive amount of classes causing a visual learning curve

## Quality Requirements

| Goal            | Solution                                                                 |
|-----------------|--------------------------------------------------------------------------|
| Security        | All Sensitive Data must always be held in Botan::secure_vector           |
| Efficiency      | Must use threading for all Vault ops in UI. Reduce expensive operations. |
| Maintainability | Have one comment per func and one per class.                             |
| Reliability     | Store logs in a file and use try, catch for all vault/ui stuff           |

### Usage Scenarios
These are some example scenarios to determine how the app should behave

#### QS 1: Memory Dump when Unlocked
User's Machine has the app running with the Vault Core active and unlocked.
Attacker with local access dumps process memory
No plaintext sensitive data should be recoverable from the dump except for data exposed to the UI

#### QS 2: Idle ClientWarden Memory Usage vs. BitWarden Memory Usage
User's Machine has the app running with the Vault Core active and unlocked, idle.
Measured after 1min of inactive usage
