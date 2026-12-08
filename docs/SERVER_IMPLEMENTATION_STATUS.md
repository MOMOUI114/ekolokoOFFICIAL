# EKOLOKO WORLD — server implementation status

## Current verified state

- The repository contains the original Flash client and game assets.
- The original client configuration points to SmartFoxServer through `ekoloko/conf/sfs_servers.xml`.
- The historical server entry in that file is not a usable local configuration. Do not treat its old public IP as a live server.
- `ekoloko/conf/urls.xml` maps account and profile operations to a separate HTTP backend, including:
  - `login.action`
  - `register.action`
  - `getData.action`
  - `validateUsername.action`
  - `getAllProductsData.action`
  - `getRegistrationItemsData.action`
  - `getPublicDetails.action`
- No SmartFox server extension source (`.java`, `.class`, `.jar`, or server-side ActionScript) was found in the repository tree scan.

## What this means

Starting SmartFoxServer is only the transport/server-process step. It does not recreate the missing game logic or the HTTP account backend. The original client cannot be expected to log in until both interfaces are implemented and configured.

## Implementation order

1. **Capture the client contract**: identify the exact HTTP request fields, response formats, SmartFox Zone name, extension commands, and login sequence from the original client.
2. **Build the HTTP compatibility backend**: implement the legacy endpoints actually called by the client, starting with registration, login, and player data. Use a local database; never store plaintext passwords.
3. **Build the SmartFox Zone extension**: implement only the commands confirmed in step 1, then add room presence, avatar state, movement, chat, and room transitions.
4. **Point a local copy of the client at localhost**: change the server/backend configuration only after the ports, Zone, and response formats are confirmed.
5. **Verify with one test account** before adding gameplay features.

## Important non-goals

- Do not replace the original Flash client with a generic HTML prototype.
- Do not guess extension command names or fabricate response payloads.
- Do not point the client at the historical public IP in `sfs_servers.xml`.
- Do not change the default branch while the implementation is experimental.

## Immediate blocker

The repository has configuration and client assets, but not the original backend implementation. The next engineering task is to extract the exact request/response contract from the client code and then implement a compatible local backend. A placeholder login response would not be enough to make the original game work.
