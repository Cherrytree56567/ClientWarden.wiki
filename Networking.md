# Networking
This doc will outline how bitwarden sends requests online.

## Endpoints
Bitwarden has 4 endpoints:
 - Main Endpoint (`https://vault.bitwarden.com`)
 - API Endpoint (`https://api.bitwarden.com`)
 - Vault Endpoint (`https://vault.bitwarden.com`)
 - Icon Endpoint (`https://icons.bitwarden.net`)
 - Websocket Endpoint (`wss://notifications.bitwarden.com`)

Unlike Bitwarden, VaultWarden uses the same URL for the main, API and vault endpoint (`https://someVault.com`). VaultWarden uses the same Bitwarden icon endpoint but has a slightly different websocket endpoint (`wss://someVault.com/notifications`).

## Sending Requests
Bitwarden requires a valid useragent or it will result in random weird responses (like the kdfIterations always being at 600 000). Bitwarden also requires a `Bitwarden-Client-Name` which can be a `web` or `desktop` as well as a `Bitwarden-Client-Version` which looks like `2026.4.1`. When sending requests, Bitwarden usually requires a `authorization` key as well unless you are trying to get an access token. All Bitwarden requests return with a `200` except for the WebSocket which returns a `101`.

## Prelogin Request
When logging into an account, Bitwarden sends a `POST` Prelogin password request to `/identity/accounts/prelogin/password` with a JSON email. Then it recieves a JSON response like: 
```
{
    "kdf": 0,
    "kdfIterations": 600001,
    "kdfMemory": null,
    "kdfParallelism": null
}
```

## Known Device Request
After sending a prelogin request upon login, it sends a `GET` request to `/api/devices/knowndevice` with a simple `true` or `false` response.

## Retrieving a token
To retrieve a token upon login, VaultWarden sends a `POST` request to `/identity/connect/token` with a `application/x-www-form-urlencoded; charset=utf-8` that contains:
 - `scope`: `api offline_access`
 - `client_id`: `web`
 - `deviceType`: `10`
 - `deviceIdentifier`: uniqueGUID
 - `deviceName`: browser (`firefox`)
 - `grant_type`: `password`
 - `username`: email (`a@a.com`)
 - `password`: Master Password Hash

The `POST` request then returns a JSON response with the `Key`, `Kdf`, `KdfIterations`, `KdfMemory`, `KdfParallelism`, `access_token`, `expires_in` and `refresh_token`.
<br> <br>
To retrieve a token with a refreshToken, send a `POST` request to `identity/connect/token` and send a JSON request with the `grant_type` (`refresh_token`), `client_id` (`web`) and `refresh_token` which will pass back a JSON response with the `access_token`, `expires_in` and `refresh_token`.

## Logging In
When logging in, Bitwarden sends a `POST` request to `<VWURL>/identity/accounts/prelogin/password` with the email as the request in `JSON` format.
It then returns a JSON with the following information which will be required to decrypt the vault and make the `masterPasswordHash`. The response looks something like this:
```
{
    "kdf": 0,
    "kdfIterations": <KDF ITERATIONS>,
    "kdfMemory": null, // Used for Argon2ID
    "kdfParallelism":null // Used for Argon2ID
}
```

> [!NOTE]
> If you provide an incorrect useragent, or an invalid one, you will always get `600 000` iterations or the request will fail.

It then sends a `GET` request to `<VWURL>/api/devices/knowndevice` with no request. Bitwarden will then return a `true` or `false` response.
It isnt very clear what this is used for.

Upon submitting the password, Bitwarden send a whole ton of requests.<br>
First, it sends a `POST` request to `<VWURL>/identity/connect/token` with a content-type of `application/x-www-form-urlencoded; charset=utf-8`, with the following as the request data: 
 - scope "api offline_access"
 - client_id "web"
 - deviceType "10"
 - deviceIdentifier `<Random GUID>`
 - deviceName "firefox"
 - grant_type "password"
 - username `<Email>`
 - password `<MasterPasswordHash>`

Remember that the `client_id` can be `web`, `desktop`, etc and the `deviceType` must be one of the following (from [Bitwarden Github](https://github.com/bitwarden/clients/blob/cde911398e1ef3109dd3a6e09ce1eb9d3cf35729/libs/common/src/enums/device-type.enum.ts#L5)):
```
export enum DeviceType {
  Android = 0,
  iOS = 1,
  ChromeExtension = 2,
  FirefoxExtension = 3,
  OperaExtension = 4,
  EdgeExtension = 5,
  WindowsDesktop = 6,
  MacOsDesktop = 7,
  LinuxDesktop = 8,
  ChromeBrowser = 9,
  FirefoxBrowser = 10,
  OperaBrowser = 11,
  EdgeBrowser = 12,
  IEBrowser = 13,
  UnknownBrowser = 14,
  AndroidAmazon = 15,
  UWP = 16,
  SafariBrowser = 17,
  VivaldiBrowser = 18,
  VivaldiExtension = 19,
  SafariExtension = 20,
  SDK = 21,
  Server = 22,
  WindowsCLI = 23,
  MacOsCLI = 24,
  LinuxCLI = 25,
  DuckDuckGoBrowser = 26,
}
```
Bitwarden then responds with a `JSON` response like the following
```
{
    "AccountKeys": {
        "Object": "privateKeys",
        "publicKeyEncryptionKeyPair": {
            "Object": "publicKeyEncryptionKeyPair",
            "publicKey": "...",
            "wrappedPrivateKey": "..."
        }
    },
    "ForcePasswordReset": false,
    "Kdf": 0,
    "KdfIterations": <KDF ITERATIONS>,
    "KdfMemory": null,
    "KdfParallelism": null,
    "Key": "<VAULT Key>",
    "MasterPasswordPolicy": {
        "Object": "masterPasswordPolicy"
    },
    "PrivateKey": "...",
    "ResetMasterPassword": false,
    "UserDecryptionOptions": {
        "HasMasterPassword": true,
        "MasterPasswordUnlock": {
            "Kdf": {
                "Iterations": 600001,
                "KdfType": 0,
                "Memory": null,
                "Parallelism": null
            },
            "MasterKeyEncryptedUserKey": "...",
            "MasterKeyWrappedUserKey": "...",
            "Salt": "a@a.com"
        },
        "Object": "userDecryptionOptions"
    },
    "access_token": "<ACCESS TOKEN>",
    "expires_in": <EXPIRY NUM>,
    "refresh_token": "<REFRESH TOKEN>",
    "scope": "api offline_access",
    "token_type": "Bearer"
}
```
