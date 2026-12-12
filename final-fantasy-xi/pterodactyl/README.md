# Final Fantasy XI

Private server for Final Fantasy XI based on LandSandBoat, with MariaDB included in the same container.

[GitHub](https://github.com/LandSandBoat/server) \
[Documentation](https://github.com/LandSandBoat/server/wiki)

Egg: [egg-final-fantasy-xi.json](egg-final-fantasy-xi.json)

> This egg has not been tested on a real panel yet. Check the install log on the first run.

## Minimum RAM warning

The install builds the server from source and needs 4GB+ of RAM.
Running it needs 2GB+.

## Minimum Storage warning

10GiB+ is preferred, for the source, the build and the database.

## Server Ports

Allocate these ports on the node, the primary one is the map server.

| Port  | default | Protocol |
|-------|---------|----------|
| Map   | 54230   | UDP      |
| Login | 54231   | TCP      |
| Data  | 54001   | TCP      |
| Query | 54002   | TCP      |

> The other ports use LandSandBoat defaults and are not set by variables.
> Set the `Public IP` variable so clients can find the map server.

## Client

- The retail FFXI client is needed, it is not included.
- Connect with `xiloader` or Ashita, pointing at the server IP.
- Language is a client matter, the server does not change it.
  - A Japanese client with `--lang JP` is supported.
  - There is no Spanish client, only addons that translate text.

## Expansions

What is available depends on the LandSandBoat branch and its settings.
Edit `server/settings/main.lua` and `server/modules` in the File Manager.
Content from late expansions may be incomplete.
