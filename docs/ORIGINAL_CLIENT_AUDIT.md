# EKOLOKO WORLD — Original Client Audit

## Goal
Preserve the original Ekoloko experience and modernize the client, presentation, and server infrastructure. This branch is an audit/foundation branch; it does not replace the original client or change the default branch.

## Confirmed repository findings (master)
- `ekoloko/login.html` embeds the original client as `shell.swf` at 960x600 and passes launch parameters including language, username, friend, refCode, register, and directLogin.
- `ekoloko/map/map.swf` is present as the map asset.
- `ekoloko/map/paths.json` contains room-ID adjacency/path data (room IDs such as 101–219 and additional rooms).
- `ekoloko/conf/sfs_servers.xml` defines a SmartFoxServer endpoint and channel/room labels, including the original named locations. The configured endpoint is historical and must not be assumed live or reused.
- `ekoloko/conf/urls.xml` maps client operations such as login, registration, account details, products, static data, and other web endpoints.
- `ekoloko/helper/helper_locations.xml` maps recycle bins, in-world games, quizzes, stores, potion stores, and animal stores to room IDs.
- `ekoloko/conf/files_version.xml` lists versioned game data groups including rooms, items, NPCs, quests, stores, games, animals, and map data.
- `ekoloko/avatarGender.swf`, `ekoloko/animals/`, `ekoloko/items/`, and `ekoloko/house/items/` contain client-side visual/game assets.

## Important caveats
- The repository contains client assets/configuration, but this audit has not established that the original backend source code, database, or live server implementation is present.
- Historical server addresses and web endpoints are evidence of the old configuration only. Do not connect to or depend on third-party legacy endpoints.
- Binary SWF internals have not yet been extracted/inspected in this audit; filenames and repository metadata alone do not prove their internal implementation.
- Use assets and code only where the project owner has the necessary rights/authorization.

## Recommended engineering sequence
1. Inspect and identify the exact `shell.swf` build and its dependencies.
2. Inspect `map.swf`, room/path data, room definitions, NPC data, and asset manifests.
3. Document the client/server protocol calls used by the client.
4. Build a compatible, independently operated backend and data model; do not rely on historical production endpoints.
5. Modernize the client presentation and runtime while preserving room, avatar, item, quest, and social semantics.
6. Test one room end-to-end before expanding to the complete world.

## First vertical slice
- Load one original room/map.
- Render one player avatar and a small set of NPCs.
- Move the player with collision/path constraints.
- Connect to a self-hosted test server and synchronize two test clients.
- Persist a test account/avatar only after the server protocol and data model are understood.
