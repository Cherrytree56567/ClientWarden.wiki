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