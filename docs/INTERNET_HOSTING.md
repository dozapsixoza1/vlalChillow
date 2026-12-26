# Internet multiplayer

## Current network protocol
The server already has a public endpoint override. Lobby is UDP 7778, match is UDP 7777, LAN discovery is UDP 5056 (Bonjour V3 broadcast), and the optional web panel is TCP 8080.

`publicAccess.address`, `publicAccess.lobbyPort`, and `publicAccess.matchPort` change the address and ports sent in the match-hosting response (`op9`). They do not change the local sockets the process binds to.

For ordinary port forwarding, forward public UDP lobby traffic to local UDP 7778 and public UDP match traffic to local UDP 7777. Set the actual public IPv4 and external UDP ports in `publicAccess`.

Example only; replace the documentation address with the real address and ports assigned by your host or UDP tunnel:

```json
{
  "network": { "bindAddress": "0.0.0.0", "ignoreVpn": false },
  "publicAccess": { "address": "203.0.113.10", "lobbyPort": 7778, "matchPort": 7777 },
  "server": { "lobbyPort": 7778 }
}
```

Do not use 203.0.113.10 as a real server address. If a UDP tunnel assigns different external ports, put those assigned ports in `publicAccess`; the tunnel must forward lobby traffic to local UDP 7778 and match traffic to local UDP 7777.

## Important limitation: first connection is still LAN discovery
The unmodified StandChillow client finds a lobby through Bonjour V3 discovery on UDP 5056. That is a LAN broadcast protocol, not a public server directory. A public IP and working UDP port forwards do not make a server appear in the client LAN list across the internet.

The existing `publicAccess` option solves match endpoint advertisement after a player has already joined the lobby. It does not provide a global lobby browser and does not add a manual-IP connect screen to the Android client.

For arbitrary internet players, one additional piece is required: either a client-side change that lets players enter a public lobby address or query a master-server directory, or a verified layer-2 VPN/bridge that carries LAN discovery broadcasts between every phone and the host. A normal HTTP website, UDP port-forward, or layer-3 VPN that does not carry broadcasts cannot replace the initial discovery step.

## Validation checklist
- Test with two phones on different networks (for example, one on Wi-Fi and one on mobile data).
- Both phones must discover and join the same lobby.
- Lobby chat must work in both directions.
- `/join` must send only the invited player to the match.
- Both phones must load into the same match, exchange gameplay state, and return to the lobby.
- Reconnect must work after briefly disabling one phone network.

If lobby discovery fails, the problem occurs before the match endpoint; changing `publicAccess.matchPort` cannot fix it.

## Security and operations
- Do not expose the admin web panel directly to the public internet without HTTPS, a reverse proxy, and strong admin credentials.
- Keep `test.noAdminPassword`, `test.autoMegaAdmin`, and `test.noTelegramBinding` disabled on a public host.
- Use a stable host with inbound UDP support. GitHub Actions runners and serverless HTTP hosting are not persistent UDP game servers.
- Keep the GPL-3.0 license and copyright notices when distributing modified builds.