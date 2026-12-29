# gossip-relay

Topic-hub WebSocket relay for Gossip's off-LAN transport (design: `wiki:docs/plans/relay.md`, threat model: [`docs/relay-threat-model.md`](../docs/relay-threat-model.md)).

Every device of a mesh joins one *topic* and holds one WebSocket. Each pair of devices still runs its own Noise session; the relay only routes opaque binary frames by a cleartext 8-byte route tag. It never decrypts, never opens outbound connections, and keeps no state except in-memory topic membership (a restart costs clients a reconnect).

```bash
npm install
npm run dev          # tsx watch, ws://localhost:8080/connect
npm run build && npm start
npm test             # vitest (real in-process ws server + client helper)
npm run gen-vectors  # regenerate ../schema/conformance/relay-vectors.json
```

TLS is terminated in front of this process (Caddy, nginx, a platform LB). Set `RELAY_ORIGIN` to the public `wss://` origin clients use. The hosted relay is `wss://gossip.vmd1.dev`; clients learn the current relay from a small HTTPS directory (a JSON blob with a `relayServer` key; see the plan (project wiki) "Relay directory"). `RELAY_ORIGIN` must equal the directory's `relayServer` string exactly (`wss://host[:port]`, no path or trailing slash), because clients sign it into every join. If the relay moves, change the directory and bring the new relay up with its own `RELAY_ORIGIN`.
