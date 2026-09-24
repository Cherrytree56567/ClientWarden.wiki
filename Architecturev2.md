# Architecture
This is the second revision of the ClientWarden Architecture.

<!--
  -- Thanks to ARC42
  -- https://docs.arc42.org/section-1/
-->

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
Clientwarden relies on Botan to store all sensitive data (passwords, etc - no exceptions), extensive logging, multi-threading and comments for code maintainability

| Goal            | Solution                                                                 |
|-----------------|--------------------------------------------------------------------------|
| Security        | All Sensitive Data must always be held in Botan::secure_vector           |
| Efficiency      | Must use threading for all Vault ops in UI. Reduce expensive operations. |
| Maintainability | Have one comment per func and one per class.                             |
| Reliability     | Store logs in a file and use try, catch for all vault/ui stuff           |

## Building Block View

![](https://raw.githubusercontent.com/Cherrytree56567/ClientWarden/17138a946071b9e837fa098e8e210063b96ea2e3/assets/Diagram.svg)

### Vault Manager
The Vault Manager handles multiple Vault's and contains a static instance with some funcs to access, initialise and shutdown all vault(s). It contains an array of `shared_ptr`'s to allow the storage of multiple derived Vault classes to support a multitude of APIs.

### Vault
The Vault is a base class that can be derived per password manager API (eg: BitWardenVault). The Vault then contains a `shared_ptr` of the `Orchestrator`, `Settings`, `Profile`, `Features`, `Sync`, `Crypto`, `Network`, `Session`, `AutoFill`, etc. These `shared_ptr`'s are then set by the derived class which also exposes a getter to access the derived Vault Feature (`Crypto` is an example of a Vault Feature).

### UI Bridge
The UI Bridge allows the UI to access the Vault and vice versa. The UI Bridge prevents the UI from directly accessing the Vault to prevent it from being intertwined (Learnt my lesson from WinUI Dev).

### UI
The UI consists of 3 essential screens, the VaultUI, Login and Unlock which are controlled by the `ClientWardenApp`. This can also be extended to the Settings and About Screens.

### VaultUI
The Vault UI contains 3 essential parts, the NavPanel, ItemsPanel and SidePanel. The NavPanel allows the user to easily filter by item, favorites, folder, etc. The Items Panel contains a Search Bar and displays the list of items to the user. The SidePanel is the main part which allows the user to edit the item.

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
 - Risks the individual UI apps from being outdated with the current Vault API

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
All sensitive data in the Vault must strictly use a Botan `secure_vector` instead of an `std::string`. This doesnt affect the UI since the UI uses its own type of String which will be converted eventually to a Botan `secure_vector`.
Consequences: 
 - Keeps all Vault data secure
 - Data is zero'd on release
 - A bit more difficult to use
 - Should use a check to ensure no `std::string`'s are used
 - Dependencies risk from Botan itself (like CVE's)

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

### ADR 7: Credential Separation
Currently, ClientWarden uses 3 login funcs to login (via password, code or passkey).
Separate the login options into a credential and use a `variant` to use them as one credential.
Consequences:
 - Makes it easier to add more login options
 - Only creates one login func
 - Variant needs to be unwrapped inside func
 - Creates more structs

### ADR 8: Store KDF Params and Salt in Vault
Currently, ClientWarden stores KDF Params and salt in the keychain, which is slow and has a possibility of getting out of sync with the Vault. The Vault JSON also holds these values but are currently unused.
Store/Use KDF Params and Salt in/from the Vault JSON itself to lock both pieces of information with the Vault.
Consequences:
 - Prevents Vault Decryption Data from being out of sync with the Vault
 - It doesnt store the type of KDF required
 - Requires KDF Params + Salt (email) to be stored in plain text

### ADR 9: Store local modified date separately
Currently, whenever a local change is made, the revision date is overridden with the local date.
Store the local revision date separately underneath a `revisionLocal` tag to preserve last sync revision and local revision.
Consequences:
 - Revision Date preserves server's revision date until a successful sync
 - Both changes are detectable
 - Sync needs to account for local revision and old server revision

## Quality Requirements

| Goal            | Solution                                                                 |
|-----------------|--------------------------------------------------------------------------|
| Security        | All Sensitive Data must always be held in Botan::secure_vector           |
| Efficiency      | Must be lightweight and use the least amount of resources possible.      |
| Performance     | Must use threading for all Vault ops in UI. Reduce expensive operations. |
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
Measured after 1min of inactive usage.
Memory usage should be drastically reduced compared to the official BitWarden Desktop Clients (ClientWarden ~70mb).

#### QS 3: Switch vault's mid-sync
User's Machine has the app running with Multiple vaults loaded and unlocked. Vault 1 is in the process of syncing.
User selects a different vault mid-sync.
Vault 1 completes syncing in the background

#### QS 4: UI Responsiveness
User's Machine has the app started with the Vault Core active but locked.
User attempts to unlock the Vault.
UI temporarily shows a loading screen for < 100ms and then proceed to show VaultUI Scaffold (if necessary) to make the user temporarily think that the Vault is unlocked to stall for time and to create a smooth experience. After Vault has loaded, UI elements animate to display elements from top to bottom.

### Change Scenarios
These are some example scenarios to determine how the app should behave

#### QS 5: Add a new core Vault feature
Vault already has existing parts like `Crypto`, `Network`, `Session`, `Profile`, `Features`, `Sync`, `Settings`, `AutoFill` and `Orchestrator`.
A new core feature needs to be added (eg: biometric support)
Achieved by creating a new base Vault class to hold it.

## Risks and Technical Debt
Here are a bunch of *possible* risks that could cause Technical Debt in ClientWarden

| Risk                                                     | Impact                                                                            | Solution                                |
|----------------------------------------------------------|-----------------------------------------------------------------------------------|-----------------------------------------|
| No compile-time requirement to use Botan `secure_vector` | `High` - It causes a breach in the security goal                                  | Add a static analysis or lint check to flag the use of `std::string` in the VaultCore + add it to the review checklist |
| No use of multithreading in slow funcs                   | `Medium` - Slows down the app and makes it unresponsive + causes crashes          | Add to review checklist + use multithreading only in the UI |
| No Tests for individual Vault classes                    | `Medium` - Bugs are harder to catch and may cascade into larger problems later on | Use a test for each function in each Vault Class |
| No comments on code                                      | `Medium` - Makes the code unmaintainable and harder for others to contribute      | Have a comment for each func and one for each class |