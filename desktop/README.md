# desktop

The Rust workspace that holds the **sans-IO core** of the Gossip protocol, `gossip-core`, the code that must be
byte-identical on every client. The Mac and Android apps still run their own Swift and Kotlin implementations; the
core is verified against them (and against independently generated vectors) so it can replace them one layer at a
time. See `wiki:docs/plans/desktop-clients.md` and
`wiki:docs/plans/relay.md`.

## What is in `core`

| Module | Contents |
|---|---|
| `crypto::noise` | `Noise_IK_25519_ChaChaPoly_SHA256` handshake and transport, as an explicit state machine |
| `crypto::sign` | Ed25519 envelope signing over canonical JSON |
| `crypto::stream` | The directional counter-nonce AEAD for the screen and Universal Control channels |
| `crypto::beacon`, `crypto::pairing` | BLE beacon tags; the pairing comparison code and constant-time token checks |
| `wire` | Length-prefixed framing (stream parser with limits), envelopes, the handshake identity |
| `mesh`, `limits` | De-duplication, deliver-vs-forward, hop budgets; rate limiter, pending-frame queue, "already handled" caches |
| `trust`, `reconcile` | Roster merge and tombstones; on-connect and periodic resend scheduling |
| `engine` | The whole-device state machine: connections, handshakes, pairing, promotion, relaying, heartbeats, relay links and the mesh topic |
| `relay_directory` | The relay directory: `parse_directory` (reads the `relayServer` JSON blob: a `wss://`/`ws://` URL with a host, 16 KiB cap), `merge` (a failed or invalid fetch never replaces a valid cache) and the polling schedule |
| `relay`, `topic` | The relay client (pure functions pinned by `schema/conformance/relay-vectors.json`, and the sans-IO `RelayClient` join/backoff state machine); the `mesh.topic` secret and epoch |
| `features` | Pure feature logic: DND merge, battery alerts, ring, clipboard policy and loop guard, media, notification reply guard, hotspot state, lock-on-leave, the Instant Hotspot GATT protocol, per-feature toggles |
| `control` | Universal Control: frame codec, layout geometry, pointer router |

The core never opens a socket, reads a clock or draws randomness. The shell feeds it bytes and events and executes
the `Action`s it returns; clock and randomness come from the `Env` trait (`TestEnv` makes everything reproducible).
Sockets, mDNS, BLE, storage, OS integration and UI stay in each platform's shell.
