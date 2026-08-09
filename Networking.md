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