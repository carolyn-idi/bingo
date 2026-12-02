# Multiplayer Bingo

A multiplayer Bingo game powered by a custom real-time engine. The project explores synchronized events, ordered player actions, reliable reconnection, and deterministic recovery under simulated network failures.

## Gameplay

- A designated host creates a room and configures the game.
- Players receive unique cards and manually mark or unmark squares as numbers are called.
- Players press **Bingo!** when they believe they have a winning pattern.
- Claims are ordered by the server’s event log, cards lock during verification, and the server determines the results.
- A leaderboard records wins, while a metadata dashboard displays game events and timing information.
- Guest and account-based participation are supported.

## Real-Time Engine

- Custom WebSocket framing over raw sockets, without real-time libraries.
- One sequenced, append-only event log per room.
- Calls scheduled for a future server time, with client clock-offset estimation to coordinate display.
- Reconnection from each client’s last received sequence number.
- Server-side claim verification and consistent winner ordering.
- Crash recovery and deterministic event replay.

## Testing and Verification

A virtual-time chaos simulator exercises the room logic with seeded delays, connection loss, reconnects, and crashes. An invariant checker verifies consistent winner ordering, no lost accepted claims, and reproducible replay.

### Success Targets

- **10,000 virtual clients:** 200 rooms with 50 players each pass verification across multiple seeds.
- **500 real socket clients:** calls display within 50 milliseconds of one another on a LAN.
- **Crash recovery:** terminating the server mid-game preserves committed events and restores a byte-identical recovered log.
- **Reproducibility:** failing simulation seeds replay exactly.

## Technology

- **Python standard library:** networking engine, simulator, and checker.
- **Raw sockets and selectors:** connection handling.
- **Append-only files:** room event logs.
- **SQLite:** accounts and leaderboard.
- **Plain JavaScript, HTML, and CSS:** browser interface, with no frontend build step.

Everything runs locally using fictional data, without external services. Side-by-side player cards provide a local multiplayer demonstration.

## Development Milestones

1. WebSocket framing and room event log.
2. Clock synchronization and scheduled calls.
3. Reconnection, resume, and ordered claim verification.
4. Virtual-time simulator and invariant checker.
5. Crash recovery and deterministic replay.
6. Bingo interface, cards, leaderboard, and metadata dashboard.