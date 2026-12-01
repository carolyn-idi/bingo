# Multiplayer Bingo

A real-time multiplayer Bingo game that recreates playing in person. Players watch the calls, manually mark their cards, and decide when to shout—or click—**Bingo!**

## Teck Stack
 * Rails backend
 * postgresql
 * React/Typescript front end


## How to Play

1. Create a game and receive a numerical join code.
2. The host sets the player limit, difficulty, and winning pattern.
3. Players join using the code, choose a visual theme, and receive unique cards.
4. The host starts the game, closing entry and triggering a shared 10-second countdown.
5. Three seconds after the countdown finishes, the first number appears. Calls continue automatically, allowing the host to play too.
6. Players mark and unmark their cards and press **Bingo!** when they believe they have won.
7. Calling pauses while claims are verified. A brief claim window allows near-simultaneous valid claims to share the win.
8. Winners receive confetti, other players see a skull or red X, and the leaderboard updates. If no claim is valid, play resumes.

## Features

- One host per game, with server-enforced controls.
- Guest participation without account registration.
- Unique cards that remain fixed throughout each round.
- Predefined visual themes for kids and adults.
- Difficulty settings: calls every **5, 3, or 2 seconds**.
- Manual marking without automatic winning hints.
- Server-side verification against assigned cards and called numbers.
- Saved game state for refreshes and reconnections.
- A room leaderboard tracking wins across rounds.

## Game Records and Analytics

Record called numbers, player counts, marking activity, Bingo claims, verification results, and connection events.

Measure the time between a number appearing in a player’s browser and their matching click. These statistics support post-game analysis; official results rely on server records.

## Project Goals

Build a complete multiplayer experience with reliable synchronization, consistent winner determination, and recovery from interrupted connections. Automated tests will verify card uniqueness, host permissions, concurrent claims, and reproducible game results.